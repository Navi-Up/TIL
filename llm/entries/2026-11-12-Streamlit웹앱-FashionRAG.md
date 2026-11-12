# 2026-11-12 Streamlit으로 FashionRAG 웹 앱 만들기

## 오늘 배운 것

- 노트북 칸으로 만든 FashionRAG를 주방 파일로 빼고, 브라우저에서 쓰는 웹 앱으로 바꿈
  - Streamlit 앱은 `streamlit run 파일.py`로 여는 별도 웹 서버라서 노트북 칸 안에서는 못 돌림. 앱 코드는 꼭 `.py` 파일이어야 함
  - 노트북에서는 `%%writefile 파일이름`으로 칸 내용을 파일로 저장하고(실행은 안 됨), `subprocess`로 서버를 띄우는 도우미 함수(`start_app()` / `stop_app()`)로 열고 닫음
- 로직(주방)과 화면(홀)을 나눔. 수업에서는 식당에 비유함
  - 손님은 웹 브라우저, 홀 직원은 `app.py`(주문 받고 결과를 화면에 보여 줌)
  - 주방은 `fashion_rag_core.py`. 사진 찾기, AI 답변 같은 실제 처리를 함
  - 노트북은 맛보기용. 손님이 오기 전에 주방 함수만 따로 테스트
  - 창고는 `fashion_dataset/`, `img_vdb/` (사진과 벡터 DB)
  - 이렇게 나누면 주방 함수만 노트북에서 따로 테스트하기 쉽고, 화면을 바꿔도 같은 함수를 다시 쓸 수 있음
- Streamlit은 버튼·입력 칸·슬라이더를 건드릴 때마다 **파일 전체를 1줄부터 다시 실행**함(rerun). 단순해서 배우기는 쉬운데 세 가지를 챙겨야 함

  | 고민 | 해결 도구 | 비유 |
  |---|---|---|
  | 보통 변수는 다시 실행될 때마다 지워짐 | `st.session_state` | 사물함 (손님마다 따로) |
  | 무거운 일을 매번 다시 함 | `@st.cache_resource` | 냉장고 (모델·DB 연결, 모든 손님이 같이 씀) |
  |  | `@st.cache_data` | 반찬통 (표·목록 같은 계산 결과) |
  | 한 글자 칠 때마다 실행됨 | `st.form` | 편지 봉투 (제출 버튼을 눌러야 한 번 실행) |

- 진행 상황은 콜백으로 알림. `ensure_dataset(progress=...)`, `index_images(progress=...)`에 "몇 개 했는지 알려 줄 함수"를 넘기는 식
  - 노트북은 `print`를, 웹 앱은 `st.progress` 막대를 채우는 람다를 넘김. 주방 함수는 하나로 두고 알리는 방법만 바꿔 끼우는 것
- `__file__`은 `.py`에만 있음. 주방 파일은 `os.path.dirname(os.path.abspath(__file__))`로 자기 폴더 기준 경로를 잡고, 노트북 칸에는 `__file__`이 없어서 노트북에서는 `os.getcwd()`를 씀
- `set_page_config`는 다른 `st` 명령보다 먼저 써야 함
- API 키가 없을 때 주방 파일을 불러오자마자 예외를 내면 빨간 오류가 화면 가득 뜸. 그래서 `check_api_key()`를 따로 두고, 앱에서 `try/except`로 받아 `st.error()`로 안내한 다음 `st.stop()`

## 예제 코드

rerun·사물함·냉장고·편지 봉투를 체험하는 미니 앱 (`hello_app.py`)

```python
st.write("이 스크립트가 실행된 시각:", time.strftime("%H:%M:%S"))  # 누를 때마다 바뀜

count = 0                                   # 다시 실행될 때마다 0
if "count" not in st.session_state:
    st.session_state.count = 0              # 맨 처음 한 번만
if st.button("+1 누르기"):
    count += 1
    st.session_state.count += 1             # 계속 남음

@st.cache_resource
def load_heavy_model():
    time.sleep(3)                           # 처음만 3초, 다음부터는 캐시
    return {"loaded_at": time.strftime("%H:%M:%S")}

with st.form("demo_form"):
    name = st.text_input("이름")
    submitted = st.form_submit_button("제출")  # 눌러야 그때 한 번 실행
```

