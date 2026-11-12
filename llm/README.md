# LLM

LLM 기반 서비스 개발(LangChain, 메모리, OutputParser, RAG 등)을 공부하면서 배운 내용을 날짜별로 기록하는 공간입니다.

## 기록 규칙

- 공부한 날마다 `entries/` 아래에 `YYYY-MM-DD-주제.md` 형식(주제는 한글)으로 새 파일을 추가합니다.
- 새 파일은 [TEMPLATE.md](./TEMPLATE.md) 형식을 따릅니다.
- 실습 노트북(`.ipynb`)은 올리지 않고, 핵심 코드만 글 안에 옮겨 적습니다.
- 파일을 추가/수정한 뒤 그날 배운 내용을 커밋 메시지로 남기고 커밋합니다. (예: `docs: 메모리와 대화 맥락 정리`)
- 아래 목록에 새 글 링크를 한 줄 추가합니다.

## 목록

<!-- 새 글을 추가할 때마다 아래에 한 줄씩 추가하세요. 최신 글이 위로 오도록 정렬합니다. -->

| 날짜 | 주제 | 링크 |
|------|------|------|
| 2026-11-12 | Streamlit으로 FashionRAG 웹 앱 만들기(rerun·session_state·cache_resource·st.form·로직/화면 분리) | [entries/2026-11-12-Streamlit웹앱-FashionRAG.md](./entries/2026-11-12-Streamlit웹앱-FashionRAG.md) |
| 2026-11-11 | CLIP 텍스트→이미지 검색 FashionRAG(OpenCLIP·Chroma ImageLoader·base64 data URL·비전 체인) | [entries/2026-11-11-CLIP이미지검색-FashionRAG.md](./entries/2026-11-11-CLIP이미지검색-FashionRAG.md) |
| 2026-11-10 | 그래프·표까지 검색하는 멀티모달 RAG(partition_pdf hi_res·요약 검색/원본 답변·MultiVectorRetriever) | [entries/2026-11-10-멀티모달RAG-그래프와표검색.md](./entries/2026-11-10-멀티모달RAG-그래프와표검색.md) |
| 2026-11-04 | PDF 종류 판별과 Unstructured 서버 파싱(PyMuPDF·스캔본 생성·UnstructuredLoader·by_title) | [entries/2026-11-04-PDF종류판별과Unstructured파싱.md](./entries/2026-11-04-PDF종류판별과Unstructured파싱.md) |
| 2026-11-01 | spaceH 청크 크기·오버랩 실험(고정 추출 블록·근거 문구 판정·800/80 잠정 선택·자동 판정 정정) | [entries/2026-11-01-청크크기와오버랩실험.md](./entries/2026-11-01-청크크기와오버랩실험.md) |
| 2026-11-01 | spaceH 검색·답변·권한 누출 평가(doc@k·ans@k·MRR·BM25/벡터/하이브리드 비교·채점기 버그·누출 0/674) | [entries/2026-11-01-RAG평가-검색답변권한누출.md](./entries/2026-11-01-RAG평가-검색답변권한누출.md) |
| 2026-10-22 | 소득세법 멀티 RAG 챗봇 설계(조문 정규식 분할·세율표 비전 OCR·계산/법령/상담 3봇·LLM 라우터·LangGraph 분기) | [entries/2026-10-22-소득세법멀티RAG챗봇설계.md](./entries/2026-10-22-소득세법멀티RAG챗봇설계.md) |
| 2026-10-21 | 팀 프로젝트 spaceH 기획·요구사항·기능 명세(P1~P3 우선순위·수용 기준·권한 매트릭스·공통 스키마·PII 마스킹) | [entries/2026-10-21-다중기업문서검색RAG-기획과명세.md](./entries/2026-10-21-다중기업문서검색RAG-기획과명세.md) |
| 2026-10-15 | 노동법 RAG 챗봇 개선과 평가(조문 단위 분할·MultiQueryRetriever·쟁점별 근거 선별·평가셋과 holdout·청크 크기 실험) | [entries/2026-10-15-노동법RAG챗봇개선과평가.md](./entries/2026-10-15-노동법RAG챗봇개선과평가.md) |
| 2026-10-14 | 순차 체인으로 리뷰와 문의 처리(PromptTemplate 두 방식·RunnablePassthrough.assign 누적·6단계 체인) | [entries/2026-10-14-순차체인으로리뷰와문의처리.md](./entries/2026-10-14-순차체인으로리뷰와문의처리.md) |
| 2026-10-12 | RAG 기초와 의미 검색(Document Loader·TextSplitter·임베딩·Chroma·MMR·출처 붙은 책봇) | [entries/2026-10-12-RAG기초와의미검색.md](./entries/2026-10-12-RAG기초와의미검색.md) |
| 2026-10-08 | Tool Calling 메커니즘(@tool·bind_tools·tool_calls·ToolMessage) | [entries/2026-10-08-ToolCalling메커니즘.md](./entries/2026-10-08-ToolCalling메커니즘.md) |
| 2026-10-07 | Pydantic 파이프라인(이력서 자동 검토·VOC 티켓 라우팅·PII 마스킹) | [entries/2026-10-07-Pydantic파이프라인.md](./entries/2026-10-07-Pydantic파이프라인.md) |
| 2026-10-07 | RunnableParallel과 다단계 체인(RunnableLambda·RunnablePassthrough·assign) | [entries/2026-10-07-RunnableParallel과다단계체인.md](./entries/2026-10-07-RunnableParallel과다단계체인.md) |
| 2026-10-06 | OutputParser와 Pydantic(StrOutputParser·PydanticOutputParser·5단계 패턴·batch) | [entries/2026-10-06-OutputParser와Pydantic.md](./entries/2026-10-06-OutputParser와Pydantic.md) |
| 2026-10-06 | Gradio로 챗봇 웹 UI 만들기(Interface·ChatInterface·Blocks·메모리 체인 결합) | [entries/2026-10-06-Gradio챗봇UI.md](./entries/2026-10-06-Gradio챗봇UI.md) |
| 2026-10-02 | 메모리와 대화 맥락(RunnableWithMessageHistory·session_id·trim_messages) | [entries/2026-10-02-메모리와대화맥락.md](./entries/2026-10-02-메모리와대화맥락.md) |
| 2026-10-01 | LangChain 기초(ChatPromptTemplate·LCEL 체인)와 페르소나 챗봇 | [entries/2026-10-01-LangChain기초-페르소나챗봇.md](./entries/2026-10-01-LangChain기초-페르소나챗봇.md) |
| 2026-09-11 | LangChain 입문: 프롬프트 역할과 메모리 클래스(system/user/assistant·메시지 Few-shot·ConversationBuffer/Window/SummaryMemory) | [entries/2026-09-11-LangChain입문-프롬프트역할과메모리클래스.md](./entries/2026-09-11-LangChain입문-프롬프트역할과메모리클래스.md) |
| 2026-09-10 | Few-shot과 CoT 프롬프팅(Zero/One/Few-shot 비교·유형 라벨·CoT 4단계 부서 배정·하이브리드 라우팅) | [entries/2026-09-10-FewShot과CoT프롬프팅.md](./entries/2026-09-10-FewShot과CoT프롬프팅.md) |
