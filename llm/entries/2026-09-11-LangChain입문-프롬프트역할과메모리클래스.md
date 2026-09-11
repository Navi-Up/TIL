# 2026-09-11 LangChain 입문: 프롬프트 역할과 메모리 클래스

## 오늘 배운 것

- LangChain은 LLM 호출 한 번으로 끝내지 않고 입력 분석, 검색, 정리, 생성 같은 여러 단계를 하나의 체인으로 묶어 주는 프레임워크
  - LCEL은 단계를 `|`로 이어 붙여서 데이터가 흐르는 경로를 선언적으로 적는 문법. 보통 `prompt | llm | parser` 모양
  - 실습 패키지: `langchain`, `langchain-openai`, `streamlit`, `faiss-cpu`, `python-dotenv`, `tiktoken`
- API 키 관리: OpenAI API는 ChatGPT 요금제와 별개인 사용량 기반 유료 서비스라서, 키가 새면 남이 내 돈으로 호출할 수 있음
  - 키는 `.env`에 두고 `load_dotenv()` 다음 `os.getenv("OPENAI_API_KEY")`로 읽음. `.env`는 깃허브에 올리지 않음
  - 발급된 키는 한 번만 보이니까 바로 안전한 곳에 보관
- `PromptTemplate`과 `ChatPromptTemplate` 차이
  - `PromptTemplate.from_template("'{topic}'에 대해 ...")`는 문자열 하나짜리 틀. `prompt.format(topic="LangChain")`으로 빈칸만 채운 문장을 확인할 수 있음
  - `ChatPromptTemplate.from_messages([...])`는 역할이 붙은 메시지 목록
- 프롬프트의 세 역할
  - system: 모델의 성격·역할을 정함 ("너는 친절한 여행 전문가야")
  - user(human): 사용자의 실제 질문 ("가을에 2박 3일 여행지 추천해줘")
  - assistant: 모델이 앞에서 했던 답 ("부산, 여수, 속초가 좋아요")
  - assistant 메시지를 직접 넣어 두면 "앞에서 이렇게 대답했다"는 맥락이 생김. 그래서 마지막 user가 "그럼 부산으로 일정표 짜줘"라고만 해도 이어서 답함
  - 변수가 없는 프롬프트는 `chain.invoke({})`처럼 빈 딕셔너리로 실행
- 메시지로 Few-shot 하기: user/assistant 쌍을 예시로 몇 개 넣고 마지막에 `("user", "{question}")`을 두면 모델이 예시의 말투·형식을 따라 함 (백종원 충청도 말투 예제, `temperature=0.8`)
  - 파인튜닝 없이 프롬프트 안의 예시만으로 말투나 작업 형식을 맞출 수 있다는 게 좋음
- Q&A 챗봇 실습: system에 "① 정의 ② 이유(중요성) ③ 쉬운 예시를 반드시 포함"을 넣고 `{question}`만 바꿔 쓰는 체인. "REST API란?"에 세 부분이 다 들어간 답이 나옴
- 메모리 클래스 3종 (`langchain_classic.memory`)
  - `ConversationBufferMemory`: 대화 전체를 그대로 저장. 짧은 대화나 디버깅용
  - `ConversationBufferWindowMemory(k=2)`: 최근 k번의 주고받기만 남김. 실시간 채팅에서 토큰 아낄 때
  - `ConversationSummaryMemory(llm=llm)`: LLM이 지난 대화를 요약해서 저장. 긴 대화의 맥락 유지용
  - 쓰는 흐름은 셋 다 같음. `load_memory_variables({})["history"]`로 꺼내서 `MessagesPlaceholder("history")` 자리에 넣어 호출하고, `save_context({"input": ...}, {"output": ...})`로 저장
  - 세 클래스 모두 실행하면 `LangChainDeprecationWarning`이 뜸 (0.3.1부터 deprecated, 2.0에서 제거 예정). 이후 수업에서는 `RunnableWithMessageHistory`로 넘어감
- RAG와 Streamlit 미리 보기 (lesson02, 셀은 읽기만 하고 실행 결과는 없음)
  - RAG가 필요한 이유: 학습 이후의 최신 정보나 사내·전문 분야 문서는 LLM이 모름. 그래서 문서를 청크로 나눠 임베딩하고 벡터DB에 저장해 둔 뒤, 질문과 가까운 청크를 찾아 프롬프트에 같이 넣음
  - 파인튜닝과 달리 모델은 그대로 두고 벡터DB만 갱신하면 새 지식이 바로 반영됨
  - 예제 구성: `PyPDFLoader` → `RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)` → `OpenAIEmbeddings` + `FAISS` → `as_retriever(search_kwargs={"k": 3})`
  - Streamlit은 `streamlit run app.py`로 띄우고 `localhost:8501`에서 확인. 입력 위젯(`st.text_input`, `st.selectbox`, `st.file_uploader` 등)과 출력 요소(`st.write`, `st.dataframe`, `st.bar_chart` 등)가 있음

