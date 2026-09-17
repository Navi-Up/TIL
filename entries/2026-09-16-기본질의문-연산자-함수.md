# 2026-09-16 SQL 기본 질의문, 연산자, 함수(단일행/집계)

## 오늘 배운 것

- **기본 질의문**: SELECT, FROM, WHERE, ORDER BY 등 조회 쿼리의 기본 구조
- **연산자**: 비교 연산자, 논리 연산자(AND/OR/NOT), BETWEEN, IN, LIKE, IS NULL, DISTINCT
- **단일행 함수**: 문자 함수(CONCAT/LEFT/RIGHT/REPEAT/CHAR_LENGTH 등), 숫자 함수(TRUNCATE 등), 날짜 함수(QUARTER/MONTHNAME/WEEKDAY/DATEDIFF/ADDDATE 등), CASE/IF를 이용한 조건 분기
- **집계 함수 / GROUP BY / ROLLUP**: COUNT, SUM, AVG + GROUP BY, `WITH ROLLUP`으로 소계·전체합계를 한 번에 조회하는 방법

## 실습 — "온라인서점" PBL 워크북

### Day1. 기본 질의문 / 연산자 (SQL_PBL_온라인서점_실습워크북)

0. 사용자 계정 생성 및 권한 부여

```sql
CREATE USER 'bookuser'@'localhost' IDENTIFIED BY '1234';
GRANT ALL PRIVILEGES ON bookstore.* TO 'bookuser'@'localhost';
FLUSH PRIVILEGES;
```

| 문제 | 제목 | 핵심 요구사항 |
|------|------|------|
| 1 | 전체 조회 | 모든 컬럼과 행 조회 |
| 2 | 별명(Alias) | 도서명/저자/정가를 한글 별명으로 |
| 3 | 산술 연산 | 할인가 계산하여 조회 |
| 4 | WHERE 비교 | 정가 20,000원 이상 도서 |
| 5 | WHERE 필터 | 'IT' 분야 도서만 |
| 6 | WHERE 부정 | '비즈니스북스' 제외 |
| 7 | ORDER BY | 재고 10권 미만, 오름차순 정렬 |
| 8 | ORDER BY 컬럼번호 | 에세이, 내림차순 |
| 9 | DISTINCT | 분야 중복 제거, 가나다순 |
| 10 | 종합 | 재고≥5 AND 할인가≤15,000 |

> 1~10번은 워크북에 문제/힌트만 있고 실제로 작성한 답 쿼리는 문서에 남아있지 않음. 실제 답 쿼리가 있으면 추가할 것.

### Day2. 함수 — 단일행 함수 (SQL_함수_PBL_온라인서점_실습워크북_Day2)

1. 도서명 미리보기(Preview) 만들기 — 도서명 앞 6글자 + "..."

```sql
SELECT CONCAT(LEFT(title, 6), '...') as 미리보기 FROM book;
```

2. 도서코드 표기 형식 바꾸기 — 'BK001' → 'BK-001'

```sql
SELECT CONCAT(LEFT(book_id, 2), '-', RIGHT(book_id, 3)) as 도서코드_신규 FROM book;
```

3. 저자명 마스킹(개인정보 보호) — 앞 1글자만 노출, 나머지 '*'

```sql
SELECT CONCAT(LEFT(author, 1), REPEAT('*', CHAR_LENGTH(author) - 1)) as 저자_마스킹 FROM book;
```

4. 실판매가 100원 단위로 절사

```sql
SELECT title as 도서명, price as 정가, (price * (1 - discount_rate / 100)) as 할인가,
       TRUNCATE((price * (1 - discount_rate / 100)), -2) as 실판매가
FROM book;
```

5. CASE문으로 재고 등급 분류 — 5 미만 '품절임박', 30 이상 '충분', 그 외 '보통'

```sql
SELECT title as 도서명, stock as 재고수량,
       CASE WHEN stock < 5 THEN '품절임박'
            WHEN stock >= 30 THEN '충분'
            ELSE '보통' END as 재고등급
FROM book ORDER BY stock;
```

6. CASE문으로 가격대 등급 나누기 — 15,000 미만 '저가', 25,000 이하 '중가', 그 외 '고가'

```sql
SELECT category as 분야, title as 도서명, price as 정가,
       CASE WHEN price < 15000 THEN '저가'
            WHEN price <= 25000 THEN '중가'
            ELSE '고가' END as 가격대
FROM book ORDER BY category ASC, price DESC;
```

7. 출간일로 분기·요일 정보 뽑아내기

