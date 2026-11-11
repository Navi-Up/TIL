# 2026-11-11 CLIP 이미지 검색으로 만드는 FashionRAG

## 오늘 배운 것

- 멀티모달 RAG: 모달리티(modality)는 데이터 종류(텍스트, 이미지, 음성, 영상 등). 일반 RAG가 텍스트 문서를 검색한다면 멀티모달 RAG는 이미지를 검색해서, 이미지를 볼 수 있는 LLM(비전 모델)에 넘겨 답하게 함
- 오늘 만든 FashionRAG는 한국어로 질문하면 비슷한 패션 사진 2장을 찾아 보여 주고 스타일링 조언을 해 줌

  | 단계 | 함수 | RAG 역할 |
  |---|---|---|
  | ① 질문 번역 | `translate(query_ko, "English")` | 전처리 |
  | ② 이미지 검색 | `query_db(image_vdb, query_en)` | **R**etrieval |
  | ③ 프롬프트 입력 구성 | `format_prompt_inputs(results, query_en)` | **A**ugmentation |
  | ④ 답변 생성 | `vision_chain.invoke(prompt_input)` | **G**eneration |
  | ⑤ 답변 번역 | `translate(response_en, "Korean")` | 후처리 |

- 데이터는 Fashionpedia (`detection-datasets/fashionpedia`, train 45,623장)
  - 원래 객체 탐지용인데 사진만 꺼내서 검색 대상으로 씀
  - `load_dataset(..., streaming=True)`로 필요한 만큼만 받음. 그냥 로드하면 약 3.5GB를 전부 받아야 함
  - 스트리밍 결과는 `IterableDataset`이라 `ds[0]` 대신 `for`나 `.take(n)`으로 씀. 앞 500장을 `image_0001.jpg`처럼 0을 채운 이름의 JPEG로 저장
- CLIP은 이미지 인코더와 텍스트 인코더가 둘 다 512차원 벡터를 내고, "사진과 설명" 짝은 가깝게, 짝이 아닌 건 멀게 학습함(대조 학습)
  - 그래서 텍스트와 이미지가 **같은 공간**에 놓이고, `"a red dress"` 텍스트로 빨간 드레스 사진을 찾을 수 있음
  - 오늘 쓴 건 LAION 공개 데이터로 학습한 OpenCLIP ViT-B-32 (첫 실행 때 가중치 약 600MB 다운로드)
- Chroma에 이미지 저장·검색
  - `chromadb.PersistentClient(path=...)`는 디스크에 저장함. `chromadb.Client()`는 메모리 전용이라 끝나면 사라짐
  - `OpenCLIPEmbeddingFunction()`이 텍스트·이미지를 CLIP 벡터로 알아서 바꿔 줌
  - `ImageLoader()`는 저장된 경로(URI)를 실제 이미지 배열로 읽어 줌
  - 그래서 `add(ids, uris)`에 경로만 넣으면 읽기, 임베딩, 저장이 자동으로 되고, 검색은 `query(query_texts, n_results)`
- 거리(distance) 읽는 법: Chroma 기본 거리는 제곱 유클리드 거리(L2²)라 작을수록 비슷함. CLIP 벡터는 길이 1로 정규화돼 있어서 `L2² = 2 − 2 × 코사인유사도`이고, 순위는 코사인 유사도와 같음
- 비전 모델에 이미지를 보낼 때는 user 메시지에 콘텐츠 블록 리스트를 넣음 (`{"type": "text", ...}`, `{"type": "image_url", "image_url": {"url": ...}}`)
  - 이미지 파일은 바이너리라 JSON 텍스트에 바로 못 넣어서 base64(64개 문자로 표현, 용량 약 1.33배)로 바꿈
  - data URL은 `data:<MIME 타입>;base64,<문자열>` 형태. MIME 타입은 실제 파일 형식과 맞춰야 함 (`.jpg`는 `image/jpeg`, `.png`는 `image/png`)
- 번역 체인은 호출할 때마다 새로 만들지 않고 목표 언어 `{target_lang}`을 프롬프트 변수로 받아서, 한 번 만든 체인을 계속 씀. 번역처럼 정답에 가까운 출력이 필요하면 `temperature=0.0`
- CLIP은 이미지·텍스트가 같은 공간이라 `query_uris=[경로]`로 사진을 검색어로 넣어 이미지로 이미지를 검색할 수도 있음
- 너무 동떨어진 사진은 LLM에 안 보내려고 `distance <= max_distance`인 결과만 남기는 거리 임계값 필터도 넣음

## 예제 코드

CLIP을 연결한 Chroma 컬렉션과, 이미 등록된 것은 건너뛰는 이미지 등록

