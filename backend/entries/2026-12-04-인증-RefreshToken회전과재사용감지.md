# 2026-12-04 인증: Refresh Token 회전과 재사용 감지

## 오늘 배운 것

`step_auth` 실습 05. 어제 만든 JWT 로그인에 refresh token을 붙임. 받은 refresh token은 한 번만 쓰고 새 토큰으로 바꾸는 회전(rotation), 이미 쓴 토큰이 다시 들어오는 재사용 감지(reuse detection), 로그아웃까지 만들어 봄. 채점 테스트(`pytest`) 14/14 통과

- 왜 토큰을 둘로 나누나
  - access token 하나만 쓰면 만료 시간 정하기가 애매함. 짧게(15분) 잡으면 15분마다 다시 로그인해야 하고, 길게(7일) 잡으면 탈취됐을 때 7일 동안 막을 방법이 없음
  - 그래서 API 호출용 access는 짧게(15분), 새 access를 받을 때만 쓰는 refresh는 길게(7일) 잡음
  - access는 서버에 저장하지 않고(stateless) 매 요청 `Authorization: Bearer`로 보냄. refresh는 서버에 저장해서 나중에 폐기할 수 있게 함. `/refresh`, `/logout`에만 보냄
- 토큰에 넣는 클레임
  - `type`은 `"access"` 또는 `"refresh"`. refresh로 `/me`를 부르거나 access로 `/refresh`를 부르는 걸 막음. `decode_token(token, expected_type)`에서 다르면 `Invalid token type`
  - `jti`는 토큰마다 붙는 고유 번호(`uuid4().hex`). 서버 저장소 `REFRESH_STORE`에서 이 번호로 토큰을 찾아 폐기 표시를 함
  - `family`는 한 번 로그인해서 회전으로 이어진 토큰 묶음(기기 하나). 새 로그인이면 새 family를 만들고, 회전할 때는 같은 family를 넘겨받음
- 회전(rotation): `/refresh`가 성공하면 쓴 refresh는 `revoked=True, reason="rotated"`로 바꾸고 새 access와 새 refresh를 같이 줌. refresh token 하나는 한 번만 쓸 수 있음
- 재사용 감지가 이 실습의 핵심
  - 이미 `rotated`된 토큰이 다시 들어왔다는 건 정상 사용자와 공격자 중 한쪽이 옛날 토큰을 들고 있다는 뜻. 서버는 둘 중 누가 진짜인지 모름
  - 그래서 그 family 전체를 `reason="reuse"`로 폐기하고 `Refresh token reuse detected`로 응답함. 정상 사용자 쪽 최신 토큰도 같이 끊겨서 다시 로그인해야 하지만, 공격자도 더는 못 씀
  - family 단위로만 끊으니까 같은 사람이 다른 기기에서 한 로그인은 영향을 받지 않음(`test_other_login_not_affected`)
  - 폐기 이유가 `logout`이나 `reuse`면 `Refresh token revoked`로 따로 응답함. 회전된 토큰이 다시 온 경우만 탈취를 의심하는 상황
- 로그아웃과 그 한계
  - `/logout`은 refresh를 받아서 그 family를 `logout`으로 폐기함
  - 그래도 이미 나간 access는 만료(최대 15분) 전까지 `/me`가 200임. access는 서버가 저장하지 않으니까. 그래서 access를 짧게 잡는 것. 바로 막아야 하면 access의 jti를 블랙리스트에 넣는 방법이 있음
- 만료 메시지 구분: `ExpiredSignatureError`일 때 access면 `Token has expired`, refresh면 `Refresh token has expired`. 어제처럼 하위 예외인 `ExpiredSignatureError`를 `InvalidTokenError`보다 먼저 잡음
- 실무에서 더 할 것 (개념 문서 체크리스트)
  - 저장소는 dict가 아니라 DB나 Redis. dict는 서버를 재시작하면 사라짐
  - 웹이라면 refresh는 `HttpOnly + Secure + SameSite` 쿠키에 둠. localStorage에 두면 XSS 스크립트로 읽힘
  - 비밀번호를 바꾸거나 계정을 정지하면 그 사용자의 refresh를 모두 폐기
  - 원문 대신 refresh의 해시를 저장하면 DB가 새어도 토큰을 쓸 수 없음

## 예제 코드

