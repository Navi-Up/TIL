# 2026-10-06 OutputParser와 Pydantic

## 오늘 배운 것

- `prompt | llm`으로 리뷰를 분석하면 답은 잘 나오는데 형식이 매번 조금씩 다름. 평점·감정·키워드를 쓰려면 텍스트에서 일일이 뽑아내야 해서 리뷰가 수백 건이면 사실상 처리가 안 됨
  - 원하는 건 `rating = 5`, `sentiment = "positive"`, `keywords = ["카메라", "화질"]` 같은 정형 데이터
  - 비정형으로 오는 답변을 정형 데이터로 받게 해 주는 게 OutputParser와 Pydantic
- 체인 끝에 파서를 하나 붙이는 것만으로 출력이 달라짐
  - `prompt | llm`은 `AIMessage`가 나와서 `.content`로 꺼내야 함
  - `prompt | llm | StrOutputParser()`는 문자열이 나와서 바로 쓸 수 있음
  - `prompt | llm | PydanticOutputParser`는 Pydantic 객체가 나와서 속성으로 접근함
- Pydantic은 LangChain과는 별개 라이브러리. 데이터의 구조와 타입을 클래스로 정의해 두면 자동으로 검증해 줌
  - 일반 dict는 키 오타(`emial`), 잘못된 타입(`age="삼십"`), 필수 필드 누락이 있어도 그냥 통과했다가 나중에 쓸 때 에러가 남
  - Pydantic은 만드는 순간에 검증함. `age="30"`은 정수 30으로 알아서 바꾸고, `age="삼십"`은 `ValidationError`를 냄
- Pydantic 문법
  - `BaseModel`을 상속하면 클래스가 스키마가 됨
  - 타입 힌트는 `str`, `int`, `float`, `bool`, `list[str]` 등
  - `Field`에 `description`으로 설명을 붙이고 `ge`(최소)·`le`(최대)로 범위를 제한
  - `Literal`은 정해진 값만 허용. 정의에 없는 값을 넣으면 에러
  - `Optional`은 있을 수도 없을 수도 있는 필드. 기본값을 `None`으로 둠
- LLM과 Pydantic을 연결하는 5단계
  1. 스키마 정의 (`BaseModel`)
  2. 파서 생성 (`PydanticOutputParser(pydantic_object=스키마)`)
  3. 프롬프트에 `{format_instructions}` 자리를 만들고 `.partial(format_instructions=parser.get_format_instructions())`로 채움
  4. LLM (분류·추출은 일관성이 중요해서 `temperature=0`)
  5. 체인 조립 (`prompt | llm | parser`)
  - `get_format_instructions()`는 스키마의 필드명·타입·설명을 읽어서 "이런 형식으로 답하라"는 지시문을 만들어 줌. 이게 system 프롬프트에 들어감
  - LLM은 `Field`의 `description`으로 맥락을, 타입으로 형식을, `ge`/`le` 같은 옵션으로 범위를 알게 됨
- 케이스가 바뀌어도 바꾸는 건 스키마, 프롬프트(system 메시지), 입력 텍스트 세 가지뿐이고 체인 조립은 매번 같았음
  - 리뷰 분석: `Literal`로 카테고리를 제한하니 LLM이 마음대로 새 카테고리를 못 만듦. `Optional[str]`인 개선 제안은 있을 때만 채워짐
  - 고객 문의 라우팅: 카테고리·긴급도·담당팀을 한 번에 정함
  - 이력서 정보 추출: `list[str]`로 기술 스택이 리스트로 나오고, 안 적혀 있는 희망 연봉은 `Optional[int]`라 `None`
  - 뉴스 다중 태깅: `list[Literal[...]]`로 태그 여러 개를 같이 고름
  - 이메일 분류: `bool` 필드로 답장이 필요한지를 참/거짓으로 받음
- `[chain.invoke(x) for x in inputs]`를 `chain.batch(inputs)`로 한 줄만 바꾸면 여러 건을 병렬로 처리함
  - 리뷰 5건 기준 `for` 루프 5.16초, `batch` 1.14초 (약 4.5배)
  - 결과도 Pydantic 객체 리스트라 그대로 쓸 수 있음

## 예제 코드

```python
# Pydantic 단독: 자동 변환과 검증
from pydantic import BaseModel

class Person(BaseModel):
    name: str
    age: int
    email: str

person = Person(name="현대", age="30", email="hyundai@example.com")   # "30"이 30으로 자동 변환
person = Person(name="현대", age="삼십", email="hyundai@example.com")  # ValidationError
```

