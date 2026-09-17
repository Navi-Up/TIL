# 2026-09-17 집계 함수 (COUNT·SUM·AVG·MAX·MIN·GROUP BY·HAVING)

## 오늘 배운 것

- **집계 함수**: COUNT(*), COUNT(DISTINCT), SUM, AVG, MAX, MIN으로 "전체적으로 몇 개/합계/평균"을 구하는 법
- **GROUP BY**: 특정 컬럼 기준으로 그룹을 나눠 그룹별 통계를 계산
- **HAVING**: 그룹으로 묶은 뒤 그룹 단위 조건을 필터링 (WHERE는 그룹 묶기 전 개별 행 조건)
- **SQL 처리 순서**: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
- CASE문 + 집계 함수를 결합해 구간별(가격대 등) 통계 뽑기

## 실습 — "북마루" 서점 PBL (집계 함수)

### 0단계. 신규 주문 데이터 추가

```sql
USE bookstore;

INSERT INTO book_order VALUES
('O011','BK006','서준호',2,'2025-08-14','2025-08-18','2025-08-19'),
('O012','BK009','한소연',1,'2025-08-15','2025-08-19','2025-08-20'),
('O013','BK001','김도윤',3,'2025-08-16','2025-08-20','2025-08-21'),
('O014','BK010','박지훈',2,'2025-08-17','2025-08-21','2025-08-27'),
('O015','BK003','정하늘',1,'2025-08-18','2025-08-22','2025-08-23'),
('O016','BK006','이수민',4,'2025-08-19','2025-08-23','2025-08-24');
```

### 문제 1. 전체 도서 수 세기 (COUNT(*))

```sql
SELECT COUNT(stock) as 전체도서수 from book;
```

### 문제 2. 취급 분야 수 세기 (COUNT(DISTINCT))

```sql
SELECT COUNT(DISTINCT category) as 분야수 from book;
```

### 문제 3. 특정 분야 도서 수 세기 (COUNT(*), WHERE)

```sql
SELECT COUNT(*) as IT도서수 from book
where category = 'IT';
```

### 문제 4. 전체 재고 수량 합계 (SUM)

```sql
SELECT SUM(stock) as 전체재고수량 from book;
```

### 문제 5. 재고 부족 도서의 재고 합계 (SUM, WHERE)

```sql
SELECT sum(stock) as 재고부족합계 from book
where stock <= 10;
```

### 문제 6. 전체 도서 평균 정가 (AVG, ROUND)

```sql
SELECT ROUND(AVG(price), 0) as 평균정가 from book;
```

### 문제 7. 최고가·최저가 도서 가격 (MAX, MIN)

```sql
SELECT MIN(price) as 최저가, MAX(price) as 최고가 from book;
```

### 문제 8. 전체 재고 자산 가치 계산 (SUM, 산술연산자)

```sql
SELECT SUM(price * stock) as 재고자산총액 from book;
```

### 문제 9. 분야별 도서 수 집계 (GROUP BY, COUNT)

```sql
SELECT category as 분야, COUNT(*) as 도서수 from book
GROUP BY category
ORDER BY 도서수 desc;
```

### 문제 10. 분야별 평균 정가 집계 (GROUP BY, AVG, ROUND)

> 처음에 문제9와 같은 COUNT(*) 쿼리를 그대로 재사용해서 틀렸음. AVG(price)로 바꿔야 하는데, 정리 파일에는 고친 답을 다시 옮겨 적지 못해서 빠져 있음 — 나중에 채워 넣을 것.

```sql
-- TODO: SELECT category as 분야, ROUND(AVG(price)) as 평균정가 from book
-- GROUP BY category
-- ORDER BY 평균정가 desc;
```

### 문제 11. 분야별 재고 합계 집계 (GROUP BY, SUM)

```sql
SELECT category as 분야, SUM(stock) as 재고합계 from book
GROUP BY category
ORDER BY 재고합계 desc;
```

### 문제 12. 분야별 최고가-최저가 격차 분석 (GROUP BY, MAX, MIN, 산술연산자)

