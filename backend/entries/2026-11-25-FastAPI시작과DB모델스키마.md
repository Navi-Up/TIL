# 2026-11-25 FastAPI 시작과 DB 모델·스키마

## 오늘 배운 것

빈 FastAPI 서버에서 시작해 메모 앱을 LAB 단위로 키워 가는 실습(`fastapi_memo`). 오늘은 LAB 0 전체와 LAB 1의 STEP 1~2(모델·스키마)까지 함. 자동 점검(`check_lab.py`) 결과는 LAB 0 3/3, LAB 1 2/7(STEP 3~7은 다음에)

- 요청 흐름: 브라우저 → `uvicorn` → FastAPI `app` → 응답. uvicorn은 포트를 열고 요청을 받는 서버, app은 URL에 맞는 함수를 실행하는 쪽
  - `uvicorn main:app --reload`는 `main.py` 안의 `app` 객체를 실행하고, 저장하면 자동으로 재시작함
  - `http://127.0.0.1:8000/docs`에 들어가면 코드만 써도 API 문서(Swagger UI)가 자동으로 생겨 있고 거기서 바로 호출해 볼 수 있음
- `@app.get("/about")` 데코레이터는 GET `/about` 요청이 오면 아래 함수를 실행하라는 뜻
- 응답 종류는 return 값에 따라 달라짐
  - 파이썬 `dict`를 return하면 FastAPI가 알아서 JSON(`application/json`)으로 바꿔 줌
  - `templates.TemplateResponse(request, "home.html", {...})`를 return하면 HTML(`text/html`)
- 경로 매개변수와 쿼리 매개변수: `@app.get("/hello/{name}")` + `def hello(name: str, age: int | None = None)`
  - `{name}` 자리 값은 인자 `name`으로 들어가고, 경로에 없는 인자 `age`는 `?age=20` 같은 쿼리 문자열에서 찾음
  - 타입 힌트가 그대로 검증 규칙이 됨. `?age=20`이면 문자열 `"20"`을 int `20`으로 바꿔 주고, `?age=abc`면 변환이 안 돼서 422가 자동으로 나감
  - `= None` 기본값이 있으면 선택값. 생략하면 JSON에서 `null`
- Jinja2 템플릿은 HTML 안의 `{{ app_name }}` 자리를 서버가 채운 다음 완성된 HTML을 보냄. 브라우저는 `{{ }}`를 볼 일이 없음
  - 값을 문자열로 바꾸지 않고 `datetime.now()` 객체 그대로 넘기면 템플릿 안에서 `{{ date.strftime("%Y년 %m월 %d일 %H:%M:%S") }}`처럼 메서드를 부를 수 있음
  - 시각은 서버가 HTML을 만든 순간의 값이라 새로고침해야 바뀜
  - `Jinja2Templates(directory="templates")`는 실행 위치 기준 상대 경로라서 LAB 폴더 밖에서 실행하면 `TemplateNotFound` 남
- 직접 추가해 본 것: 현재 시각 표시, `GET /health`가 `{"status": "OK"}` 돌려주기. 서버가 살아 있는지 보는 헬스 체크 경로로, 실무에서는 로드밸런서나 Docker가 주기적으로 호출한다고 함
- MySQL 준비(`setup_mysql.sql`): 수업용 `my_memo_app`, 점검 전용 `my_memo_app_test` 두 DB와 `hyundai` 계정 생성
  - `utf8mb4`는 한글에 이모지까지 저장됨. MySQL의 그냥 `utf8`은 이모지 저장이 안 됨
  - `CREATE ... IF NOT EXISTS`라서 여러 번 실행해도 에러 없음
- SQLAlchemy로 DB 연결할 때 세 가지를 만듦
  - `engine = create_engine(URL, pool_pre_ping=True)`: DB와 실제로 통신하는 객체. 연결을 미리 여러 개 만들어 두고 돌려 씀(커넥션 풀). `pool_pre_ping`은 꺼내 쓰기 전에 연결이 살아 있는지 확인하는 옵션
  - `SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)`: 세션(작업 단위)을 찍어 내는 공장. `autocommit=False`라 `commit()`을 직접 해야 저장됨
  - `Base = declarative_base()`: 이걸 상속한 클래스가 테이블이 됨
  - 접속 URL 형식은 `mysql+pymysql://아이디:비번@호스트:포트/DB이름?charset=utf8mb4`. `pymysql`은 파이썬 MySQL 드라이버
  - `os.getenv("DATABASE_URL", 기본값)`은 환경 변수가 있으면 그걸 씀. 점검 스크립트가 이걸 이용해서 테스트 DB로 바꿔 끼움
- 모델과 스키마는 다른 것이라 헷갈리지 말 것
  - 모델(`Memo`)은 SQLAlchemy 쪽, DB 테이블에 대응하고 `Base`를 상속
  - 스키마(`MemoCreate` 등)는 Pydantic 쪽, HTTP로 오가는 JSON 모양이고 `BaseModel`을 상속
  - `MemoCreate`는 기본값이 없어서 둘 다 필수. 빠지면 422
  - `MemoUpdate`는 둘 다 `= None`이라 일부만 보내도 됨(`{"title": "새 제목"}`만 보내기 가능)
  - `MemoOut`은 응답 모양. 요청엔 없던 `id`가 있음. `from_attributes=True`가 있어야 dict가 아닌 DB 모델 객체를 그대로 return해도 변환됨