```python
# 5단계: 스키마, 파서, 프롬프트, LLM, 체인
from typing import Literal
from pydantic import BaseModel, Field
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import PydanticOutputParser

# 1) 스키마
class ReviewAnalysis(BaseModel):
    rating: int = Field(description="평점 1-5점", ge=1, le=5)
    sentiment: Literal["positive", "negative", "neutral"] = Field(description="감정")
    keywords: list[str] = Field(description="핵심 키워드 3개")
    summary: str = Field(description="한 문장 요약")

# 2) 파서
parser = PydanticOutputParser(pydantic_object=ReviewAnalysis)

# 3) 프롬프트: {format_instructions}에 파서가 만든 지시문이 들어감
prompt_v3 = ChatPromptTemplate.from_messages([
    ("system",
     "당신은 리뷰 분석가입니다. 모든 텍스트는 한국어로 작성하세요.\n\n"
     "{format_instructions}"),
    ("human", "리뷰: {review}")
]).partial(format_instructions=parser.get_format_instructions())

# 4) LLM
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

# 5) 체인
chain_v3 = prompt_v3 | llm | parser

result = chain_v3.invoke({"review": "이 카메라 진짜 좋아요! 가격도 싸고 화질도 최고!"})
print(type(result).__name__)   # ReviewAnalysis
print(result.rating)           # 5
print(result.sentiment)        # positive
print(result.keywords)         # ['카메라', '가격', '화질']
```

```python
# Optional과 Literal: 있을 때만 채워지는 필드, 정해진 값만 허용하는 필드
from typing import Optional

class ReviewFull(BaseModel):
    rating: int = Field(description="평점 1-5점", ge=1, le=5)
    sentiment: Literal["positive", "negative", "neutral"] = Field(description="감정")
    category: Literal["품질", "가격", "배송", "디자인", "기타"] = Field(description="리뷰가 다루는 영역")
    keywords: list[str] = Field(description="핵심 키워드 3개")
    improvement: Optional[str] = Field(default=None, description="개선 제안 (있으면, 없으면 None)")
```

```python
# list[Literal]: 여러 개를 동시에 선택 / bool: 참·거짓 판단
class NewsAnalysis(BaseModel):
    title: str = Field(description="기사의 짧은 제목 (15자 이내)")
    topics: list[Literal["정치", "경제", "사회", "기술", "문화", "스포츠", "건강", "환경"]] = Field(
        description="해당하는 모든 주제 태그 (복수 선택)"
    )
    importance: Literal[1, 2, 3, 4, 5] = Field(description="중요도 1-5")
    one_line: str = Field(description="기사 한 줄 요약")

class EmailTriage(BaseModel):
    category: Literal["업무", "개인", "광고", "스팸"] = Field(description="이메일 카테고리")
    priority: Literal["low", "medium", "high"] = Field(description="우선순위")
    requires_reply: bool = Field(description="답장이 필요한 메일인지")
    suggested_action: Literal["즉시 답장", "오늘 중 답장", "보관", "삭제"] = Field(description="추천 액션")
    one_line: str = Field(description="한 줄 요약")
```

```python
# batch: for 루프(순차) vs batch(병렬)
import time

test_reviews = [
    {"review": "정말 좋은 제품이에요!"},
    {"review": "배송이 너무 느려요."},
    {"review": "가격 대비 만족합니다."},
    {"review": "포장이 부실했어요."},
    {"review": "디자인이 예뻐요."},
]

start = time.time()
results_seq = [chain_review.invoke(x) for x in test_reviews]
print(f"for 루프: {time.time() - start:.2f}초")   # 5.16초

start = time.time()
results_batch = chain_review.batch(test_reviews)
print(f"batch: {time.time() - start:.2f}초")       # 1.14초

for review, result in zip(test_reviews, results_batch):
    print(f"{result.rating}/5 | {result.sentiment} | {review['review']}")
```

## 막혔던 점 & 해결

- (기록 없음)

## 참고 자료

- 수업 자료 (OutputParser와 Pydantic 실습)
- [Pydantic 공식 문서](https://docs.pydantic.dev/)
- [LangChain 공식 문서](https://www.langchain.com/): 용어는 docs에서 찾아보기