```sql
SELECT category as 분야, (MAX(price) - MIN(price)) as 가격격차 from book
GROUP BY category
ORDER BY 가격격차 desc;
```

### 문제 13. 2권 이상 계약된 출판사 찾기 (GROUP BY, HAVING, COUNT)

```sql
SELECT publisher as 출판사, COUNT(*) as 출간도서수 from book
GROUP BY publisher
HAVING COUNT(*) >= 2
ORDER BY 출간도서수 desc;
```

### 문제 14. 평균 정가가 높은 프리미엄 분야 찾기 (GROUP BY, HAVING, AVG)

```sql
SELECT category as 분야, AVG(price) as 평균정가 from book
GROUP BY category
HAVING AVG(price) >= 18000
ORDER BY 평균정가 desc;
```

### 문제 15. 재고가 확보된 도서만 대상으로 한 분야별 평균 재고 분석 (WHERE, GROUP BY, HAVING, AVG)

```sql
SELECT category as 분야, AVG(stock) as 평균재고 from book
WHERE stock >= 5
GROUP BY category
HAVING AVG(stock) >= 20;
```

### 문제 16. 단독으로 존재하는 분야 찾기 (GROUP BY, HAVING, COUNT)

```sql
SELECT category as 분야, COUNT(*) as 도서수 from book
GROUP BY category
HAVING COUNT(*) = 1;
```

### 문제 17. [종합] 가격대별 도서 수와 평균 재고 통계 (CASE, GROUP BY, COUNT, AVG)

```sql
SELECT CASE
        WHEN price < 15000 then '저가'
        WHEN price <= 25000 then '중가'
        else '고가' END as 가격대, COUNT(*) as 도서수, ROUND(AVG(stock)) as 평균재고 from book
GROUP BY
    CASE
        WHEN price < 15000 then '저가'
        WHEN price <= 25000 then '중가'
        else '고가' END
ORDER BY 도서수 DESC;
```

### 문제 18. 전체 주문 현황 요약 (COUNT, SUM)

```sql
SELECT COUNT(qty) as 전체주문건수, SUM(qty) as 총주문수량 from book_order;
```

### 문제 19. 재주문(반복 주문)이 발생한 도서 찾기 (GROUP BY, HAVING, COUNT, SUM)

```sql
SELECT book_id as 도서코드, COUNT(qty) 주문건수, SUM(qty) as 총주문수량 from book_order
GROUP BY book_id
HAVING 주문건수 >= 2
ORDER BY 주문건수 desc;
```

### 문제 20. [종합] 배송이 느린 우려 고객 찾기 (GROUP BY, HAVING, AVG, DATEDIFF)

```sql
SELECT customer_name as 고객명, COUNT(*) as 주문건수, ROUND(AVG(DATEDIFF(ship_date, order_date))) as 평균배송소요일 FROM book_order
GROUP BY customer_name
HAVING AVG(DATEDIFF(ship_date, order_date)) > 5
ORDER BY 평균배송소요일 DESC;
```

## 막혔던 점 & 해결

- **문제 10**: 분야별 평균 정가를 구해야 하는데 문제9(도서 수 COUNT) 쿼리를 그대로 복사해서 AVG로 바꾸지 않은 채 제출 → 결과 컬럼이 완전히 달라짐. GROUP BY 문제를 풀 때 "무엇을 집계할지"를 먼저 정하고 함수를 골라야 한다는 걸 다시 확인함.
- **HAVING vs WHERE 구분**: 문제15처럼 "재고 5권 이상인 도서만 대상으로" 같은 개별 행 조건은 WHERE, "그 결과의 평균 재고가 20 이상인 분야만" 같은 그룹 조건은 HAVING으로 나눠 써야 한다는 걸 문제 15에서 명확히 체감함.

## 참고 자료

- [HYUNDAI] AI Insight Campus · AI 서비스 개발 과정 — SQL 집계함수 PBL 실습 문제지 (온라인 서점 "북마루" 데이터)