FashionRAG 앱의 캐시·준비·질문 처리 (`app.py`)

```python
@st.cache_resource(show_spinner="CLIP 모델과 벡터 DB를 불러오는 중...")
def load_collection():
    return core.get_collection()

@st.cache_resource(show_spinner=False)
def load_chains(vision_model):              # 모델 이름별로 캐시 칸이 따로 생김
    return core.build_chains(vision_model=vision_model)

collection = load_collection()
if not st.session_state.get("data_ready"):  # 손님당 처음 한 번만 준비
    with st.status("데이터 준비 상태 확인 중...", expanded=True) as status:
        bar = st.progress(0.0, text="이미지 확인 중")
        core.ensure_dataset(progress=lambda d, t: bar.progress(d / t, text=f"이미지 저장 {d}/{t}"))
        core.index_images(collection, progress=lambda d, t: bar.progress(d / t, text=f"임베딩 색인 {d}/{t}"))
        status.update(label=f"준비 완료 - DB 이미지 {collection.count()}장", state="complete")
    st.session_state.data_ready = True

with st.form("ask_form", clear_on_submit=True):
    query_ko = st.text_input("스타일링에 대한 질문을 입력하세요:")
    submitted = st.form_submit_button("조언 받기")

if submitted and query_ko.strip():
    try:
        with st.spinner("번역 -> 이미지 검색 -> 스타일링 조언 생성 중..."):
            result = core.ask(collection, chains, query_ko.strip())
        st.session_state.history.insert(0, result)   # 최신 결과를 맨 앞에
    except Exception as e:
        st.error(f"처리 중 오류가 발생했습니다: {e}")
```

- 결과는 `st.columns`로 사진을 가로로 나란히 놓고, 최신 질문은 크게, 이전 질문은 `st.expander`로 접어서 보여 줌
- 실습 앱(`app_practice.py`)은 OpenAI 없이 CLIP + Chroma만으로 사진 검색. `st.slider("검색할 이미지 수", 1, 6, 3)`, 검색 기록장은 `st.session_state.searches`, 캡션은 `f"{pid} (거리 {dist:.3f})"`

## 막혔던 점 & 해결

코드 주석에 "원래 코드의 문제"로 적어 둔 것들

- 문제: 질문할 때마다 앱이 엄청 느림
  - 원인: rerun 때마다 약 600MB짜리 CLIP을 다시 불러옴
  - 해결: `load_collection()`을 `@st.cache_resource`로 감싸서 한 번만 불러옴
- 문제: 다른 버튼만 눌러도 AI를 또 호출함 (비용 나감)
  - 원인: 입력 칸에 글자가 남아 있어서 rerun 때마다 다시 처리됨
  - 해결: `st.form(..., clear_on_submit=True)`로 '조언 받기'를 눌렀을 때만 처리하고 입력 칸 비우기
- 문제: 처음 만든 앱이 첫 실행에서 멈춘 것처럼 보임
  - 원인: 실제로 멈춘 건 아니고 이미지 저장·임베딩 색인 같은 오래 걸리는 작업이 돌고 있었는데 화면에 아무 표시가 없었음
  - 해결: `st.status` + `st.progress`로 진행 막대를 보여 주고, `session_state.data_ready`로 준비 끝났다는 표시를 남겨서 다시 안 하게 함. 노트북에서 미리 한 번 준비해 두면 앱을 처음 켤 때 기다릴 필요 없음
- `app.py`를 고치면 브라우저 Rerun으로 바로 반영되는데, 주방 파일 `fashion_rag_core.py`를 고쳤으면 서버를 닫았다 다시 여는 게 안전함. 노트북에서도 고친 모듈을 다시 읽으려면 `importlib.reload(core)`가 필요
- 같은 포트(8501)에는 서버를 두 개 못 띄움. 다 쓰면 `stop_app()`으로 닫거나 다른 포트로 열기

## 참고 자료

- 수업 노트북 `FashionRAG_Streamlit_수업.ipynb` (Part 0~4, 확인 퀴즈)
- 실습 폴더 `streamlit-assistant`: `fashion_rag_core.py`, `app.py`, `hello_app.py`, `app_practice.py`
