# 2026-11-02 팀 프로젝트(spaceH) ERD 설계

## 오늘 배운 것

- 팀 프로젝트(다중 기업 문서 검색 RAG)의 MySQL 스키마를 ERD로 정리함. 원본은 저장소의 `db/schema.sql`이고, ERD용 DDL에서는 CHECK 제약과 `dart_sync_jobs`(DART 수집 작업) 테이블을 빼고 7개 테이블만 그림
- 벡터 DB(Chroma)와 관계형 DB(MySQL)는 맡는 일이 다름
  - Chroma에는 청크 본문, 임베딩, 그리고 권한 필터에 쓰는 메타데이터(`company_id`, `access_level`, `is_group_shared` 등)
  - MySQL에는 사용자, 문서 등록 정보, 열람 요청과 승인, 보고서, 감사 로그
  - 두 저장소가 같은 이름(`company_id`, `doc_id`, `access_level`)을 쓰게 맞춰서 서로 이어지게 함
- PK 정하는 방식이 테이블마다 다름
  - `companies.company_id`는 회사 코드 문자열(`HRI`·`MVX`·`ELV`) 자체가 PK. 사원번호 앞부분(`MVX-0001`)과도 같은 값
  - `documents.doc_id`는 앱이 `uuid4().hex`로 만든 문자열. DB 행을 먼저 만들고 그 ID로 청크 ID(`{doc_id}#0001`)를 만듦
  - 나머지는 `INT AUTO_INCREMENT`이고 행이 많이 쌓이는 `audit_logs`만 `BIGINT`
- UNIQUE KEY로 중복을 DB 단에서 막음: `users.employee_no`(로그인 ID), `companies.name`, `companies.dart_code`, `documents.doc_no`(DART 접수번호). 내부 문서는 `doc_no`가 NULL이라서 UNIQUE여도 여러 행이 들어갈 수 있음
- FK의 `ON DELETE` 옵션은 관계 성격 보고 골랐음
  - `CASCADE`: 요청·승인의 `user_id`·`doc_id`, `reports.user_id`. 사용자나 문서가 지워지면 딸린 요청·권한도 의미가 없어서
  - `SET NULL`: `uploaded_by`, `shared_by`, `reviewer_id`, `granted_by`, `request_id`, `audit_logs.user_id`. 처리한 사람이 지워져도 문서나 기록은 남아야 해서
- 감사 로그에는 **행동 당시 값**을 복사해서 넣음. `audit_logs`에 `employee_no`·`role`·`company_code`를 그대로 남기는데, 나중에 역할이나 소속이 바뀌어도 기록은 그대로여야 하기 때문. 그래서 여기는 일부러 정규화 안 함
  - 내 사용 히스토리도 따로 테이블 없이 `audit_logs`에서 본인 행을 읽어 옴
- 리스트나 구조가 있는 값(검색 필터, 근거 문서 ID 목록, 보고서 섹션·각주)은 `JSON` 컬럼에 저장. 조회 조건으로 쓸 일이 별로 없고 통째로 다시 읽는 값들이라
- 인덱스는 조회 패턴에 맞춤. 감사 로그는 회사별·사용자별 최신순으로 보니까 `(company_code, created_at)`, `(user_id, created_at)` 복합 인덱스. 열람 요청은 "우리 회사 대기 중인 요청"을 보니까 `(owner_company_code, status)`

## 예제 쿼리

문서 테이블 (권한·기간 필터에 쓰는 컬럼과 중복 검사용 해시)

```sql
CREATE TABLE documents (
  doc_id           VARCHAR(100) NOT NULL COMMENT '앱이 uuid4().hex로 생성. 청크 ID = {doc_id}#0001',
  company_id       VARCHAR(20)  NOT NULL COMMENT '문서 소유 회사',
  doc_type         VARCHAR(20)  NOT NULL COMMENT 'report / disclosure / manual / spec / intro / memo',
  published_date   DATE         NOT NULL COMMENT '작성·공시일 (기간 필터). 파일에서 못 읽으면 업로드일',
  access_level     VARCHAR(20)  NOT NULL DEFAULT 'internal' COMMENT 'public / internal / confidential',
  is_group_shared  TINYINT(1)   NOT NULL DEFAULT 0 COMMENT '그룹사 공유, internal만 켤 수 있음',
  content_hash     CHAR(64)     NOT NULL COMMENT '원본 SHA-256 (중복 검사)',
  index_status     VARCHAR(20)  NOT NULL DEFAULT 'pending' COMMENT 'pending / indexing / done / failed',
  uploaded_by      INT          NULL,
  -- (일부 컬럼 생략)
  PRIMARY KEY (doc_id),
  KEY idx_documents_company (company_id),
  KEY idx_documents_hash (content_hash),
  CONSTRAINT fk_documents_company FOREIGN KEY (company_id) REFERENCES companies (company_id),
  CONSTRAINT fk_documents_uploaded_by FOREIGN KEY (uploaded_by) REFERENCES users (id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='문서';
```

열람 요청의 승인 결과 테이블 (요청 1건이 승인되면 권한 행이 생김)