```python
def setup_chroma_db(vdb_path=VDB_PATH, collection_name="fashion_images"):
    chroma_client = chromadb.PersistentClient(path=vdb_path)
    return chroma_client.get_or_create_collection(
        name=collection_name,
        embedding_function=OpenCLIPEmbeddingFunction(),  # 텍스트·이미지를 같은 512차원 공간으로
        data_loader=ImageLoader(),                       # uris로 이미지 로딩
    )

def add_images_to_db(image_vdb, dataset_folder=DATASET_FOLDER, batch_size=50):
    files = list_image_files(dataset_folder)
    ids  = [os.path.splitext(f)[0] for f in files]           # 'image_0001.jpg' -> 'image_0001'
    uris = [os.path.join(dataset_folder, f) for f in files]

    existing_ids = set(image_vdb.get(include=[])["ids"])      # id만 가볍게 조회
    new_items = [(i, u) for i, u in zip(ids, uris) if i not in existing_ids]

    for start in range(0, len(new_items), batch_size):
        batch = new_items[start:start + batch_size]
        image_vdb.add(ids=[i for i, _ in batch], uris=[u for _, u in batch])
```

텍스트로 이미지 검색

```python
def query_db(image_vdb, query, results=2):
    return image_vdb.query(
        query_texts=[query],
        n_results=results,
        include=["uris", "distances"],   # 결과는 [[...]] 2차원 (검색어 순서 × 순위)
    )
```

이미지 2장을 넣는 비전 체인 (프롬프트 | 모델 | 파서)

```python
image_prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful fashion and styling assistant. ..."),
    ("user", [
        {"type": "text", "text": "What are some ideas for styling {user_query}"},
        {"type": "image_url", "image_url": {"url": "data:{image_mime_1};base64,{image_data_1}"}},
        {"type": "image_url", "image_url": {"url": "data:{image_mime_2};base64,{image_data_2}"}},
    ]),
])
vision_chain = image_prompt | ChatOpenAI(model="gpt-4o-mini", temperature=0.0) | StrOutputParser()

def encode_image(path):
    with open(path, "rb") as f:
        return base64.b64encode(f.read()).decode("utf-8")
```

## 실행 결과

- 500장 임베딩 후 `"a red dress"` 검색: 1위 `image_0224`(distance 0.693), 2위 `image_0107`(0.701), 3위 `image_0192`(0.711)
- `"가을에 입기 좋은 트렌치코트 스타일링 알려줘"`는 `Let me know how to style a trench coat that's great for autumn.`으로 번역됐고, `image_0264`(0.714), `image_0019`(0.723)을 찾아서 조언 생성
- 이미지로 이미지 검색: DB 첫 이미지(`image_0001`)를 검색어로 넣으니 1위가 자기 자신이고 distance는 `-2.38e-07`(사실상 0). 같은 사진이니 벡터도 같음
- 거리 필터: `"a person wearing sunglasses"` 상위 5개 거리가 0.729~0.747이라 `max_distance=1.5`로는 하나도 안 걸러짐

## 헷갈리기 쉬운 점

- 한국어로 바로 검색하면 엉뚱한 사진이 나옴. `"빨간 드레스"`로 검색하면 관계없는 사진이 뜸. CLIP이 주로 영어 데이터로 학습돼서 그런 거라 ① 질문 번역 단계가 필요하고, 답도 영어로 나와서 ⑤에서 다시 한국어로 번역함 (다국어 CLIP을 쓰면 번역 없이 검색 가능)
- 번역하면 검색어가 길어짐. "트렌치코트 스타일링 알려줘"가 `Let me know how to style ...`처럼 문장 통째로 번역돼서 검색어에 들어감. 대화형 모드 기록에는 번역된 검색어가 `Hello`인 실행도 있는데, 인사말에도 사진 2장(`image_0365` 0.766, `image_0435` 0.767)을 그대로 찾아 옴
- 원본 코드에서 고친 부분 (노트북 주석에 적어 둔 것)
  - id를 `enumerate` 번호로 주면 사전식 정렬(`image_1, image_10, image_100 ...`) 때문에 id와 파일이 어긋남. 그래서 id는 파일명으로, 파일명은 0을 채운 4자리로 바꿈
  - DB 폴더가 있는지로만 판단하면 등록 도중 실패했을 때 빈 DB를 계속 재사용함. DB에 있는 id를 조회해서 없는 것만 추가하게 바꿔서 여러 번 실행해도 안전함
  - PNG 파일인데 MIME이 `image/jpeg`로 고정돼 있었음. 확장자로 MIME을 골라 변수로 넘기게 고침
  - 검색 결과가 2장보다 적으면 `IndexError`가 나서, 알아보기 쉬운 `ValueError` 메시지로 안내하게 함
  - 번역 모델을 `gpt-3.5-turbo`(레거시)에서 `gpt-4o-mini`로 바꿈
- distance가 작다고 꼭 맞는 사진은 아님. 의미 없는 질문에도 가장 가까운 사진은 항상 나옴. 거리 필터 기준값은 실제 거리 분포를 보고 정해야 함 (이번 데이터는 0.7대가 흔했음)

## 참고 자료

- 수업 노트북 `FashionRAG_멀티모달RAG_수업.ipynb` (Part 0~6, 실습 1~4, 확인 퀴즈)
- Fashionpedia 데이터셋 (CC BY 4.0), OpenCLIP ViT-B-32 (`laion2b_s34b_b79k`)