```sql
SELECT title as 도서명, pub_date as 출간일,
       QUARTER(pub_date) as '출간 분기',
       MONTHNAME(pub_date) as 출간월,
       CASE WHEN WEEKDAY(pub_date) = 0 THEN '월요일'
            WHEN WEEKDAY(pub_date) = 1 THEN '화요일'
            WHEN WEEKDAY(pub_date) = 2 THEN '수요일'
            WHEN WEEKDAY(pub_date) = 3 THEN '목요일'
            WHEN WEEKDAY(pub_date) = 4 THEN '금요일'
            WHEN WEEKDAY(pub_date) = 5 THEN '토요일'
            ELSE '일요일' END as 출간요일
FROM book;
```

8. 출간 후 경과일수로 장기 재고 찾기 — 경과일수 1000일 이상

```sql
SELECT title as 도서명, pub_date as 출간일, DATEDIFF(NOW(), pub_date) as 경과일수
FROM book
WHERE DATEDIFF(NOW(), pub_date) >= 1000
ORDER BY 경과일수 DESC;
```

9. 출간 1000일 기념일 계산하기

```sql
SELECT title as 도서명, pub_date as 출간일, ADDDATE(pub_date, 1000) as 출간1000일_기념일
FROM book ORDER BY pub_date;
```

10. [종합] 배송 지연 주문 찾아내기 — 지연일수 3일 이상이면 '지연' 표시

```sql
SELECT order_id as 주문번호, book_id as 도서코드, customer_name as 고객명,
       request_date as 요청일, ship_date as 발송일,
       DATEDIFF(ship_date, request_date) as 지연일수,
       IF(DATEDIFF(ship_date, request_date) >= 3, '지연', '정상') as 배송상태
FROM book_order
WHERE DATEDIFF(ship_date, request_date) >= 3
ORDER BY 지연일수 DESC;
```

### Day3. GROUP BY / ROLLUP / 집계함수 (주문·제품·고객 테이블)

**주문 테이블 스키마**: 주문번호 char(5) PK, 고객번호 char(5), 사원번호 char(3), 주문일 date, 요청일 date, 발송일 date

1. 고객 테이블 전체 건수와 도시(중복제거) 종류 수

```sql
SELECT COUNT(*), COUNT(DISTINCT 도시) FROM 고객;
```

2. 주문 테이블에서 주문년도별 주문건수

```sql
SELECT YEAR(주문일) AS 주문년도, COUNT(*) AS 주문건수
FROM 주문
GROUP BY 주문년도;
```

3. [종합] (주문년도, 분기)별 주문건수 + 주문년도별 소계 + 전체합계를 한번에 조회

```sql
SELECT YEAR(주문일) AS 주문년도, QUARTER(주문일) AS 분기, COUNT(*) AS 주문건수
FROM 주문
GROUP BY 주문년도, 분기 WITH ROLLUP;
```

> `WITH ROLLUP`을 붙이면 그룹핑 레벨마다(연+분기 → 연도별 소계 → 전체합계) NULL로 표시된 요약 행이 자동으로 추가됨.

4. 요청일보다 발송이 늦어진 주문내역을 월별로 집계, 주문월 순 정렬

```sql
SELECT MONTH(주문일) AS 주문월, COUNT(*) AS 주문건수
FROM 주문
WHERE 발송일 > 요청일
GROUP BY 주문월
ORDER BY 주문월;
```

5. '아이스크림' 제품들의 제품명별 재고합

```sql
SELECT 제품명, SUM(재고) AS 재고합
FROM 제품
WHERE 제품명 LIKE '%아이스크림'
GROUP BY 제품명;
```

6. 마일리지 50,000 이상은 'VIP고객', 나머지는 '일반고객'으로 구분해 고객구분별 고객수·평균마일리지 *(마일리지 컬럼명은 추정)*

```sql
SELECT CASE WHEN 마일리지 >= 50000 THEN 'VIP고객' ELSE '일반고객' END AS 고객구분,
       COUNT(*) AS 고객수,
       AVG(마일리지) AS 평균마일리지
FROM 고객
GROUP BY 고객구분;
```

## 막혔던 점 & 해결

- **Day3 문제2**: `SELECT YEAR(주문일) AS 주문년도, COUNT(주문년도) AS 주문건수 FROM 제품;`으로 썼다가 두 가지 실수 발견
  - `주문일` 컬럼은 `주문` 테이블에 있는데 `FROM 제품`으로 잘못 조회함
  - 집계함수(`COUNT`)와 비집계 컬럼(`YEAR(주문일)`)을 같이 쓰면서 `GROUP BY`를 빠뜨림 → `GROUP BY 주문년도` 추가해서 해결

## 참고 자료

- SQL_PBL_온라인서점_실습워크북 (Google Docs)
- SQL_함수_PBL_온라인서점_실습워크북_Day2 (Google Docs)
- GROUP BY/ROLLUP/집계함수 실습 워크북 (캡처, 문제 3~6)
