# 2026-11-26 FastAPI 라우팅과 HTTP 메서드

## 오늘 배운 것

`fastapi_basic/step_routing`에서 `/items` 자원 하나로 GET·POST·PUT·DELETE를 다 만들어 봄. URL은 자원을 가리키고 동작은 메서드로 나눈다는 규칙을 익힘

- REST식으로 경로를 짤 때는 동사를 URL에 넣지 않음(`/getItem` 같은 건 X). 메서드로 구분함

  | 메서드 | 경로 | 하는 일 | 데이터 받는 곳 |
  |---|---|---|---|
  | GET | `/items/` | 목록 조회 | 쿼리 `?skip=0&limit=10` |
  | GET | `/items/{item_id}` | 하나 조회 | 경로 |
  | POST | `/items/` | 생성 | 요청 바디(JSON) |
  | PUT | `/items/{item_id}` | 수정 | 경로 + 바디 |
  | DELETE | `/items/{item_id}` | 삭제 | 경로 |

- 매개변수가 어디서 오는지는 FastAPI가 알아서 판단함
  - 경로에 `{item_id}`가 있으면 경로 매개변수
  - 경로에 없고 `int`·`str` 같은 단순 타입이면 쿼리 매개변수. `skip: int = 0`처럼 기본값이 있으면 선택
  - `dict`나 Pydantic 모델이면 요청 바디
- `skip`·`limit`으로 페이지를 나눔. `skip`개 건너뛰고 `limit`개만 가져오는 거라 SQL의 `OFFSET`·`LIMIT`과 같은 뜻
- `item: dict`로 받으면 아무 JSON이나 다 받아서, 필드가 빠지거나 타입이 틀려도 그냥 통과함. 다음 시간에 Pydantic `BaseModel`로 바꾸는 이유가 이것
- POST/PUT/DELETE는 브라우저 주소창으로 못 보냄(주소창은 항상 GET). `/docs`의 Try it out이나 Postman으로 테스트해야 함

## 예제 코드

`step_routing/main.py`

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items/{item_id}")
def read_item(item_id: int):                    # 경로 매개변수, int로 자동 변환
    return {"item_id": item_id}

@app.get("/items/")
def read_items(skip: int = 0, limit: int = 10): # 쿼리 매개변수, 둘 다 선택
    return {"skip": skip, "limit": limit}

@app.post("/items/")
def create_item(item: dict):                    # 바디(JSON) 통째로
    return {"item": item}

@app.put("/items/{item_id}")
def update_item(item_id: int, item: dict):      # 경로 + 바디
    return {"item_id": item_id, "updated_item": item}

@app.delete("/items/{item_id}")
def delete_item(item_id: int):
    return {"message": f"Item {item_id} has been deleted"}
```

```
GET    /items/3              → {"item_id": 3}
GET    /items/?skip=20       → {"skip": 20, "limit": 10}
GET    /items/abc            → 422 (int 변환 실패)
DELETE /items/3              → {"message": "Item 3 has been deleted"}
```

## 막혔던 점 & 해결

- 문제: `POST /items/`를 확인하려고 주소창에 `/items/`를 넣었더니 목록 조회(GET)가 실행됨
- 원인: 주소창 입력은 항상 GET 요청. 같은 경로라도 메서드가 다르면 다른 함수가 실행됨
- 해결: POST·PUT·DELETE는 `http://127.0.0.1:8000/docs`에서 Try it out으로 보내서 확인

## 참고 자료

- 부트캠프 실습 `fastapi_basic/step_routing`
- FastAPI 공식 문서: Path Parameters, Query Parameters