- `Base.metadata.create_all(bind=engine)`은 모델대로 테이블을 만드는데, **이미 있는 테이블은 안 바꿈**. 그래서 나중에 컬럼이 추가되면 `reset_db.py`로 지우고 다시 만들어야 함(실무에서는 Alembic 같은 마이그레이션 도구로 `ALTER TABLE`)
  - 파일을 import하는 순간 실행되기 때문에 `check_lab.py`가 `import main`만 해도 테이블이 생김
- 자동 점검 `check_lab.py`는 이런 구조로 되어 있음
  - `import main` 하기 전에 `os.environ["DATABASE_URL"]`을 테스트 DB로 바꿔 둠. 그래서 수업용 데이터는 안 건드림. 이 순서가 바뀌면 안 됨
  - 매번 테이블을 reflect한 뒤 `drop_all`, `create_all` 해서 깨끗한 상태에서 채점
  - `TestClient(main.app)`는 서버를 띄우지 않고 앱에 가짜 HTTP 요청을 보내는 것
  - `NotImplementedError`는 미완성으로, `AssertionError`는 실패 메시지로 분류함

## 예제 코드

LAB 0: JSON 응답, HTML 응답, 경로·쿼리 매개변수 (`lab0_start/main.py`)

```python
from fastapi import FastAPI, Request
from fastapi.templating import Jinja2Templates
from datetime import datetime

app = FastAPI(title="마이 메모 앱")                 # title은 /docs 맨 위에 표시
templates = Jinja2Templates(directory="templates")

@app.get("/about")
async def about():
    return {"message": "이것은 마이 메모 앱의 소개 페이지입니다."}   # dict를 JSON으로

@app.get("/")
async def read_root(request: Request):              # 템플릿 렌더링에 request 필요
    return templates.TemplateResponse(
        request, "home.html", {"app_name": "마이 메모 앱", "date": datetime.now()}
    )

@app.get("/hello/{name}")
async def hello(name: str, age: int | None = None): # name은 경로, age는 쿼리
    return {"greeting": f"안녕하세요, {name}님!", "age": age}

@app.get("/health")
async def health():
    return {"status": "OK"}
```

```
GET /hello/네트          → {"greeting": "안녕하세요, 네트님!", "age": null}
GET /hello/네트?age=20   → {"greeting": "안녕하세요, 네트님!", "age": 20}
GET /hello/네트?age=abc  → 422
```

LAB 0: 템플릿 (`templates/home.html`)

```html
<h1>{{ app_name }}에 오신 것을 환영합니다!</h1>
<h1>현재 시각: {{ date.strftime("%Y년 %m월 %d일 %H:%M:%S") }}</h1>
```

LAB 1: DB 연결 + 모델 + 스키마 (`lab1_db/main.py`, STEP 1~2)

```python
DATABASE_URL = os.getenv(
    "DATABASE_URL",
    "mysql+pymysql://hyundai:hyundai@localhost:3306/my_memo_app?charset=utf8mb4",
)
engine = create_engine(DATABASE_URL, pool_pre_ping=True)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

# [STEP 1] 모델 = memo 테이블
class Memo(Base):
    __tablename__ = "memo"
    id = Column(Integer, primary_key=True, index=True)   # MySQL에서 AUTO_INCREMENT
    title = Column(String(100))                          # VARCHAR(100)
    content = Column(String(1000))

# [STEP 2] 스키마 = 요청/응답 JSON 모양
class MemoCreate(BaseModel):      # 생성: 둘 다 필수
    title: str
    content: str

class MemoUpdate(BaseModel):      # 수정: 둘 다 선택
    title: str | None = None
    content: str | None = None

class MemoOut(BaseModel):         # 응답
    model_config = ConfigDict(from_attributes=True)   # 모델 객체를 스키마로 변환 허용
    id: int
    title: str
    content: str

Base.metadata.create_all(bind=engine)   # 없는 테이블만 생성
```

점검 결과

```
LAB 0                              LAB 1
PASS  STEP 1  GET /about JSON      PASS  STEP 1  Memo 모델 컬럼
PASS  STEP 2  GET / 템플릿 렌더링   PASS  STEP 2  Pydantic 스키마
PASS  STEP 3  경로·쿼리 매개변수    FAIL  STEP 3  get_db 세션 → 미완성
결과: 3 / 3 통과                    ... 결과: 2 / 7 통과
```

## 막혔던 점 & 해결

- 문제: 홈 화면 시각이 자동으로 바뀌게 하려고 `<meta charset="UTF-8" http-equiv="refresh" content="100" />`처럼 한 태그에 몰아 씀. 코드 리뷰 때 지적받음
- 원인: `charset`과 `http-equiv="refresh"`는 서로 다른 meta 태그. 한 태그에 섞으면 브라우저에 따라 새로고침이 무시될 수 있음
- 해결: `<meta charset="UTF-8" />`, `<meta http-equiv="refresh" content="100" />` 두 줄로 나눠야 함. `content`는 몇 초마다 새로고침할지

## 다음에 할 것

- LAB 1 STEP 3~7: `get_db()`(`yield`로 세션 빌려주고 `finally`에서 close), `POST`/`GET`/`PUT`/`DELETE /memos/` CRUD, 없는 메모는 404

## 참고 자료

- [FastAPI 공식 문서: First Steps](https://fastapi.tiangolo.com/tutorial/first-steps/)
- [FastAPI 공식 문서: SQL (Relational) Databases](https://fastapi.tiangolo.com/tutorial/sql-databases/)