토큰 발급 (`05_refresh_token/main.py`)

```python
def create_refresh_token(username: str, family: str | None = None,
                         expires: timedelta = REFRESH_TOKEN_EXPIRE) -> str:
    jti = uuid.uuid4().hex                     # 토큰마다 고유 번호
    family = family or uuid.uuid4().hex        # 새 로그인이면 새 family
    REFRESH_STORE[jti] = {"username": username, "family": family,
                          "revoked": False, "reason": None}
    payload = {"sub": username, "type": "refresh", "jti": jti,
               "family": family, "exp": now() + expires}
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def issue_tokens(user: dict, family: str | None = None) -> dict:
    return {
        "access_token": create_access_token(user["username"], user["role"]),
        "refresh_token": create_refresh_token(user["username"], family),
        "token_type": "bearer",
        "expires_in": int(ACCESS_TOKEN_EXPIRE.total_seconds()),   # 900
    }
```

type 확인과 family 폐기

```python
def decode_token(token: str, expected_type: str) -> dict:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
    except ExpiredSignatureError:              # 하위 예외 먼저
        raise unauthorized("Token has expired" if expected_type == "access"
                           else "Refresh token has expired")
    except InvalidTokenError:
        raise unauthorized("Invalid token")
    if payload.get("type") != expected_type:   # refresh로 API 호출 차단
        raise unauthorized("Invalid token type")
    return payload

def revoke_family(family: str, reason: str) -> None:
    for record in REFRESH_STORE.values():
        if record["family"] == family and not record["revoked"]:
            record["revoked"] = True
            record["reason"] = reason
```

회전 + 재사용 감지

```python
@app.post("/refresh")
def refresh(body: RefreshIn):
    payload = decode_token(body.refresh_token, "refresh")
    record = REFRESH_STORE.get(payload["jti"])
    if record is None:                         # 서버가 발급한 적 없는 jti
        raise unauthorized("Invalid refresh token")
    if record["revoked"]:
        if record["reason"] == "rotated":      # 이미 쓴 토큰이 또 옴 → 탈취 의심
            revoke_family(record["family"], "reuse")
            raise unauthorized("Refresh token reuse detected")
        raise unauthorized("Refresh token revoked")   # logout / reuse
    record["revoked"], record["reason"] = True, "rotated"   # 회전
    user = USERS_DB.get(payload["sub"])
    if user is None:
        raise unauthorized("User not found")
    return issue_tokens(user, family=record["family"])      # 같은 family 유지

@app.post("/logout")
def logout(body: RefreshIn):
    payload = decode_token(body.refresh_token, "refresh")
    record = REFRESH_STORE.get(payload["jti"])
    if record:
        revoke_family(record["family"], "logout")
    return {"message": "logged out"}
```

흐름 정리

```
POST /token              → access A1 + refresh R1 (family F)
POST /refresh  R1        → A2 + R2 (R1은 rotated)
POST /refresh  R1 (또)   → 401 Refresh token reuse detected  (F 전체 reuse로 폐기)
POST /refresh  R2        → 401 Refresh token revoked          (정상 사용자도 다시 로그인)
GET  /me       R2        → 401 Invalid token type
POST /logout   R         → 200, 그래도 A는 만료 전까지 /me 200
```

채점 결과

```
05_refresh_token  14 passed
```

## 막혔던 점 & 해결

- 문제: 재사용을 감지했을 때 그 토큰 하나만 막으면 되지 않나 싶었음
- 원인: 공격자가 먼저 회전해 버리면 공격자 손에 최신 refresh가 있음. 옛 토큰 하나만 막으면 공격자는 계속 회전하며 쓸 수 있음
- 해결: 누가 진짜인지 모르니 family 전체를 폐기함. 정상 사용자는 다시 로그인하면 되고, 공격자가 가진 토큰도 같이 죽음
- 그리고 TODO 1~3에서 `return` 뒤에 `pass`가 남아 있었음(어제와 같은 실수). 실행은 안 되지만 지울 것

## 참고 자료

- 부트캠프 실습 `AIservice-fastapi_basic/step_auth/05_refresh_token` (`main.py`, `refresh_token_개념.md`)
- PyJWT 문서: Registered Claim Names(`jti`, `exp`)
- OAuth 2.0 Security Best Current Practice: Refresh Token Rotation
