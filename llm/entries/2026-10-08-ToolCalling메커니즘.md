# 2026-10-08 Tool Calling 메커니즘

## 오늘 배운 것

- LLM은 정적인 데이터로 학습해서 "지금 몇 시야?", "오늘 환율 알려줘", "우리 쇼핑몰 재고 몇 개야?" 같은 질문엔 접근할 수 없다고만 답함. 못 하는 걸 나눠 보면
  - 실시간 정보: 환율, 날씨, 주가
  - 현재 상태: 시각, 위치
  - 정확한 계산: 큰 수의 곱셈, 날짜 차이
  - 외부 시스템 접근: DB, API, 파일
- Tool Calling은 LLM이 직접 답하지 못하는 일을 외부 함수에 넘기는 방식
  - 지금까지는 체인에 부품을 더했다면(`prompt | llm | parser`), 이번엔 LLM 자체에 능력을 붙임(`llm.bind_tools([...])`)
  - **LLM은 도구를 직접 실행하지 않음.** "이 도구를 이 인자로 불러 달라"고 요청만 하고 실제 실행은 우리 코드가 함. 그래서 실행할지 말지, 권한, 입력 검증도 코드 쪽 책임
- `@tool` 데코레이터를 함수 위에 한 줄 붙이면 일반 파이썬 함수가 LangChain 도구가 됨. LLM은 아래 네 가지를 보고 언제 이 도구를 쓸지 판단함
  1. 함수명
  2. docstring (`"""..."""`): 제일 중요함. 도구를 언제, 어떻게 써야 하는지 LLM이 이걸 보고 판단
  3. 타입 힌트
  4. 반환값
  - `multiply.name`, `multiply.description`, `multiply.args`로 `@tool`이 자동으로 만든 메타데이터를 볼 수 있음. docstring과 타입 힌트가 LLM한테 주는 사용 설명서 역할
- `bind_tools()`로 도구를 LLM에 등록함. `llm.bind_tools([multiply])`가 돌려주는 건 평소처럼 쓰다가 필요할 때 도구 호출을 요청하는 LLM
- `tool_calls`를 보면 LLM이 뭘 하려는지 알 수 있음
  - 도구가 필요 없는 질문이면 `content`에 일반 답변이 오고 `tool_calls`는 빈 리스트 `[]`
  - 도구가 필요한 질문이면 `content`는 빈 문자열 `''`이고 `tool_calls`에 호출 정보가 채워짐
  - 호출 정보에는 어떤 도구를(`name`), 어떤 인자로(`args`), 호출 ID(`id`)가 들어 있음
- 전체 흐름은 4단계. LLM이 두 번 호출되고 그 사이에 도구가 한 번 실행됨
  1. 사용자 질문 (`HumanMessage`)
  2. LLM 1차 호출. 도구를 불러 달라는 응답이 옴 (`AIMessage`, `content`는 비어 있음)
  3. 우리가 도구를 실행하고 결과를 `ToolMessage`로 감싸 메시지에 추가 (`tool_call_id`로 어떤 요청의 결과인지 짝을 맞춤)
  4. LLM 2차 호출. 도구 결과를 읽고 최종 자연어 답변을 만듦 (`AIMessage`)
- 4단계를 `run_with_tools(question, tools)` 하나로 묶어 두면 도구와 질문만 바꿔 가며 테스트할 수 있음. 이 흐름을 자동화한 게 ReAct Agent
- 도구가 dict나 단순 타입 대신 `BaseModel` 객체를 돌려주게 해서 반환값도 정형화함
  - LangChain이 알아서 직렬화해 넘기기 때문에 LLM 입장에선 dict랑 똑같음. 달라지는 건 우리 파이썬 코드 쪽 안정성(자동 검증, 속성 접근)
  - 검색 실패는 `found=False`처럼 필드로 적고, 없는 값은 `Optional`로 두고 `None`
