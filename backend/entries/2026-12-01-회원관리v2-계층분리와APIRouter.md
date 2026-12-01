# 2026-12-01 회원 관리 v2: 계층 분리와 APIRouter

## 오늘 배운 것

`step_user_mysql/v2`: v1의 `main.py` 한 파일(500줄)을 역할별 파일로 나누는 실습. 기능은 v1과 같고, 코드를 옮기면서 조금씩 고치는 작업이었음

- 폴더 구조와 파일마다 맡은 일

  ```
  v2/
  ├── main.py              앱 생성 + 라우터 등록만
  └── app/
      ├── config.py        ① DB 접속 정보 (환경 변수)
      ├── database.py      ② 연결, get_db 의존성, 테이블 생성
      ├── schemas.py       ③ Pydantic 모델
      ├── security.py      ④ bcrypt
      ├── crud.py          ⑤ SQL만
      ├── services.py      ⑥ 업무 규칙(중복·본인 확인)
      └── routers/
          ├── api_users.py ⑦ JSON API
          └── pages.py     ⑧ HTML 화면
  ```

  - 의존 방향은 한쪽으로만 흐름: `routers → services → crud → database`. `crud`는 HTTP를 모르고, `routers`는 SQL을 모름
  - `crud.py`는 어떻게 저장할지, `services.py`는 저장해도 되는지를 맡음. 409·401·400 판단은 전부 services에서
- v1이랑 크게 달라진 건 세 가지
  1. 파일이 나뉘었으니 import로 가져옴. `from app.security import hash_password`, `from app import crud` 한 다음 `crud.get_user(...)`. 파일 이름이 앞에 붙으니까 함수 이름에서 `db_` 접두사를 뺌
  2. 연결을 함수 안에서 만들지 않고 `Depends(get_db)`로 받음. v1은 DB 함수마다 `with get_connection()`으로 연결을 열고 닫았는데, v2는 요청 하나당 `get_db`가 연결을 한 번 열어 `yield`로 빌려주고 응답이 끝나면 `finally`에서 닫음. crud·services 함수는 첫 번째 매개변수로 `conn`을 받기만 해서, 한 요청 안의 여러 SQL이 같은 연결을 쓰게 됨
  3. `APIRouter`: `router = APIRouter(prefix="/api/users", tags=["회원 API"])`로 만들면 `@router.get("")`이 `GET /api/users`가 됨. `main.py`에서 `app.include_router(router)`로 합침. `tags`는 `/docs`에서 묶어 보여 줄 그룹 이름
- `yield` 의존성은 요청이 오면 `get_db()`가 `yield conn`까지 실행되고, 라우터 함수가 돌고, 응답이 나간 뒤 `get_db`의 `finally: conn.close()`가 실행되는 순서. 중간에 에러가 나도 `finally`라서 연결이 새지 않음
- 연결을 공유하니까 `rollback()`이 필요해짐. 가입 중 `IntegrityError`가 나면 실패한 작업이 연결에 남아 있는데, 같은 연결을 계속 쓰니까 `raise` 전에 `conn.rollback()`으로 되돌려야 함. v1은 함수마다 연결을 닫아서 필요 없었음
- 설정은 `config.py`로 코드와 분리. `os.getenv("DB_PASSWORD", "기본값")`은 환경 변수가 있으면 그 값을 씀. 환경 변수는 항상 문자열이라 포트는 `int(os.getenv("DB_PORT", "3306"))`
- DB를 만들기 전에 접속해야 할 때는 `get_connection(with_db=False)`로 `database=None` 접속을 해서 `CREATE DATABASE`부터 실행
- `__init__.py`는 비어 있어도 `app` 폴더를 패키지로 인식시켜서 `from app.xxx import`가 되게 해 줌

## 예제 코드

연결 의존성 (`app/database.py`)

```python
def get_db():
    conn = get_connection()
    try:
        yield conn          # 라우터 함수에 빌려줌 (return 아님)
    finally:
        conn.close()        # 응답이 끝나면 반드시 닫힘
```

SQL만 담당 (`app/crud.py`). v1에 있던 `with get_connection()` 줄이 없어짐

```python
def create_user(conn, name: str, phone: str, hashed_pw: str) -> int:
    with conn.cursor() as cur:
        cur.execute(
            "INSERT INTO user (name, phone, password) VALUES (%s, %s, %s)",
            (name, phone, hashed_pw),
        )
        new_id = cur.lastrowid
    conn.commit()
    return new_id
```

업무 규칙 (`app/services.py`)

```python
def signup(conn, data: UserCreate) -> int:
    try:
        return crud.create_user(conn, data.name, data.phone, hash_password(data.password))
    except pymysql.err.IntegrityError:
        conn.rollback()                 # 실패한 작업 취소 후 연결 반납
        raise HTTPException(status_code=409, detail="이미 가입된 휴대폰 번호입니다.")
```

라우터와 등록 (`app/routers/api_users.py`, `main.py`)

```python
router = APIRouter(prefix="/api/users", tags=["회원 API"])

@router.post("", response_model=UserOut, status_code=201)
def api_signup(user: UserCreate, conn=Depends(get_db)):
    new_id = services.signup(conn, user)
    return crud.get_user(conn, new_id)

# main.py
@asynccontextmanager
async def lifespan(app: FastAPI):
    init_db()            # 서버 시작 시 DB·테이블 생성
    yield

app = FastAPI(title="회원 관리 v2", lifespan=lifespan)
app.include_router(api_users.router)
app.include_router(pages.router)
```

## 막혔던 점 & 해결

- 문제: `schemas.py`의 `Field(..., exmaple=["pass1234"])`처럼 키워드 철자가 틀렸는데도 에러 없이 실행됨
- 원인: Pydantic v2의 `Field`는 모르는 키워드를 막지 않고 경고만 냄(추가 정보로 취급). 그래서 `/docs` 예시만 조용히 안 나옴
- 해결: 정확한 이름은 `examples=[...]`. 실행 로그에 뜨는 경고도 확인할 것

## 참고 자료

- 부트캠프 실습 `fastapi_basic/step_user_mysql/student/v2`
- FastAPI 공식 문서: Bigger Applications(APIRouter), Dependencies with yield