## 예제 코드

system / user / assistant 역할로 맥락 만들기

```python
llm = ChatOpenAI(model="gpt-5-nano", temperature=0.7)

prompt = ChatPromptTemplate.from_messages([
    ("system", "너는 친절한 여행 전문가야. 사용자의 취향에 맞게 국내 여행지를 추천하고, 일정도 구체적으로 제안해줘."),
    ("user", "가을에 2박 3일로 갈만한 국내 여행지를 추천해줘."),
    ("assistant", "부산, 여수, 속초가 좋을 것 같아요! 각각 바다와 음식, 분위기가 다르니 선택에 따라 즐길 거리가 달라요."),
    ("user", "그럼 이번엔 부산으로 2박 3일 일정표를 만들어줘.")
])

chain = prompt | llm | StrOutputParser()
result = chain.invoke({})   # 채울 변수가 없으므로 빈 dict
```

Window 메모리로 연속 대화

```python
from langchain_classic.memory import ConversationBufferWindowMemory
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

memory = ConversationBufferWindowMemory(k=2, return_messages=True)

prompt = ChatPromptTemplate.from_messages([
    ("system", "너는 여행 전문가야. 사용자의 질문에 친절하게 답해줘."),
    MessagesPlaceholder(variable_name="history"),  # 이전 대화가 들어갈 자리
    ("human", "{input}")
])
chain = prompt | llm

inputs = ["부산 여행지 추천해줘.", "대한 민국의 수도는 어디야?",
          "서울의 인구는 몇명이야?", "내가 아까 추천해달라고 한 어행지는 어디야?"]

for user_input in inputs:
    history = memory.load_memory_variables({})["history"]
    result = chain.invoke({"history": history, "input": user_input})
    memory.save_context({"input": user_input}, {"output": result.content})
```

요약 메모리로 만든 여행 비서 (실습 과제)

```python
memory = ConversationSummaryMemory(llm=llm, return_messages=True)

prompt = ChatPromptTemplate.from_messages([
    ("system",
     "너는 여행 비서 트래블GPT야. "
     "사용자의 여행 루트를 기억하고, 이전 여행 내용을 바탕으로 다음 도시를 추천해줘. "
     "답변에는 반드시 '이전 여행 내용을 바탕으로 추천드리면,' 이라는 문구를 포함해야 해."),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}")
])
# 부산, 여수, 강릉 순서로 질문하고 끝나면 memory.buffer로 요약본 확인
```

## 막혔던 점 & 해결

- 문제: Window 메모리(`k=2`) 실습에서 네 번째 질문 "내가 아까 추천해달라고 한 여행지는 어디야?"에 "아까 구체적인 장소를 하나로 확정해 드린 적은 없어요"라고 답하고 서울 여행지를 추천함
- 원인: `k=2`라서 최근 두 번의 주고받기(수도 질문, 인구 질문)만 남고 첫 번째 "부산 여행지" 대화는 지워짐. 남은 대화가 서울 이야기뿐이라 서울로 이어 감
- 해결: 고장이 아니라 Window 메모리가 원래 그렇게 동작하는 것. 오래된 대화를 버려 토큰을 아끼는 대신 앞의 맥락을 잃음. 앞의 맥락이 중요하면 Buffer나 Summary 메모리를 써야 함
- 요약 메모리 과제에서 "반드시 '이전 여행 내용을 바탕으로 추천드리면,'을 넣어라"라고 했더니, 이전 여행이 없는 첫 번째 답변에도 그 문구가 붙어 나옴. "반드시"라고 쓰면 상황과 상관없이 지킴
- `ConversationSummaryMemory`의 `memory.buffer`를 찍어 보니 요약이 생각보다 짧지 않았고 일정 세부 내용까지 길게 남아 있었음. 요약한다고 꼭 짧아지는 건 아님

## 참고 자료

- 수업 노트북: LangChain으로 만드는 웹 기반 챗봇 실습 lesson01(과정 소개·프롬프트·Q&A 챗봇·메모리), lesson02(RAG·Streamlit·복습 문제·최종 프로젝트 안내)
- 실습 환경: Python 3.11 Conda 가상환경, `pip install -r requirements.txt`
