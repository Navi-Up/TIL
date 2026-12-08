<div align="center">

# 📚 TIL · Today I Learned

공부하면서 배운 것을 **주제별 폴더**로 나눠 **날짜별로** 기록합니다.<br/>
실습하다 막힌 곳과 그 원인, 어떻게 풀었는지까지 남기는 게 원칙입니다.

![posts](https://img.shields.io/badge/posts-54-2ea44f?style=flat-square)
![topics](https://img.shields.io/badge/topics-5-blue?style=flat-square)
![since](https://img.shields.io/badge/since-2026.09-lightgrey?style=flat-square)
![last update](https://img.shields.io/badge/last%20update-2026.12.08-orange?style=flat-square)

</div>

---

## 🆕 최근 글

| 날짜 | 주제 | 글 |
|:---:|:---:|---|
| 12.08 | Backend | [메모 앱 완성: 세션 로그인, 내 메모, 예외 처리](./backend/entries/2026-12-08-메모앱완성-세션로그인과예외처리.md) |
| 12.08 | Python | [쓰레드와 동시성: Lock·GIL·Queue·ThreadPoolExecutor](./python/entries/2026-12-08-쓰레드와동시성.md) |
| 12.04 | Backend | [인증: Refresh Token 회전과 재사용 감지](./backend/entries/2026-12-04-인증-RefreshToken회전과재사용감지.md) |
| 12.03 | Backend | [인증: HTTP Basic과 JWT](./backend/entries/2026-12-03-인증-Basic과JWT.md) |
| 12.02 | Backend | [재고 관리 v1: 원자적 재고 처리](./backend/entries/2026-12-02-재고관리v1-원자적재고처리.md) |

## 🗂️ 주제

| | 주제 | 다룬 것 | 글 | 최근 |
|:---:|---|---|:---:|:---:|
| ⚙️ | **[Backend](./backend/)** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) | 10 | 12.08 |
| 🐍 | **[Python](./python/)** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) OOP · 동시성 | 13 | 12.08 |
| 🌐 | **[Network](./network/)** | ![Socket](https://img.shields.io/badge/TCP_Socket-555555?style=flat-square) 멀티 클라이언트 서버 | 4 | 11.24 |
| 🤖 | **[LLM](./llm/)** | ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white) ![Chroma](https://img.shields.io/badge/Chroma-FF6446?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) | 20 | 11.12 |
| 🗄️ | **[SQL](./sql/)** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) JOIN · 서브쿼리 · ERD | 7 | 11.02 |

```mermaid
pie showData title 주제별 글 수
    "LLM" : 20
    "Python" : 13
    "Backend" : 10
    "SQL" : 7
    "Network" : 4
```

## ✍️ 기록 방식

모든 글은 같은 틀을 따릅니다.

> **오늘 배운 것** → **예제 코드** (직접 작성·실행한 코드) → **막혔던 점 & 해결** (문제 · 원인 · 해결) → **참고 자료**

<details>
<summary><b>폴더 구조</b></summary>

```
TIL/
├─ backend/          # 웹 백엔드 (FastAPI, ORM, 인증)
│  ├─ README.md      # 기록 규칙 & 글 목록
│  ├─ TEMPLATE.md    # 새 글 템플릿
│  └─ entries/       # YYYY-MM-DD-주제.md
├─ python/           # 같은 구성
├─ network/          # 같은 구성
├─ llm/              # 같은 구성
└─ sql/              # 같은 구성
```

폴더는 수업 과목이나 라이브러리가 아니라 **기술 분야** 단위로 나눕니다. (예: LangChain·메모리·OutputParser·RAG는 모두 `llm/`) 한 분야의 글이 많아져 따로 볼 필요가 생기면 그때 폴더를 나눕니다. 새 주제는 루트에 폴더를 만들고 같은 구성(README.md, TEMPLATE.md, entries/)을 따릅니다.

</details>

<details>
<summary><b>기록 규칙</b></summary>

- 공부한 날마다 해당 주제의 `entries/`에 `YYYY-MM-DD-주제.md`(주제는 한글) 파일을 추가합니다.
- 새 글은 그 주제 폴더의 `TEMPLATE.md` 형식을 따릅니다.
- 실습 코드 파일은 올리지 않고, 핵심 코드만 글 안에 옮겨 적습니다.
- 커밋 메시지에 그날 배운 내용을 남깁니다. (예: `docs: JOIN 종류 정리`)
- 글을 추가하면 주제 폴더 README 목록과, 이 파일의 **최근 글 · 주제 표 · 배지 · 그래프** 숫자를 함께 갱신합니다.

</details>