- 도구를 여러 개 한꺼번에 등록하면 LLM이 질문마다 맞는 도구를 고름. 일반 대화 질문에는 도구를 하나도 안 부름 (헬퍼의 `if not response.tool_calls: return response.content`가 이때 동작)
- Tool Calling은 도구 선택이 일관되도록 `temperature=0`을 권장
- 과제에서는 OpenAI API로 직접 다뤄 봄. LangChain이 감싸고 있던 구조가 그대로 보임
  - 도구는 `tools`에 이름·설명·파라미터(JSON Schema)를 적은 도구 명세로 전달함. 모델은 우리 코드를 못 보고 명세만 보니까, 명세가 사실상 모델을 위한 API 문서
  - 응답의 `finish_reason`이 `"tool_calls"`면 도구 실행이 필요하다는 뜻이고 이때 `content`는 `None`
  - `arguments`는 dict가 아니라 JSON 문자열이라서 `json.loads()`로 파싱해야 함
  - 결과는 `{"role": "tool", "tool_call_id": ..., "content": ...}` 메시지로 돌려줌
  - 함수 이름으로 실제 함수를 찾을 때는 허용된 함수만 넣어 둔 레지스트리(dict)를 씀. `eval()`이나 `globals()`로 찾으면 모델이 아무 함수나 실행하게 될 수 있음
  - `tool_choice`로 도구 사용 정책을 정함
    - `"auto"`(기본값): 도구를 쓸지 모델이 알아서 결정
    - `"none"`: 도구 안 씀
    - `"required"`: 꼭 하나 이상 도구를 호출
    - 특정 함수 지정: 그 도구를 강제로 호출
    - "안녕하세요!"를 네 가지 정책으로 보내 봤더니 `auto`·`none`은 텍스트로 답했고, `required`와 함수 강제는 인사말인데도 인자를 지어내서 도구를 호출함
  - Strict 모드(`"strict": true`)는 모델 출력이 스키마를 반드시 따르게 함. 모든 object에 `"additionalProperties": false`를 넣고, 모든 속성을 `required`에 나열하고, 선택 인자는 `"type": ["integer", "null"]`처럼 null 허용으로 적어야 함
  - 서로 독립적인 조회가 여러 건이면 한 응답에 `tool_calls`가 여러 개 옴(병렬 도구 호출). N개가 오면 `role="tool"` 메시지도 N개를 각각 맞는 `tool_call_id`로 돌려줘야 함
  - 도구 실행이 실패해도 예외를 던지지 않고 `{"error": "이유"}`를 tool 메시지로 돌려줌. 그러면 모델이 그걸 읽고 대안을 내거나 되물음
  - 에이전트 루프는 `tool_calls`가 없을 때까지 반복하되, `max_iterations`로 최대 반복 횟수를 걸어서 무한 루프와 비용 폭주를 막음
  - 예약·발송처럼 되돌리기 어려운 쓰기 작업은 실행 직전에 사람 승인 단계를 둠

## 예제 코드

```python
# @tool: docstring과 타입 힌트가 LLM에게 보내는 사용 설명서
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, ToolMessage
from langchain_core.tools import tool

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

@tool
def multiply(a: float, b: float) -> float:
    """두 수를 곱한 결과를 반환합니다.

    곱셈 계산이 필요할 때 사용하세요.
    예: 1234 * 5678, 100 * 1.5
    """
    return a * b

print(multiply.name)   # multiply
print(multiply.args)   # {'a': {'title': 'A', 'type': 'number'}, 'b': {'title': 'B', 'type': 'number'}}
```

```python
# bind_tools + tool_calls: LLM은 "이 도구를 써 달라"고 요청만 함
llm_with_tools = llm.bind_tools([multiply])

response1 = llm_with_tools.invoke("안녕! 너 누구야?")
print(response1.tool_calls)   # []  (도구 불필요, content에 일반 답변)

response2 = llm_with_tools.invoke("1234 곱하기 5678이 얼마야?")
print(response2.content)      # ''  (비어 있음)
print(response2.tool_calls)
# [{'name': 'multiply', 'args': {'a': 1234, 'b': 5678}, 'id': 'call_...', 'type': 'tool_call'}]
```

```python
# 4단계 흐름: 질문, 1차 호출, 도구 실행, 2차 호출
messages = [HumanMessage(content="1234 곱하기 5678이 얼마야?")]

response = llm_with_tools.invoke(messages)   # 1차 호출: 도구 호출 의도
messages.append(response)

tc = response.tool_calls[0]
result = multiply.invoke(tc["args"])         # 도구는 우리가 직접 실행, 결과 7006652.0
messages.append(ToolMessage(content=str(result), tool_call_id=tc["id"]))

final = llm_with_tools.invoke(messages)      # 2차 호출: 결과를 보고 최종 답변
print(final.content)                         # 1234 곱하기 5678은 7,006,652입니다.
```

```python
# 헬퍼 함수: 4단계를 하나로
def run_with_tools(question: str, tools: list, llm_obj=llm):
    """질문 + 도구 리스트를 받아 4단계 흐름을 실행하고 최종 답변 반환"""
    llm_with_tools = llm_obj.bind_tools(tools)
    messages = [HumanMessage(content=question)]

    response = llm_with_tools.invoke(messages)
    messages.append(response)

    if not response.tool_calls:   # 도구가 필요 없는 질문이면 바로 답변
        return response.content

    tool_map = {t.name: t for t in tools}
    for tc in response.tool_calls:
        result = tool_map[tc["name"]].invoke(tc["args"])
        messages.append(ToolMessage(content=str(result), tool_call_id=tc["id"]))

    return llm_with_tools.invoke(messages).content
```

