# 2026-11-30 회원 관리 v1: PyMySQL과 bcrypt

## 오늘 배운 것

`step_user_mysql/v1`: `main.py` 한 파일로 회원가입·조회·비밀번호 변경·탈퇴를 만듦. ORM 없이 SQL을 직접 쓰는 PyMySQL 방식. JSON API(`/api/users`, Postman으로 테스트)와 HTML 화면(Jinja2)을 같은 업무 함수로 처리함

- 작업은 DB 접속, 테이블 생성, bcrypt, Pydantic 모델, DB 함수(SQL), 업무 로직, JSON API, HTML 화면 순서로 진행. 코드 층 순서랑 같아서 아래 층이 끝나야 위 층을 테스트할 수 있음
- PyMySQL 쓰는 법
  - `DictCursor`를 쓰면 결과가 튜플 대신 `{"id": 1, "name": ...}` 같은 dict로 나와서 그대로 return하면 JSON이 됨
  - `with get_connection() as conn:` 블록이 끝나면 연결이 자동으로 닫힘
  - `INSERT/UPDATE/DELETE`는 `conn.commit()`까지 해야 실제로 저장됨. `SELECT`는 필요 없음
  - SQL에 값을 넣을 땐 f-string 말고 `%s` 자리표시자로 넘겨야 함(`cur.execute("... WHERE id = %s", (user_id,))`). f-string으로 붙이면 SQL 인젝션 위험이 있음. 값이 하나여도 튜플이라 `(user_id,)`처럼 쉼표 필수
  - `cur.lastrowid`로 방금 INSERT된 행의 자동 증가 id를 받음
- 서버 시작할 때 `lifespan`에서 DB와 테이블을 자동으로 만듦
  - 먼저 `database`를 뺀 설정으로 접속해서 `CREATE DATABASE IF NOT EXISTS`. DB가 없으면 DB를 지정한 접속은 실패하니까 이렇게 두 번에 나눔
  - 그다음 DB 지정해서 접속하고 `CREATE TABLE IF NOT EXISTS user (...)`
  - `updated_at ... ON UPDATE CURRENT_TIMESTAMP`를 걸어 두면 행이 수정될 때 MySQL이 시각을 알아서 갱신함
- 비밀번호는 bcrypt 해시로만 저장
  - `bcrypt.hashpw(평문bytes, bcrypt.gensalt())`는 매번 다른 salt가 섞여서 같은 비밀번호도 해시가 매번 다름
  - 그래서 비교는 `==`로 못 하고 `bcrypt.checkpw(평문, 해시)`로 함
  - bcrypt는 bytes를 다뤄서 `.encode("utf-8")` / `.decode("utf-8")`로 문자열과 왔다 갔다 해야 함. 해시는 60자라 컬럼은 `VARCHAR(255)`
- Pydantic 모델은 요청마다 모양이 달라서 4개 만듦
  - `UserCreate`: `Field(..., min_length=8, max_length=20)`, 휴대폰은 `pattern=r"^010-\d{4}-\d{4}$"`
  - `UserOut`에는 password가 없음. `response_model=UserOut`을 걸면 DB에서 꺼낸 dict에 password가 있어도 응답에서 자동으로 빠짐
  - `PasswordUpdate`(현재·새 비밀번호), `UserDelete`(탈퇴 전 본인 확인용 비밀번호)
- 실패 이유는 상태 코드로 구분

  | 상황 | 코드 | 어디서 |
  |---|---|---|
  | 휴대폰 중복 가입 (`phone UNIQUE` 위반, `pymysql.err.IntegrityError`) | 409 | `signup` |
  | 없는 회원 | 404 | `check_password`, 조회 |
  | 비밀번호 틀림 | 401 | `check_password` |
  | 새 비밀번호가 현재 비밀번호와 같음 | 400 | `change_password` |
  | 입력 형식 오류 | 422 (API) / 400 + 폼 다시 보여주기 (화면) | Pydantic |

- `signup()`·`withdraw()` 같은 업무 로직을 함수로 빼 둔 건 JSON API와 HTML 화면이 같이 쓰기 때문. 화면 쪽은 `HTTPException`을 잡아서 에러 메시지를 템플릿에 넣어 다시 보여주고, 성공하면 `RedirectResponse(..., status_code=303)`로 목록이나 상세로 보냄. POST 후에 새로고침해도 다시 제출되지 않게 하려는 것

## 예제 코드

bcrypt (`v1/main.py` STEP 3)

```python
def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode("utf-8"), bcrypt.gensalt()).decode("utf-8")

def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode("utf-8"), hashed.encode("utf-8"))
```

DB 함수 + 업무 로직

```python
def db_create_user(name: str, phone: str, hashed_pw: str) -> int:
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(
                "INSERT INTO user (name, phone, password) VALUES (%s, %s, %s)",
                (name, phone, hashed_pw),
            )
            new_id = cur.lastrowid
        conn.commit()
    return new_id

def signup(data: UserCreate) -> int:
    try:
        return db_create_user(data.name, data.phone, hash_password(data.password))
    except pymysql.err.IntegrityError:          # phone UNIQUE 위반
        raise HTTPException(status_code=409, detail="이미 가입된 휴대폰 번호입니다.")

def check_password(user_id: int, password: str) -> None:
    hashed = db_get_password_hash(user_id)
    if hashed is None:
        raise HTTPException(status_code=404, detail="가입하지 않은 회원입니다.")
    if not verify_password(password, hashed):
        raise HTTPException(status_code=401, detail="비밀번호가 일치하지 않습니다.")
```

JSON API

```python
@app.post("/api/users", response_model=UserOut, status_code=201)
def api_signup(user: UserCreate):
    new_id = signup(user)
    return db_get_user(new_id)        # password 컬럼은 UserOut이 걸러 줌
```

## 막혔던 점 & 해결

- 문제: `GET /api/users/{user_id}`의 404 처리에 `detail={user_id} + "회원을 찾을 수 없습니다."`라고 써 놨던 걸 나중에 봄
- 원인: `{user_id}`는 f-string 안이 아니면 set(집합)이 됨. set + str은 `TypeError`라서 404 대신 500 에러가 남
- 해결: `detail=f"{user_id}번 회원을 찾을 수 없습니다."`처럼 f-string으로 써야 함. 실습 코드는 아직 안 고쳤으니 다음에 고칠 것

## 참고 자료

- 부트캠프 실습 `fastapi_basic/step_user_mysql` (v1, `sql/schema.sql`, 회원관리_MySQL_수업교안.md)
- PyMySQL 문서: Cursor, `lastrowid`
- bcrypt (PyPI)
