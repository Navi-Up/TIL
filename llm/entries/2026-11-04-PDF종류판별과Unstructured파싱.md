# 2026-11-04 PDF 종류 판별과 Unstructured 파싱

## 오늘 배운 것

- PDF는 두 종류가 있음. 글자 정보(텍스트 레이어)가 들어 있는 텍스트 PDF와, 페이지가 그림으로만 들어 있는 스캔본
  - 텍스트 PDF는 글자를 바로 꺼낼 수 있는데 스캔본은 OCR(그림에서 글자 읽기)을 거쳐야 함
  - 그래서 RAG에 문서를 넣기 전에 어떤 종류인지 먼저 판별해야 파싱 방법을 고를 수 있음
- 판별은 PyMuPDF(`import fitz`)로 함. 첫 3페이지에서 `get_text()`로 꺼낸 글자 수를 세서 50자 미만이면 스캔본(OCR 필요), 아니면 텍스트 PDF
  - 3페이지보다 짧은 문서도 있어서 `range(min(3, len(doc)))`로 범위를 잡음
- 스캔본도 직접 만들어 봄. 텍스트 PDF의 각 페이지를 `get_pixmap(dpi=150)`으로 이미지로 렌더링하고 새 PDF 페이지에 이미지로만 붙이면 텍스트 레이어가 없는 스캔본이 됨
  - DPI를 낮출수록 글자가 흐려져서 OCR이 어려워짐
  - PyMuPDF는 Poppler 없이 돌아가서 따로 설치할 게 없음
- `UnstructuredLoader`로 파싱하면 내 컴퓨터가 아니라 Unstructured 서버에서 PDF를 처리하고 결과를 LangChain `Document`로 돌려받음. 옵션은 이렇게 씀
  - `partition_via_api=True`: 서버에서 처리하게 하는 옵션
  - `api_key`, `url`: 서버 인증 키와 주소. `.env`에서 `os.getenv`로 읽음
  - `strategy`: `fast`(빠르고 저렴) 아니면 `hi_res`(정확하지만 느림)
  - `chunking_strategy="by_title"`: 제목 단위로 잘라 줌. 주제 경계가 유지돼서 RAG에 유리
  - `max_characters=1000`: 조각 하나의 최대 글자 수
  - 결과 `Document`의 `metadata`에 `page_number`가 있어서 조각이 몇 페이지에서 왔는지 출처로 쓸 수 있음
- API 키는 코드에 적지 않고 `load_dotenv()` 후 `os.getenv("...")`로 `.env`에서 읽음. 키가 잘 읽혔는지 확인할 때도 전체를 찍지 않고 앞 4자리만 출력
  - 못 읽으면 `.env`가 실행하는 `.py`와 같은 폴더에 있는지, 파일명이 `env.txt`가 아니라 정확히 `.env`인지, 변수명 철자가 맞는지 확인

## 예제 코드

PDF 종류 판별 (`check_pdf_type.py`)

```python
import fitz  # PyMuPDF

for path in ["./data/layout-parser-paper.pdf",
             "./data/layout-parser_scan.pdf"]:
    doc = fitz.open(path)
    # 첫 3페이지에서 추출되는 글자 수를 셈
    chars = sum(len(doc[i].get_text()) for i in range(min(3, len(doc))))

    verdict = "스캔본 (OCR 필요)" if chars < 50 else "텍스트 PDF"
    print(f"{path}\n  추출 글자 수: {chars} → {verdict}\n")
```

텍스트 PDF를 스캔본처럼 바꾸기 (`make_scan.py`)

```python
src_doc = fitz.open("./data/layout-parser-paper.pdf")
dst_doc = fitz.open()

for page in src_doc:
    pix = page.get_pixmap(dpi=150)              # 페이지를 이미지로 바꾸면 텍스트 레이어가 사라짐
    new_page = dst_doc.new_page(width=pix.width, height=pix.height)
    new_page.insert_image(new_page.rect, pixmap=pix)

dst_doc.save("./data/layout-parser_scan.pdf")
```

Unstructured 서버로 파싱 (`main.py`)

```python
from dotenv import load_dotenv
from langchain_unstructured import UnstructuredLoader

load_dotenv()

loader = UnstructuredLoader(
    file_path="./data/layout-parser-paper.pdf",
    api_key=os.getenv("UNSTRUCTURED_API_KEY"),
    url=os.getenv("UNSTRUCTURED_API_URL"),
    partition_via_api=True,         # 서버에서 처리
    strategy="fast",                # fast vs hi_res
    chunking_strategy="by_title",   # 제목 단위로 자르기
    max_characters=1000,
)
docs = loader.load()

for i, doc in enumerate(docs[:3]):
    print(doc.page_content[:200])
    print(f"메타데이터: {doc.metadata.get('page_number')}페이지")
```

## 헷갈리기 쉬운 점

- 스캔본이 원본보다 훨씬 큼. 원본 텍스트 PDF(`layout-parser-paper.pdf`)는 약 4.7MB인데 150DPI로 만든 스캔본은 약 101MB였음. 글자 대신 페이지 전체를 그림으로 저장해서 그럼
- 글자 수가 적으면 스캔본이라는 건 어림 기준일 뿐. 표지나 그림 위주 페이지로 시작하는 텍스트 PDF도 첫 3페이지 글자 수가 적게 나올 수 있음. 50자 기준은 실습용이라 실제 문서는 결과를 눈으로 한 번 확인하는 게 안전함
- `strategy`와 `chunking_strategy`는 다른 옵션. `strategy`는 PDF를 얼마나 정밀하게 읽을지(fast/hi_res), `chunking_strategy`는 읽은 걸 **어떻게 자를지**(by_title)

## 참고 자료

- 실습 폴더 `rag-parser`: `check_pdf_type.py`, `make_scan.py`, `main.py`, `test_key.py`
- 실습 데이터: LayoutParser 논문 PDF(`layout-parser-paper.pdf`)와 직접 만든 스캔본
