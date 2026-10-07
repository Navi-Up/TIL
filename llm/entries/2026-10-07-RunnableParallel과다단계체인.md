# 2026-10-07 RunnableParallel과 다단계 체인

## 오늘 배운 것

- Runnable은 prompt, llm, parser, chain이 다 같이 따르는 LangChain의 공통 인터페이스. 그래서 서로 `|`로 이어 붙일 수 있음
  - 모든 Runnable에 `invoke()`(1건 실행), `batch()`(여러 입력 병렬 처리), `stream()`(조각 단위 출력)이 있음
  - Runnable 두 개를 `|`로 이으면 `RunnableSequence`가 됨. 순서가 바뀌면 결과도 바뀜
- `RunnableLambda`는 일반 파이썬 함수를 Runnable로 바꿔서 체인에 끼워 넣음
  - 체인 뒤에 일반 함수를 `|`로 바로 붙여도 알아서 `RunnableLambda`로 감싸져 돌아가긴 하는데, 의도가 보이게 명시적으로 쓰라고 함
  - `prompt | llm | StrOutputParser() | RunnableLambda(f)`면 `f`는 LLM 답변 문자열(`str`)을 입력으로 받음
- `RunnableParallel`은 같은 입력으로 여러 체인을 동시에 돌리고, 결과를 지정한 키 이름으로 묶은 딕셔너리로 돌려줌
  - `invoke`를 순서대로 여러 번 하면 LLM 호출 시간이 쌓여서 느리고, 작업이 늘수록 코드도 길어지고 데이터 흐름이 헷갈림. `batch`·`stream` 같은 LCEL 장점도 못 살림
  - 2초짜리 체인 3개 기준(이상적인 경우) 순차는 6초, 병렬은 약 2초
  - LLM API 호출처럼 응답을 기다리는 I/O 대기 작업에서 특히 효과가 큼
  - LLM 호출 횟수는 같아서 비용도 같음. 다만 동시 호출이 많으면 rate limit 주의
- dict를 `|`와 같이 쓰면 자동으로 `RunnableParallel`로 바뀜. `{"analysis": analysis_chain, "reply": reply_chain} | combine_step` 같은 식
  - 단독으로 선언한 dict에는 `.invoke()`를 바로 못 부르니까 따로 쓸 때는 `RunnableParallel`을 명시하는 게 좋음
- `RunnablePassthrough`는 입력을 안 바꾸고 그대로 통과시킴. 원본과 결과를 같이 돌려주고 싶을 때 씀
  - `RunnableParallel(analysis=analysis_chain, original_review=RunnablePassthrough())`에 `{"review": "좋아요!"}`를 넣으면 `original_review`에는 문자열이 아니라 입력 dict 전체(`{"review": "좋아요!"}`)가 들어감
  - `RunnableLambda(lambda x: x)`와 결과는 같은데 "그대로 넘긴다"는 의도가 더 잘 보임
- `RunnablePassthrough.assign()`은 입력 dict를 유지한 채 새 키를 추가함
  - `RunnablePassthrough.assign(analysis=analysis_chain)`에 `{"review": "좋아요!"}`를 넣으면 `{"review": "좋아요!", "analysis": ReviewAnalysis(...)}`가 나옴
- 다단계 체인은 이전 단계 결과를 다음 단계가 입력으로 쓰는 체인. 같은 입력으로 동시에 돌리는 병렬과는 다름
  - 분석 결과로 답장을 쓰는 경우엔 중간에 `RunnableLambda`를 둬서 분석 결과를 다음 프롬프트가 원하는 변수 형식으로 다시 짜 줌
  - 마지막 `StrOutputParser()`는 `AIMessage`에서 텍스트만 꺼내 문자열로 반환
- 상황별로 쓰는 것
  - 같은 입력으로 여러 결과가 필요하면 `RunnableParallel`
  - 이전 결과를 다음 단계가 써야 하면 `.assign()` + 다단계 체인
  - 일반 함수를 체인에 끼울 땐 `RunnableLambda`
  - 원본과 결과를 같이 돌려줄 땐 `RunnablePassthrough`
- 디버깅할 때
  - 각 단계를 따로 `invoke`해서 중간 결과를 찍어 봄
  - `chain.get_graph().print_ascii()`로 체인 구조를 그려 봄
  - 중간 값을 출력하는 함수를 `RunnableLambda`로 끼워 넣음
- 작업이 단순하고 디버깅이 더 중요하면 LCEL 대신 그냥 파이썬 함수로 묶는 게 나을 수도 있음

## 예제 코드

