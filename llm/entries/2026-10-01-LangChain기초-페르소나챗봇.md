# 2026-10-01 LangChain 기초와 페르소나 챗봇

## 오늘 배운 것

- 실습 환경 준비는 실행 환경 감지, 패키지 설치, API 키 로드 순서
  - `import google.colab`이 성공하는지로 Colab과 로컬 Jupyter를 구분함 (`IS_COLAB`)
  - API 키는 코드에 직접 적지 않음. Colab은 `userdata.get()`, 로컬은 `.env` 파일 + `load_dotenv()`로 환경 변수에 올려서 씀
- LangChain 패키지 구성
  - `langchain-core`: 인터페이스·추상 클래스 (`Runnable`, `ChatPromptTemplate` 등)
  - `langchain-openai`: OpenAI 전용 통합 (`ChatOpenAI`)
  - `langchain`: 위 패키지들을 묶은 메타 패키지
- 기본 체인은 프롬프트 템플릿과 모델을 파이프 `|`로 연결해서 만듦
  - `ChatPromptTemplate.from_messages([("system", ...), ("human", ...)])`로 역할별 메시지 템플릿을 만들고, `{변수}` 자리는 호출할 때 채움
  - `chain = prompt | llm`을 만들고 `chain.invoke({...})`로 실행. 답변 텍스트는 결과의 `.content`에 있음
- CLI 페르소나 챗봇 구조
  - `PERSONAS` 사전에 페르소나 이름별 system 프롬프트를 넣어 둠
  - `ask()`는 선택된 페르소나의 프롬프트를 넣어 체인을 호출
  - `handle_command()`는 `/`로 시작하는 입력을 명령어로 처리 (`/change`, `/persona`, `/help`, `/quit`)
  - `run_chatbot()`은 입력을 계속 받는 대화 루프. `/`로 시작하면 명령어, 아니면 질문으로 보냄
- 과제 5개로 챗봇을 확장함
  1. 대화 로그 저장: 답변마다 `시각·페르소나·질문·답변`을 리스트에 쌓아 두고 종료할 때 `chat_log.txt`로 저장
  2. 페르소나별 temperature: 페르소나 값을 `{"system", "temperature"}` 사전으로 바꾸고 `llm.bind(temperature=...)`로 호출마다 적용
  3. 페르소나를 JSON으로 분리: `json.dump(..., ensure_ascii=False)`로 저장, `json.load()`로 읽어 씀
  4. `/list` 명령어 추가: 페르소나 이름과 한 줄 소개 출력
  5. 답변 길이 제어: `ChatOpenAI(..., max_tokens=200)`으로 출력 토큰 상한 지정

## 예제 코드

```python
# 환경 준비: 실행 환경 감지 후 API 키 로드
try:
    import google.colab
    IS_COLAB = True
except ImportError:
    IS_COLAB = False

import os

if IS_COLAB:
    from google.colab import userdata
    os.environ["OPENAI_API_KEY"] = userdata.get("OPENAI_API_KEY")
else:
    from dotenv import load_dotenv
    load_dotenv()
```

```python
# 기본 체인 + 페르소나
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0.3)
prompt = ChatPromptTemplate.from_messages([
    ("system", "당신은 {role}입니다."),
    ("human", "{question}")
])
chain = prompt | llm

PERSONAS = {
    "분석가": "당신은 10년 차 데이터 분석가입니다. 수치와 근거를 들어 간결하게 답변하세요.",
    "개발자": "당신은 시니어 백엔드 개발자입니다. 코드 예시와 함께 실용적으로 답변하세요.",
    # ...
}

def ask(persona_name: str, question: str) -> str:
    result = chain.invoke({"role": PERSONAS[persona_name], "question": question})
    return result.content
```

```python
# 과제 1: 대화 로그 저장 (run_chatbot 안에서)
from datetime import datetime

log = []
# ... 답변을 받을 때마다
log.append(f"[{datetime.now().strftime('%H:%M:%S')}] [{persona}] {user_input} → {answer}")
# ... 종료할 때
with open("chat_log.txt", "w", encoding="utf-8") as f:
    f.write("\n".join(log))
```

```python
# 과제 2: 페르소나별 temperature
PERSONAS = {
    "분석가": {"system": "당신은 10년 차 데이터 분석가입니다. ...", "temperature": 0},
    "디자이너": {"system": "당신은 UX 디자이너입니다. ...", "temperature": 0.8},
    # ...
}

def ask(persona_name: str, question: str) -> str:
    p = PERSONAS[persona_name]
    persona_chain = prompt | llm.bind(temperature=p["temperature"])
    result = persona_chain.invoke({"role": p["system"], "question": question})
    return result.content
```

```python
# 과제 3: 페르소나를 JSON 파일로 분리
import json

with open("personas.json", "w", encoding="utf-8") as f:
    json.dump(PERSONAS, f, ensure_ascii=False, indent=2)

with open("personas.json", encoding="utf-8") as f:
    PERSONAS = json.load(f)
```

```python
# 과제 4: /list 명령어 (handle_command 안에 분기 추가)
if cmd == "/list":
    print("📋 페르소나 목록")
    for name in PERSONAS:
        print(f"- {name}: {PERSONA_INTRO[name]}")
```

```python
# 과제 5: max_tokens로 답변 길이 제한
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0.3, max_tokens=200)
chain = prompt | llm
```

## 막혔던 점 & 해결

- (기록 없음)

## 참고 자료

- 수업 자료 (LangChain 첫 만남, CLI 페르소나 챗봇 실습)