```python
# 도구 반환값을 Pydantic으로: 검색 실패는 found=False, 없는 값은 Optional
from typing import Optional
from pydantic import BaseModel, Field

class ProductInfo(BaseModel):
    name: str = Field(description="제품명")
    price: Optional[int] = Field(default=None, description="가격(원), 없으면 None")
    stock: Optional[int] = Field(default=None, description="재고, 없으면 None")
    found: bool = Field(description="검색 성공 여부")

PRODUCTS = {
    "iPhone 15":   {"price": 1500000, "stock": 50},
    "Galaxy S24":  {"price": 1200000, "stock": 30},
}

@tool
def search_product(product_name: str) -> ProductInfo:
    """제품 이름으로 상품 정보를 조회합니다.

    Args:
        product_name: 정확한 제품 이름 (예: 'iPhone 15', 'Galaxy S24')
    """
    info = PRODUCTS.get(product_name)
    if info is None:
        return ProductInfo(name=product_name, found=False)
    return ProductInfo(name=product_name, price=info["price"], stock=info["stock"], found=True)
```

```python
# 도전 과제: 단위 변환기, 날짜 계산기 (직접 작성)
from datetime import date

class ConversionResult(BaseModel):
    original_value: float
    original_unit: str
    converted_value: float
    converted_unit: str

@tool
def convert_length(value: float, from_unit: str, to_unit: str) -> ConversionResult:
    """길이 단위를 변환합니다.

    Args:
        value: 변환할 값
        from_unit: 출발 단위 ('m', 'cm', 'km', 'inch', 'ft', 'mile')
        to_unit: 도착 단위 ('m', 'cm', 'km', 'inch', 'ft', 'mile')
    """
    to_m = {'m': 1.0, 'cm': 0.01, 'km': 1000.0, 'inch': 0.0254, 'ft': 0.3048, 'mile': 1609.344}
    return ConversionResult(
        original_value=value, original_unit=from_unit,
        converted_value=value * to_m[from_unit] / to_m[to_unit], converted_unit=to_unit,
    )

print(run_with_tools("180cm가 몇 미터야?", [convert_length]))   # 180cm는 1.8미터입니다.
print(run_with_tools("10km는 몇 마일이야?", [convert_length]))  # 10킬로미터는 약 6.21마일입니다.

class DateDiff(BaseModel):
    date1: str
    date2: str
    days: int
    weeks: int

@tool
def days_between(date1: str, date2: str) -> DateDiff:
    """두 날짜(YYYY-MM-DD) 사이의 일수, 주수를 반환합니다."""
    y1, m1, d1 = date1.split("-")
    y2, m2, d2 = date2.split("-")
    start = date(int(y1), int(m1), int(d1))
    end = date(int(y2), int(m2), int(d2))
    days = abs((end - start).days)
    return DateDiff(date1=date1, date2=date2, days=days, weeks=days // 7)

print(run_with_tools("2023-01-01과 2023-01-15 사이의 일수는?", [days_between]))
# 2023-01-01과 2023-01-15 사이의 일수는 14일이며, 주수로는 2주입니다.
```

```python
# OpenAI API로 직접: arguments는 JSON 문자열, 결과는 role="tool" 메시지로 (과제)
response = client.chat.completions.create(
    model=MODEL,
    messages=messages,
    tools=cs_tools,          # 사용 가능한 도구 명세 목록
)
assistant_msg = response.choices[0].message
print(response.choices[0].finish_reason)   # tool_calls
print(assistant_msg.content)               # None

# 허용된 함수만 등록한 레지스트리 (화이트리스트)
CS_TOOL_REGISTRY = {
    "get_order_status": get_order_status,
    "get_return_policy": get_return_policy,
}

# 모델의 tool_calls 응답을 먼저 대화 기록에 추가
messages.append({
    "role": "assistant",
    "content": assistant_msg.content,
    "tool_calls": [tc.model_dump() for tc in assistant_msg.tool_calls],
})

for tc in assistant_msg.tool_calls:
    func = CS_TOOL_REGISTRY[tc.function.name]
    args = json.loads(tc.function.arguments)   # 문자열을 dict로
    result = func(**args)
    messages.append({
        "role": "tool",
        "tool_call_id": tc.id,                 # 어떤 요청에 대한 결과인지 짝 맞추기
        "content": json.dumps(result, ensure_ascii=False),
    })
```

## 막혔던 점 & 해결

- (기록 없음)

## 참고 자료

- 수업 자료 (Tool Calling 실습, Tool Calling(Function Calling) 과제)
- [LangChain 공식 문서](https://www.langchain.com/): 용어는 docs에서 찾아보기