```python
# RunnableLambda: 일반 함수를 Runnable로
from langchain_core.runnables import RunnableLambda

def add_one(x):
    return x + 1

r_add = RunnableLambda(add_one)
print(r_add.invoke(3))          # 4
print(r_add.batch([1, 2, 3]))   # [2, 3, 4]
```

```python
# | 로 연결하면 RunnableSequence, 순서가 바뀌면 결과도 달라짐
r_add = RunnableLambda(lambda x: x + 1)
r_double = RunnableLambda(lambda x: x * 2)

chain_a = r_add | r_double
chain_b = r_double | r_add
print(chain_a.invoke(3))   # 8  ((3 + 1) * 2)
print(chain_b.invoke(3))   # 7  (3 * 2 + 1)
print(type(chain_b))       # <class 'langchain_core.runnables.base.RunnableSequence'>
```

```python
# RunnableParallel: 같은 입력을 여러 Runnable에 동시에 넣고 키별 dict로 받기
from langchain_core.runnables import RunnableLambda, RunnableParallel, RunnablePassthrough

analyzer = RunnableParallel(
    original=RunnablePassthrough(),              # 입력 그대로 통과
    upper=RunnableLambda(lambda x: x.upper()),
    length=RunnableLambda(lambda x: len(x)),
)
print(analyzer.invoke("hello"))
# {'original': 'hello', 'upper': 'HELLO', 'length': 5}

analyzer = RunnableParallel(
    total=RunnableLambda(lambda x: sum(x)),
    average=RunnableLambda(lambda x: sum(x) / len(x)),
    max=RunnableLambda(lambda x: max(x)),
)
print(analyzer.invoke([10, 20, 30]))
# {'total': 60, 'average': 20.0, 'max': 30}
```

```python
# LLM 체인도 Runnable이라 invoke / batch / stream을 그대로 사용
from dotenv import load_dotenv
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_openai import ChatOpenAI

load_dotenv()

prompt = ChatPromptTemplate.from_template("{topic}에 대해 {person}처럼 설명해줘")
model = ChatOpenAI(model="gpt-4o-mini")
parser = StrOutputParser()

chain = prompt | model | parser

print(chain.invoke({"topic": "인공지능", "person": "친절한 초등학교 선생님"}))

results = chain.batch([
    {"topic": "블록체인", "person": "무서운 사람"},
    {"topic": "클라우드", "person": "컴퓨터 전문가"},
])
for result in results:
    print("-", result)

for chunk in chain.stream({"topic": "양자 컴퓨터", "person": "잔인한 사람"}):
    print(chunk, end="", flush=True)
```

```python
# 교재 예시 패턴 정리: 원본 보존, .assign(), 다단계 체인
# (analysis_chain은 리뷰를 ReviewAnalysis 객체로 분석하는 체인, reply_prompt는 답장용 프롬프트)

# 원본과 결과를 함께 반환
chain = RunnableParallel(
    analysis=analysis_chain,
    original_review=RunnablePassthrough(),
)
result = chain.invoke({"review": "좋아요!"})
# result["original_review"] == {"review": "좋아요!"}

# 입력 dict를 유지한 채 analysis 키 추가
chain = RunnablePassthrough.assign(analysis=analysis_chain)
result = chain.invoke({"review": "좋아요!"})
# {"review": "좋아요!", "analysis": ReviewAnalysis(...)}

# 다단계 체인: 분석 결과를 다음 프롬프트가 요구하는 변수 형식으로 재구성해서 넘김
multi_step = (
    RunnablePassthrough.assign(analysis=analysis_chain)
    | RunnableLambda(lambda x: {
        "review": x["review"],
        "rating": x["analysis"].rating,
        "sentiment": x["analysis"].sentiment,
    })
    | reply_prompt
    | llm
    | StrOutputParser()
)
```

## 막혔던 점 & 해결

- 문제: `RunnableLambda`를 쓰려고 `pip install`로 설치를 시도했는데 `ERROR: Could not find a version that satisfies the requirement RunndableLambda` / `No matching distribution found`가 나옴
- 원인: `RunnableLambda`는 따로 설치하는 패키지가 아니라 `langchain_core.runnables` 안에 있는 클래스였음. 이름도 `RunndableLambda`로 오타를 냄
- 해결: 설치 없이 `from langchain_core.runnables import RunnableLambda`로 import해서 사용

## 참고 자료

- 수업 자료 (RunnableParallel과 다단계 체인), 모닝 테스트 (LCEL 체인 결합 기본개념 평가)
- [LangChain 공식 문서](https://www.langchain.com/): 용어는 docs에서 찾아보기
