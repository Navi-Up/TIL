# TIL

> Today I Learned — 공부하면서 배운 내용을 주제별 폴더로 나눠 날짜별로 기록하는 저장소입니다.

## 폴더 구조

```
TIL/
├─ sql/
│  ├─ README.md      # SQL 기록 규칙 & 글 목록
│  ├─ TEMPLATE.md    # 새 글 작성 템플릿
│  └─ entries/       # 날짜별 기록 (YYYY-MM-DD-주제.md)
├─ llm/              # sql/과 같은 구성
├─ python/           # sql/과 같은 구성
├─ network/          # sql/과 같은 구성
└─ backend/          # sql/과 같은 구성
```

새 주제가 생기면 루트에 `주제명/` 폴더를 하나 추가하고, 위와 같은 구성(README.md, TEMPLATE.md, entries/)을 그대로 따릅니다.

폴더는 수업 과목이나 라이브러리 단위가 아니라 **기술 분야** 단위로 나눕니다. (예: LangChain·메모리·OutputParser·RAG는 모두 `llm/`) 한 분야 안에서 글이 많아져 따로 볼 필요가 생기면 그때 폴더를 분리합니다.

## 주제 목록

| 주제 | 폴더 | 글 개수 | 최근 업데이트 |
|------|------|:---:|:---:|
| SQL | [sql/](./sql/) | 7 | 2026-11-02 |
| LLM | [llm/](./llm/) | 20 | 2026-11-12 |
| Python | [python/](./python/) | 13 | 2026-12-08 |
| Network | [network/](./network/) | 4 | 2026-11-24 |
| Backend | [backend/](./backend/) | 10 | 2026-12-08 |

각 주제 폴더의 README에 그 주제만의 기록 규칙과 전체 글 목록이 있습니다.

## 기록 규칙

- 공부한 날마다 해당 주제 폴더의 `entries/`에 `YYYY-MM-DD-주제.md` 형식(주제는 한글)으로 새 파일을 추가합니다.
- 새 파일은 그 주제 폴더의 `TEMPLATE.md` 형식을 따릅니다.
- 파일을 추가/수정한 뒤 그날 배운 내용을 커밋 메시지로 남기고 커밋합니다. (예: `docs: JOIN 종류 정리`)
- 주제 폴더의 README와, 새 주제라면 이 파일의 목록에도 링크를 추가합니다.