```sql
CREATE TABLE access_grants (
  id          INT          NOT NULL AUTO_INCREMENT,
  user_id     INT          NOT NULL COMMENT '열람 권한을 받은 사용자',
  doc_id      VARCHAR(100) NOT NULL COMMENT '열람 허용 문서',
  request_id  INT          NULL     COMMENT '근거 요청',
  granted_by  INT          NULL     COMMENT '승인한 관리자',
  created_at  DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_access_grants_user (user_id),
  CONSTRAINT fk_access_grants_user FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE,
  CONSTRAINT fk_access_grants_doc FOREIGN KEY (doc_id) REFERENCES documents (doc_id) ON DELETE CASCADE,
  CONSTRAINT fk_access_grants_request FOREIGN KEY (request_id) REFERENCES access_requests (id) ON DELETE SET NULL,
  CONSTRAINT fk_access_grants_granted_by FOREIGN KEY (granted_by) REFERENCES users (id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='열람 권한 부여';
```

## ERD 정리

![spaceH ERD](./images/2026-11-02-spaceH-ERD.png)

- companies (PK: company_id): 회사명, DART 고유번호, 새 문서의 기본 공유값(`default_share_enabled`)
- users (PK: id, UK: employee_no, FK: company_id): 비밀번호 해시, 역할(`employee`/`company_admin`/`super_admin`). 최종 어드민만 소속이 NULL
- documents (PK: doc_id, FK: company_id는 companies, uploaded_by·shared_by는 users 참조): 문서 유형, 보안 등급, 공유 여부, 기간, 색인 상태, 원본 해시
- access_requests (PK: id, FK: user_id·reviewer_id는 users, doc_id는 documents): 요청 사유, 상태(pending/approved/rejected), 반려 사유
- access_grants (PK: id, FK: user_id·granted_by는 users, doc_id는 documents, request_id는 access_requests): 승인된 문서 단위 열람 권한. 기간 없음
- reports (PK: id, FK: user_id): 보고서 본문(Markdown), 섹션·각주·1페이지 요약(JSON), 근거 문서 중 가장 높은 보안 등급(`max_access_level`)
- audit_logs (PK: id, FK: user_id): 행동 종류, 검색어, 필터, 결과 문서, 차단 여부와 이유

관계:
- companies 1 : N users, companies 1 : N documents
- users 1 : N access_requests (요청), 0..1 : N (처리한 관리자)
- documents 1 : N access_requests, documents 1 : N access_grants
- access_requests 0..1 : N access_grants (승인 결과)
- users 1 : N reports, users 0..1 : N audit_logs

## 막혔던 점 & 해결

10/26 초안 ERD에서 11/02 ERD까지 바뀐 것들. 왜 바꿨는지는 팀 결정 기록(`decisions.md`)에 있음

- 문제: 회사를 가리키는 컬럼 이름이 섞여 있었음
  - 해결(10/27): `companies`·`users`·`documents`는 `company_id`(FK)로 통일. `audit_logs.company_code`와 `access_requests.owner_company_code` 두 컬럼만 `*_code` 이름을 유지함. 값은 똑같이 `companies.company_id`(HRI 등)를 넣지만 **FK는 안 걸음**. 초안에서 FK였던 `owner_company_code`도 FK를 뺌
- 문제: 초안의 `access_grants`에 `UK(user_id, doc_id)`가 있었음
  - 해결(10/27): 일정 때문에 단순하게 가기로 해서, 열람 승인은 기간·중복 제약 없이 쌓음. 같은 사용자·문서 행이 여러 개여도 됨
- 문제: 처음엔 `companies.default_share_enabled`를 안 두기로 했는데, 계열사 화면 시안에 "기본 그룹사 공유" 설정이 있었음
  - 해결(10/28): 기본값 0으로 컬럼 추가. 새 사내 문서를 올릴 때 공유 초기값으로 씀
- 문제: 보고서를 Markdown(`content_md`)으로만 저장하니 다시 열 때 섹션 구분, 근거 없음 표시, 요약 항목을 되살릴 수가 없었음
  - 해결(10/29): `sections`(JSON)를 추가하고 `exec_summary_md`(TEXT)를 `exec_summary`(JSON)로 바꿈. `content_md`는 사람이 읽는 본문이라 그대로 둠. 각주(`footnotes`) JSON이랑 같은 방식
- 헷갈렸던 것: 초안에선 `audit_logs.user_id`가 "FK 없음"이었는데 11/02 DDL에는 `ON DELETE SET NULL` FK가 걸려 있음. 그리고 `blocked`는 `is_blocked`로, `detail`은 `context_detail`로 이름이 바뀌었고 `ip_address`는 빠짐
- 헷갈렸던 것 2: 명세서에는 비밀번호 해시가 bcrypt로 적혀 있는데, 10/26 수업에서 배운 `hashlib.pbkdf2_hmac`으로 바꿔서 DDL COMMENT도 "PBKDF2 해시"로 되어 있음. 평문 저장은 금지

## 참고 자료

- `spaceH_ERD/spaceh_erd.sql`, `spaceh_erd.mmd`(Mermaid), `spaceh_erdcloud.sql`(ERDCloud용)
- 10/26 초안: `1차프로젝트문서정리/spaceH_ERD.mmd`
- 저장소 `spaceh/docs/architecture/data-model.md` 5장, `spaceh/docs/decisions.md`
