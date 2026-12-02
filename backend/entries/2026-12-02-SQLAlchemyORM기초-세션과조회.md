# 2026-12-02 SQLAlchemy ORM 기초: 세션과 조회

## 오늘 배운 것

`step_orm_basic` 실습 01~04 (01은 12/1 오후, 02~04는 12/2). 회원 관리 v1·v2에서 SQL 문자열을 직접 쓰던 걸, 파이썬 클래스·객체로 DB를 다루는 ORM으로 바꿔 봄. 세션 만드는 방법 두 가지를 비교해 보고, sessionmaker + Depends 조합으로 입력·조회 API를 완성함

- 실습 01: 모델 정의 + `create_all`
  - `create_engine("mysql+pymysql://계정:비번@localhost:3306/fastapi_db")`로 엔진 만들고, `Base = declarative_base()`, `class User(Base)`에 `__tablename__` 지정
  - MySQL은 `String`에 길이를 꼭 줘야 함. `String`만 쓰면 `VARCHAR` 길이를 몰라서 `CompileError`
  - `Base.metadata.create_all(bind=engine)`은 테이블이 없으면 만들고 있으면 아무것도 안 함. 컬럼을 바꿔도 반영 안 됨
- 실습 01-2: Column 옵션
  - `primary_key=True, autoincrement=True`: 기본 키, 자동 증가
  - `nullable=False`: NOT NULL
  - `unique=True, index=True`: 중복 불가 + 검색용 인덱스
  - `default=True`: 값을 안 주면 파이썬 쪽에서 채움
  - `ForeignKey("parents.id")`: 다른 테이블 참조. 참조 대상 클래스가 없으면 `NoReferencedTableError`
  - `comment="..."`: 컬럼 설명, DB에 저장됨
  - `default=datetime.now`(함수 자체)와 `datetime.now()`(호출 결과)는 다름. 괄호를 붙이면 **모듈을 불러올 때 한 번** 계산된 시각이 모든 행에 똑같이 들어감. 괄호 없이 넘겨야 INSERT할 때마다 실행됨
- 세션은 DB 작업 단위. 객체를 `add`하고 `commit`해야 저장되고, `refresh`하면 DB가 만든 `id`를 다시 읽어 옴
- 세션 만드는 방법 두 가지

  | | 실습 02 `Session(bind=engine)` + `Depends(get_db)` | 실습 03 `SessionLocal = sessionmaker(...)` |
  |---|---|---|
  | 생성 | 매번 엔진을 넘겨 직접 생성 | 설정을 한 번 정해 둔 "세션 공장"에서 `SessionLocal()` |
  | 닫기 | `get_db`의 `finally`가 자동으로 | 함수 안에서 `try/finally`로 직접 |
  | 장점 | 라우터 코드가 짧음 | 설정(`autocommit=False, autoflush=False`)을 한곳에서 관리 |

  - 실습 04는 둘을 합친 형태. `get_db` 안에서 `SessionLocal()`을 쓰고 라우터는 `Depends(get_db)`로 받음. 실무에서도 이렇게 많이 쓴다고 함
  - `autoflush=False`는 쿼리를 날리기 전에 아직 commit 안 된 변경을 자동으로 DB에 보내지 않게 하는 옵션
- 실습 04: 입력 + 조회
  - 응답 모델에 `model_config = ConfigDict(from_attributes=True)`를 넣으면 ORM 객체를 dict로 안 바꾸고 객체 그대로 return해도 됨. 없으면 응답 검증에서 500
  - username이 중복이면 `db.commit()`에서 `IntegrityError`가 나는데, `db.rollback()` 하고 409로 응답. rollback을 안 하면 그 세션은 이후 작업이 다 실패함
  - 조회는 세 가지로 만들어 봄
    - `GET /users/?skip=&limit=`: `db.query(User).order_by(User.id).offset(skip).limit(limit).all()`, SQL로 치면 `ORDER BY id LIMIT ? OFFSET ?`
    - `GET /users/search?username=`: `db.query(User).filter_by(username=username).first()`, SQL로 치면 `WHERE username = ? LIMIT 1`
    - `GET /users/{user_id}`: `db.query(User).filter(User.id == user_id).first()`(`db.get(User, user_id)`와 같음), SQL로 치면 `WHERE id = ?`
  - `filter_by(이름=값)`은 키워드로, `filter(User.id == 값)`은 비교식으로 씀. `first()`는 결과가 없으면 `None`이라 404 처리
  - 경로 선언 순서 주의. `/users/search`를 `/users/{user_id}`보다 먼저 선언해야 함. 뒤에 두면 `"search"`를 `user_id`(int)로 해석하려다 422 남

## 예제 코드

Column 옵션 모델 + 기본값 확인 (`01_model_create_all/models_example.py`)

```python
class Parent(Base):
    __tablename__ = "parents"
    id = Column(Integer, primary_key=True, autoincrement=True)
    name = Column(String(50), nullable=False)

class Member(Base):
    __tablename__ = "members"
    id = Column(Integer, primary_key=True, autoincrement=True, comment="기본 키")
    username = Column(String(50), unique=True, nullable=False, index=True)
    is_active = Column(Boolean, default=True)
    created_at = Column(DateTime, default=datetime.now)   # 괄호 없이
    parent_id = Column(Integer, ForeignKey("parents.id"))

with Session(engine) as db:
    parent = Parent(name="개발팀")
    db.add(parent); db.commit()                     # commit 후 parent.id 사용 가능
    member = Member(username=f"lhj_{datetime.now():%H%M%S}", parent_id=parent.id, ...)
    db.add(member); db.commit(); db.refresh(member)
    print(member.is_active)                         # True, default가 채움
```

get_db + 입력·검색 (`04_read_users/main.py`)

```python
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)   # ORM 객체를 응답으로
    id: int
    username: str
    email: str

@app.post("/users/", response_model=UserOut, status_code=201)
def create_user(user: UserCreate, db: Session = Depends(get_db)):
    new_user = User(username=user.username, email=user.email)
    db.add(new_user)
    try:
        db.commit()
    except IntegrityError:
        db.rollback()
        raise HTTPException(409, "이미 존재하는 username입니다.")
    db.refresh(new_user)
    return new_user                                   # dict로 안 바꿔도 됨

@app.get("/users/search", response_model=UserOut)     # {user_id}보다 먼저
def search_user(username: str, db: Session = Depends(get_db)):
    user = db.query(User).filter_by(username=username).first()
    if user is None:
        raise HTTPException(404, "User not found")
    return user
```

## 막혔던 점 & 해결

- 문제: `models_example.py`를 두 번 실행하면 두 번째에 중복 에러
- 원인: `username`이 `unique=True`라 같은 이름을 또 넣을 수 없음
- 해결: `username = f"lhj_{datetime.now():%H%M%S}"`처럼 실행 시각을 붙여 매번 다른 이름으로 넣음
- 그리고 실습 01·02·04의 `email`을 `String(50)`으로 만들었는데 안내에는 120자로 되어 있었음. 실습 03에는 `UserCreate` 클래스가 두 번 들어가 있음(뒤의 것이 앞의 것을 덮어써서 동작은 같음). 둘 다 다음에 고쳐야 함

## 참고 자료

- 부트캠프 실습 `AIservice-fastapi_basic/step_orm_basic` (내 커밋: Navi-Up/AIservice-fastapi_basic)
- SQLAlchemy 문서: Declarative Mapping, Session Basics
