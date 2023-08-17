---
목차

0. [📌 Overview](#Overview)
1. [📌 Table](#Table)
2. [📌 SELECT, ORDERBY](#SELECT,ORDERY)
3. [📌 WHERE(filtering)](#WHERE)
4. [📌 LIKE, Regexp](#LIKE)
5. [📌 집계함수](#집계함수)
6. [📌 사칙연산 & 문자 핸들링 함수](#사칙연산과문자핸들링함수)
7. [📌 숫자 핸들링 함수들](#숫자핸들링함수들)
8. [📌 서브쿼리](#서브쿼리)
9. [📌 GROUP BY](#groupby)
10. [📌 IF/CASE](#IF/CASE)
11. [📌 Make Table Column](#tableandcolumn)
12. [📌 정규화](#정규화)  
13. [📌 JOIN](#join)
14. [📌 INSERT](#insert)
15. [📌 Union](#Union)
---

# Overview
- 문법은 MySQL 기준으로 정리
- [Codding Apple SQL 강의](https://codingapple.com/course/sql-and-database/)를 토대로 정리
  - 명강의이니 사서 듣는 게 좋다.

# Table
- database는 폴더, table은 파일로써 생각한다.

![image](https://github.com/ChaejinE/DBs/assets/69780812/e834ae9e-40aa-4c7d-a099-4440bbd1ee0e)

- 데이터를 보관하기 위해서는 column이라는 것으로 어떤 데이터를 저장할 것인지 만들어 두어야된다.

## Data Type - [Reference](https://www.mysqltutorial.org/mysql-data-types.aspx)
![image](https://github.com/ChaejinE/DBs/assets/69780812/236b0e4d-313d-482a-a774-caf99d249add)

- Data Type에는 여러 종류들이 있고, 대표적으로 문자, 숫자, 소수, 시간, bool등이 있다.
- 문자 저장시 VARCHAR라고하는 것을 자주 사용한다. 용량을 알맞게 지정하여 사용한다.
- CHAR(10)의 경우 10자 저장 시, 10자 만큼의 용량을 차지하고, 5자 저장해도 10자 만큼의 용량을 차지한다. 고정 글자의 경우 CHAR 타입이유용할 수 있다.
- VARCHAR(300)의 경우 10자를 저장하면 300자 만큼의 용량이 아니라 10자 + 1bytes를 저장한다. 256자 이상이면 + 2bytes이다.

![image](https://github.com/ChaejinE/DBs/assets/69780812/f009b4e3-a1b0-4780-ac97-435b0cff1be1)

- 숫자에는 INT, BIGINT, DECIMAL 을 주로 사용한다. 저장 가능한 용량에 따라 잘 선택하는 것이 중요하다. 소수점의 경우에는 FLOAT, DOUBLE, DECIMAL에 저장한다. 정확도 관점에서 FLOAT, DOUBLE은 안좋을 수 있으나 성능은 좋아진다.
- 양의 숫자 저장 시, Column 만들 때 unsinged 옵션을 키면된다.

![image](https://github.com/ChaejinE/DBs/assets/69780812/1b00be8e-357d-4dde-8b2e-3914b20e4746)

- 날짜에는 보통 DATETIME을 쓴다. MySQL에서 TIMESTAMP도 있지만 2038년 까지만 저장되어 보통 쓰지 않는다고 한다.
- 바이너리 데이터는 BLOB, JSON은 JSON 등을 사용한다.
- DBMS 종류마다 저장할 수 있는 Type이 다르다.

# SELECT,ORDERY

<img width="334" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/4367135d-5976-4ddd-9e96-50399cdeba0b">

```sql
select * from product
```
- 모든 Column 출력

```sql
select 상품명 from product
```

<img width="152" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/5c320869-d092-43a6-b43e-f9866035a6f8">

```sql
select 컬럼명1, 컬럼명2 from <table>
```
- 위로도 컬럼을 조합하여 만들 수 있다.

```sql
select * from <database>.<table>
```
- 출력이 안될 경우, 데이터 베이스 명까지 적어본다.

```sql
select * from product order by 3 desc
```
- 3번째 컬럼으로 product database를 정렬한다.
- desc는 내림차순, asc는 오름차순이다.

<img width="408" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/0057b3d0-6395-4840-b746-00d0b60e1bb5">

```sql
select * from <table> order by <column1> asc, <column2> desc;
```
- column1로 먼저 오름차순 정렬 후 column2로 내림차순 정렬하는 방법

```sql
select * from product order by 가격 asc, 카테고리 desc
```
- 가격이 작은 순서대로 정렬하되 가격이 같으면 카테고리 내림차순으로 정렬하는 방법이다.

# WHERE
```sql
select * from product where 카테고리 = '가구'
```

- Column 값이 '가구' 인 행을 필터링해준다.
  - Column 명에는 따옴표를 쓰지 않지만 문자 값에는 써줘야된다.

<img width="405" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/a475a96f-915a-4b68-8c1b-6656b2d6672f">

```sql
select * from product where 가격 > 50000
```
- ">, <, =, !=, >=, <=" 가능

```sql
select * from product
where 가격 between 5000 and 8000
```
- 가격이 5000 이상 8000 이하(5000 <= x <= 8000)
- between 연산자를 통해 구간 필터링을 할 수 있다.

<img width="485" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/a66018f3-8fdf-404c-9c48-135cc2f0aada">

## 여러 조건식
```sql
select * from product where 가격 = 5000 and 카테고리 = '가구'
```
- 이거나, 이고 인지에 따라 OR, AND를 붙여주면된다.

```sql
select * from product 
where 가격 = 5000 and (카테고리 = '옷' and 카테고리 = '가구');
```
- 먼저 연산하고 싶은 조건식이 있으면 ```()```을 사용하자.

```sql
select * from product 
where not 가격 = 5000
```
- 가격이 5000 원이 아닌 것을 볼 수 있다. ```가격 != 5000```과 동일하다.

<img width="472" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/504f80d0-b2f7-484a-96c3-0d09211fd47f">

```sql
select * from product 
where 카테고리 = '가구' or 카테고리 = '식품' or 카테고리 = '신발'
```
- 카테고리가 가구, 식품, 신발인 경우에 대해 조회하는 sql문인데, 이렇게하면 다소 복잡하다. 따라서, 경우에 따라 where 문이 너무 길어지면, 아래 방법이 더 편하다.

<img width="503" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/9a07e077-7f75-4fb1-9bed-4a461a2e57a8">

```sql
select * from product 
where 카테고리 in ('가구', '식품', '신발')
```
- 여러 Column인 경우에는 in이 유용하지 않다. 하나의 Column인 경우에만 사용하자. (처리속도도 조금 빠르다고 한다.)

## Summary
- where은 행을 필터링하는 데에 사용한다고 생각하면 된다.
- 필터링 및 조회를 잘하고 싶으면 무슨 데이터를 출력하고 싶은지 한글로 먼저 정리하는 습관을 가지자.

# LIKE
- 이 연산자들 또한 필터링으로 생각할 수 있다. 정확히는 Search다.
- where은 정확한 내용을 가지고 필터링을 한다. 나무소파, 천소파 이런게 있는데 소파라고만 찾으면 where로 찾을 수 있을까? 못찾는다. 컴퓨터는 지능이없다.

```sql
select * from product
where 상품명 like '%소파%'
```
- %는 아무 문자라는 뜻이다. 아무 문자 + 소파 + 아무 문자
  - %소파 -> 아무 문자 + 소파. 소파로 끝나는 문자열들을 찾는 것이다.

<img width="519" alt="스크린샷 2023-07-13 오전 10 28 19" src="https://github.com/ChaejinE/DBs/assets/69780812/14cbfd19-5cf7-437f-8f5d-5added44c135">

```sql
select * from product
where 상품명 like '__소파'
```
- 소파 앞에 몇개 글자가 있는 문자열만 검색할 때 ```_``` 를 사용한다.
- ```_```의 갯수가 아무 문자의 개수를 뜻한다.

## Sumary
- where 조건 식에 LIKE, %, _ 로 검색을 할 수 있다.
- 다만 문자앞에 %쓰면 ** ndex를 활용하지 못해 성능 저하 이슈가 있을 수 있다.**
- 문자데이터를 담고 있는 Column에서만 사용된다.
  - CHAR를 사용하면 주의해야된다. CHAR(6)의 경우 가나다라를 저장하면 가나다라__ 이런식을 저장한다. 즉, ```where 한글 LIKE '%가나다라'```를 필터링으로 주면, 가나다라로 끝나는 단어를 찾아주는 것인데 가나다라__는 뒤에 공백이있는 것으로 판정되어 검색이 안된다.

# 집계함수
```sql
select MAX(사용금액) from card
```

```sql
select max(결제횟수), max(사용금액) from card
```
- MAX : 해당 컬럼에 대한 최댓값
- MIN : 해당 컬럼에대한 최소값
- AVG : 해당 컬럼에 대한 평균값
  ```sql
  select avg(사용금액) from card where 고객등급 = 'vip'
  ```
- SUM : 해당 컬럼에 대한 합산
- 문자보다는 **숫자에 주로 쓰는 집계함수**들이다.

<img width="119" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/0685ddbc-ca3c-46ef-aefc-5cc7fef9b918">

- COUNT : 해당 컬럼에 대한 행 수

```sql
select max(사용금액) as 최댓값 from card
```
- as를 사용하면 집계함수 결과의 컬럼명을 지정할 수 있다.

```sql
select distinct 연체횟수 from card
```
- distinct는 중복되는 값을 지울 수 있다.
  - distinct가 없으면 0인 값을 갖는 행이 여러개면 모두 다 출력된다.

```sql
select sum(distinct 연체횟수) from card
```
- distinct를 이용하면, 유니크한 값들에 대한 집계를 하는데 응용할 수 있다.

```sql
select 사용금액 from card order by 사용금액 desc limit 1
```
- order by + limit으로 max, min을 모두할 수 있다. 데이터가 매우 많을 경우 이게 더 빠르다.

# 사칙연산과문자핸들링함수
```sql
select 사용금액 * 10 from card
```
- +, -, *, / 사칙연산으로 해당 컬럼이 integer이면 수행 가능

```sql
select 사용금액 * 10 as 실제사용금액 from card
```
- 새로운 컬럼으로서 사용도 가능하다. 원본은 그대로 보존된다.

<img width="132" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/66c22c26-e210-4ce2-b48e-eef3d59fff2d">

```sql
select 사용금액 / 결제횟수 from card
```
- 컬럼 끼리도 사칙 연산가능하다. 위는 결제 횟수 당 평균 사용금액이 될 것이다.
- 숫자 타입의 컬럼에만 사용하자.

```sql
select concat(고객명, 고객등급) from card
```
- 컬럼들 끼리 연속적으로 붙여지는 문자열 연산 수행이다.

```sql
select concat(고객명, 고객등급, '메롱') from card
```
- 직접 문자를 기입하여 사용할수도 있다.
- **Postgres, Oracle은 concat대신 ||을 쓴다.**

<img width="118" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/7c73542e-7a83-4cb7-b0ca-c0c85ad54f5f">

```sql
select trim('   고객명   ') from card
```
- 좌,우 공백 제거

```sql
select replace(고객등급,'패', '훼') from card
```
- 마음에 안드는 문자 변경하기

<img width="121" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/20283d29-da1c-4cd1-9296-f82e524f0fc9">

```sql
select substr(고객명, 3, 2) from card
```
- 컬럼에서 일부 단어만 가져오기

<img width="108" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/00ebcd23-5acd-4567-a370-edabd6157872">

```sql
select overlay('test@naver.com' placing 'home' from 1 for 4) from card
```
- 문자의 일부를 다른 단어로 교체
  - 위는 Postgesql
  - MySQL은 ```SELECT INSERT('test@naver.com', 1, 4, 'hello')```

<img width="119" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/366b7e5c-987e-4776-bb01-e8d58fe639a2">

# 숫자핸들링함수들
```sql
select greatest(5,3,2,1,4);
```

<img width="116" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/f8fc0c5c-23ec-40cf-9cff-5a82242070e7">

```sql
select least(5,3,2,1,4);
```

<img width="105" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/228996f9-f9a5-4f8d-91c8-c7959118314e">

```sql
select floor(10.1);
```
- 내림

```sql
select ceil(10.1);
```
- 올림
- 소수점이 들어간 자료들을 깔끔하게 만들 때 사용한다.

```sql
select round(10.777, 2);
```
- 입력한 자릿수까지 반올림 해준다. ```10.78```

```sql
select trunc(10.777, 2); 
```
- 입력한 자리수까지 내림해준다. ```10.77```

```sql
select power(4, 2)
```
- 거듭제곱할 때 사용한다. ```4^2```

```sql
select abs(-100);
```
- 숫자의 절대값을 출력한다.

# 서브쿼리
```sql
select 고객명 from card
where 사용금액 > (select avg(사용금액) from card)
```
- 괄호에있는 서브쿼리 먼저 실행 후 전체 쿼리문을 수행해주는 순서로 수행된다.
- 쿼리문 2개를 각각 실행하는 것이 비효율적이면 사용한다.
- **문자 or 숫자가 들어가는 자리**에만 서브쿼리를 사용할 수 있다.
- 1개 데이터만 뱉는 쿼리문만 서브쿼리 역할이 가능하다. ```()``` 사용

```sql
select * from card 
where 고객명 in (select 고객명 from blacklist)
```
- in 문법 안에서 사용하는 특이 케이스도 있다.
- blacklist에 있는 고객들만 따로 조회하는 것이다.
- 원래 1개 데이터만 뱉을 때에만 서브쿼리역할이 가능하지만, in에서 여러 행을 뱉는 select code가 사용된다는 예외가 있다는 점이 중요하다. -> 나중에 배울 JOIN 문법 사용하면 예외를 기억안해도될지도 ?

# groupby
- 전체에대한 통계보다는 특정 그룹에 대한 통계를 내는 경우가 의미있는 경우가 많다.

```sql
select avg(사용금액) from card where 고객등급 = 'vip';
select avg(사용금액) from card where 고객등급 = '패밀리';
select avg(사용금액) from card where 고객등급 = '로열';
```
- 위 처럼 where로 특정 구문을 필터링해야하나 ? GROUP BY를 사용하면 된다 !

```sql
select 고객등급, avg(사용금액) from card group by 고객등급
```
- 해당 Column을 그루핑하여 통계를 내줄 수 있다. 
- 같은 컬럼의 값들끼리 모아주는 것이다. 이후 집계함수를 통해 통계를 내주는 것뿐.
- group by를 하는 경우는 주로 **Category Column**을 사용한다. 그룹의 의미를 생각해보는 것이 좋음.

```sql
select 고객등급, avg(사용금액) from card where 연체횟수 = 0
group by 고객등급 having 고객등급 = 'vip' or 고객등급 = '패밀리'
```
- group by의 filtering은 **having**을 사용하면된다. 동작 방식은 where과 동일하다. 헷갈리지 말자.
  - **where은 select from 결과를 필터링**한다.

# IF/CASE
- postgresql은 if 안된다.
  - ```if(조건, 참일때, 거짓일때)``` 원래는 이렇게 쓴다.

```sql
select 사용금액,
case
	when 사용금액 > 200000 then '우수'
	when 사용금액 > 100000 then '준수'
	else '그지'
end as 평가
from card;
```
- case 문을 사용한 예시이다.

```sql
select sum(
case
	when 고객등급 = 'vip' then 3
	when 고객등급 = '로열' then 2
	when 고객등급 = '패밀리' then 1
end
)
from card;
```
- 고객 등급이 vip면 3, 로열은 2, 패밀리는 1점을 부여해서 점수를 계산해보는 sql 예시이다.

# tableandcolumn
```sql
create table new_table (
	id int,
	이름 varchar(100),
	나이 int
);
```
- sql 편집기는 해당 database에서 open 해야된다.
- table명을 주고 안의 컬럼 구성을 만들어주면된다.

<div align="center">

<img width="235" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/fee04d5c-1111-4936-9836-cd52c1e53cdb">

</div>

```sql
create table public.new_table2 (
	...
);
```
- databseName.tableName 으로 바로 database를 특정해서 만들어도 된다.

```sql
create table public.new_table3 (
	id int,
	이름 varchar(100) default '홍길동',
	나이 int
);
```
- default도 지정할 수 있다.

```sql
drop table new_table2
```
- table 삭제

## 추가/수정/삭제
```sql
alter table <name> ...
```
- alter table로 테이블 추가/수정/삭제가 가능해진다.

```sql
alter table new_table add 컬럼명 varchar(1000)
```

<div align="center">

<img width="356" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/353e8377-e6f7-42df-88f6-f3be2e6ed85f">

</div>

- 컬럼명을 추가하는 예시다.

```sql
alter table new_table 
alter column 나이 type varchar(100);
```
- postgresql에서 컬럼의 타입을 변경하는 예시다.
- [Reference](https://brownbears.tistory.com/162)

<div align="center">

<img width="334" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/be3067b6-4f0e-4668-b81c-b5c9569efbb5">

<img width="349" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/30798105-8aab-44cb-9fe7-318c3f8f8385">

</div>

```sql
alter table new_table drop column 컬럼명
```
- 컬럼을 삭제하는 예시

- DDL(Data Definition Language) : DB, 테이블, 컬럼을 생성/수정/삭제하는 문법을 의미한다.
- DML(Data Manipulation Language) : Select등 다루는 문법

## 컬럼 Constraints
```sql
CREATE TABLE new_table (
	id INT not null,
	이름 VARCHAR(100),
	나이 INT
)
```
- not null : 제약 조건으로써, 데이터가 안들어오는 것을 방지할 때 쓴다.
  - id에 값이 없을 시 에러난다.

```sql
CREATE TABLE new_table (
	id INT unique,
	이름 VARCHAR(100),
	나이 INT
)
```
- 중복되는 데이터를 차단하는 제약 조건을 넣을 수도있다.

```sql
drop table new_table
CREATE TABLE new_table (
	id INT,
	이름 VARCHAR(100),
	나이 INT,
	unique(id, 이름)
);
```
- 위 처럼도 중복 데이터 제약 조건을 넣을 수 있는데, 이는 id, 이름 컬럼명 모두 중복이 발생했을 때임에 주의하자.

```sql
CREATE TABLE new_table (
	id INT,
	이름 VARCHAR(100),
	나이 INT check(나이 > 0)
);
```
- check 제한조건 함수를 통해 들어올 데이터의 값 검사가 가능하다.
  - and, or, not, in 모두 사용 가능하다.

```sql
drop table new_table;
CREATE TABLE new_table (
	id INT primary key,
	이름 VARCHAR(100),
	나이 INT
);
```
- primary key : 데이터의 각 행을 구분짓기 위함
  - primary key 역할을 하는 컬럼에 적용한다.
  - **not null, unique 제약조건이 자동 부여된다.**

```sql
CREATE TABLE new_table (
	id SERIAL primary key,
	이름 VARCHAR(100),
	나이 INT
)
```
- postgresql에서 auto increment는 serial type을 사용하면 된다.
  - 내부적으로 ```id int not null default nextval('...')``` 로 변환된다.
- primary key 지정 시 자주 사용된다.

```sql
CREATE TABLE new_table (
	id serial,
	이름 VARCHAR(100),
	나이 INT,
        constraint 제약조건명 primary key (id),
        constraint 제약조건명 check(나이 > 10)
)
```
- 위와 같은 형태로도 제약조건을 만들 수 있으니 선호도에 따라 선택하면된다.
---
- dbaever의 경우, UI로 constraints를 줄 수 있다.

```sql
ALTER TABLE 테이블명 MODIFY 컬럼명 int NOT NULL; 
```
- 이미 있는 컬럼에 제약을 추가하려면 alter table 문법을 사용하면 된다.

# 정규화
| 회원번호 | 회원이름 | 프로그램 |
| --- | --- | --- |
| 101 | 강호동 | 스쿼시 |
| 102 | 손흥민 | 헬스 |
| 103 | 김민수 | 헬스, 골프 |
- 위와 같은 데이터가 있다고 해보자.
- 생각해보면 프로그램도 하나씩 종목이 되어있어야 Search가 용이하다.
  - ```where 프로그램 like %골프%``` 이런식으로 필터링이 또 추가되야할 것이다.
  - 성능면이나 관리 측면에서도 불리해 보인다.

## 제 1정규화
| 회원번호 | 회원이름 | 프로그램 |
| --- | --- | --- |
| 101 | 강호동 | 스쿼시 |
| 102 | 손흥민 | 헬스 |
| 103 | 김민수 | 헬스 |
| 103 | 김민수 | 골프 |
- 한 칸에는 하나의 데이터만이라는 1NF, 제 **1정규화**를 거치면 위와 같이 된다.
- 이는 select 시 성능 문제도 사라지고 수정시에도 편리하게 수정할 수 있을 것이다.
- json, array data type을 써도되지만 수정 시 어렵고 느리다는 점을 인지 하고 있어야한다.

## 제 2정규화
| 회원번호 | 회원이름 | 프로그램 | 가격 |
| --- | --- | --- | --- |
| 101 | 강호동 | 스쿼시 | 10000 |
| 102 | 손흥민 | 헬스 | 3000 |
| 103 | 김민수 | 헬스 | 3000 |
| 103 | 김민수 | 골프 | 4000 |
| ... | xxx | 헬스 | 3000 |
| ... | xxx | 헬스 | 3000 |
| N | xxx | 헬스 | 3000 |
- 기존 테이블에 가격이라는 컬럼이 추가되었다고 생각해보자.
- 헬스의 가격이 변동되면 전부 수정하면 된다 ! 다만, 이게 몇만명씩되면.. ? 수정 시, 매우 비효율적일 것이다.
- 현재 테이블의 주제와 관련없는 컬럼을 다른 테이블로 빼는 작업을 **제 2정규화** 라고한다.
- 수강등록 현황에 대한 테이블이라면 가격은 크게 연관상이있는 컬럼이 아니라는 껏을 알 수 있다.

| 프로그램 | 가격 |
| --- | --- |
| 스쿼시 | 10000 |
| 헬스 | 3000 |
| 골프 | 4000 |
- 제 2정규화를 거쳐서 만들어진 프로그램에대한 가격 테이블이다.
- 가격이 바뀌면 이 테이블만 변경하면 되니 편리하다.
- 다만, 해당 회원이 하고 있는 프로그램의 가격을 알기 위해서는 수강등록 현황 테이블이 아니라 위 2정규화를 거친 가격 테이블을 한번 거쳐야한다는 단점이 존재하긴한다.
- RBDMS는 제 2정규화를 해놓는 것이 일반적이다.
- 2정규화의 정확한 정의는 Partial Dependency를 제거한다는 것이다.
  - 하나의 composite primary key 중 하나에만 종속되는 경우가 Partial Dependency가 있다고한다.
  - composite primary key는 합쳐서 primary key를 만들 수 있는 컬럼들을 의미한다.
  - Partial Dependency가 있는 컬럼들은 다른 테이블로 빼줄 필요가 있다.

## 제 3정규화
| 프로그램 | 가격 | 강사 | 출신대학 |
| --- | --- | --- | --- |
| 스쿼시 | 5000 | 길을용 | 서울대 |
| 골프 | 8000 | 이상구 | 고려대 |
| PT | 6000 | 박덕팔 | 연세대 |

- 위 테이블에서 composite primary key는 없고, primary key만 있는 상태라고 생각하면, 제 2정규화는 할 필요가 없다. 하지만 출신 대학은 강사 컬럼에 종속성이 있어보인다.
- 이 출신 대학 컬럼을 빼면 제 3정규화라고 부르며 이렇게 일반 컬럼에 종속된 컬러을 다른 테이블로 빼서 만든 테이블을 제 3정규형이라한다.
- 제 3정규화에 대한 이유는 제 2정규화와 비슷하다. 단점도 2정규화와 비슷하다.
- 제 4,5,6 정규화도 있지만 보통 제 3정규화까지 진행해놓는다.
- 제 3정규화는 제 2정규형에서 transitive dependency를 제거한 것이라한다.
  - transitive dependency는 컬럼1에 종속된 컬럼 2에 종속되는 컬럼 3이 transitive dependency가 있다고 한다.
  - primary key 에 종속된 컬럼에 종속되어있는 잔챙이 컬럼들을 빼주는 것이다.
- 테이블 쪼갤때에 첫 컬럼은 항상 Primary key를 넣어주는 것이 좋다.
  - 동명이인 문제 -> 다른 테이블 데이터 사용 시 다른 테이블의 Primary key를 사용해 테이블에 표시하고 쪼개면된다. 이 때, 사용되는 다른 테이블의 primary key가 main table에서 **foregin key**라 한다.
  - foregin key는로 등록해둔다.

<div align="center">

<img width="644" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/c7ff5054-cb23-47e0-af57-acfc478b9782">

<img width="540" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/341d78f2-61f3-46bc-9ee5-273db75883ef">

</div>

- dbeaver 에서는 table - foreign key에서 지정을 해주면 된다.
- Ref Column이 Column을 참조하는 형태가 된다.
- foreign key 덕분에 연관된 정보를 쉽게 찾을 수 있다.
- 다른 테이블에서 데이터를 실수로 삭제하는 것이 방지된다. (foreign key가 있으면 삭제 시 에러가 나기때문)

# join
- 정규화로 인해 나눠진 테이블들을 합칠 수 있는 방법

<div align="center">

<img width="384" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/1029dfd6-3e61-4609-abe3-16b76d546464">

<img width="281" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/05a7a0ca-baec-41bf-9481-544cbb882088">

</div>

- 위와 같이 강사이름이 Foreign Key로 연결되어있는 두 테이블이 있다고 하자.
 
```sql
select 프로그램, 강사, 출신대학 from program, teacher
```
- program, teacher table에 강사가 동일한 column이 있어서 헷갈릴 수 있다.

```sql
select progam.프로그램, teacher.강사, 출신대학 from progam, teacher
```
- 이런식으로 table 명을 명시해주는게 좋다.

```sql
select * from program, teacher
```
- 이렇게하면, 행에대한 모든 조합을 출력해준다.
- table이 각 1억개 데이터를 갖고있으면 1억 x 1억으로 끝나지도 않는다..
- where과 같이 필터링을 통해 정확히 원하는 데이터를 얻도록 해야한다.

## inner join
```sql
select * from program 
inner join teacher
on 강사id = teacher.id
```
- on을 통한 조건에 맞게 program에 teacher 테이블의 데이터를 조인해준다.
- on이 없었으면 ```select * from program, teacher````과 동일하게 모든 조합을 출력한다.
  - 보통 모든 조합을 찾을 때에는 ```select * from program cross join teacher```과 같이 **cross join**을 사용한다. 가독성 때문에 사용한다, dummy 데이터 생성에도 사용하기도 한다.

```sql
select * from table1
inner join table2 on ...
inner join table3 on ...
```
- 테이블을 연달아서 붙일 수 있으며 table1, 2를 inner join하고, 이 join한 결과에 table3과 inner join을 하는 방식으로 연산이 진행된다.

## leftjoin
```sql
select * from program left join teacher
on 강사id = teacher.id
```
- 그냥 join을 했을 때에는 on에 대한 필터링 결과를, 즉 해당 조건에만 핏하게 결과가 나온다.
- left join은 연관된 데이터가 없더라도 join 이후 연관이안된 데이터들도 출력해준다.
- 데이터가 없더라도 보여주는 테이블은 왼쪽인 progam의 데이터들을 포함하여 출력해준다.

<div align="center">

<img width="656" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/9814902a-74cc-402e-b7f7-559862456698">

</div>

## right join
```sql
select * from program right join teacher
on 강사id = teacher.id
```
- right join은 오른쪽 teacher table을 inner join 이후 추가로 연관이 없는 데이터를 붙여준다.
  - **연관이 없다는 것은 teacher table에서 program table과 on으로 만든 조건에따른 접점이 없는 것을 의미한다.**
<div align="center">

<img width="645" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/ef8f9394-794c-448b-9f20-f96d41bf3296">

</div>
---
- right, left join은 테이블간 접점없는 쓰레기(?) 행들을 출력하고 싶을 때 사용된다.
  - 데이터가 없는게 있는지, debugging
  - ```where 강사id is null```만 넣으면 빈게 있는지 쉽다.
- ```left join```과 ```left outer join````은 같은 의미다.

## fulljoin
```sql
select * from program full join teacher
on 강사id = teacher.id
```
- left, right join을 모두 한 결과를 보여주는 join 이다.

# insert
```sql
create table stock (
	id serial primary key,
	상품명 varchar(100),
	가격 int
)
```
- 테이블 먼저 생성

```sql
insert into stock (id, 상품명, 가격) values (1, '김치', 500)
```
- 해당 컬럼에 매칭해서 데이터를 sql로 넣을 수 있다.
- id 같은 경우 auto increment이므로 쓸 필요는 없다.
- **모든 컬럼에 데이터를 넣는 경우에는 ( )을 생략할 수 있다.**

<img width="272" alt="image" src="https://github.com/ChaejinE/DBs/assets/69780812/276f5229-6368-4568-b29a-b03826dd6fa0">

- 문자, 숫자를 values로 넣어주고 있으므로 SubQuery도 사용이 가능하다. 다만, SubQuery는 하나의 값만 return하는 문법이어야한다.

```sql
insert into stock select * from stock2
```

```sql
select * into stock from stock2
```
- 위처럼 쿼리문으로 stock2라는 다른 테이블의 값을 복사해올 수 있다.
- table 복사를 통해 테스트하고, 임시로 사용하기 위한 데이터를 만들 때 사용한다.

# Update/Delete
```sql
update stock 
set 가격 = 1000
where id = 1;
```
- update는 update, set, where 이 3가지로 Data를 수정한다.
  - ```update <table>```, ```set col1 = value, col2 = value```, ```where <condition>```
  - 여기서 set에서 '='는 대입(assign) 기능이다.

```sql
update stock 
set 가격 = 가격 + 100
where id = 1;
```
- 기존 Column에서 id = 1 Data의 값에 100원이 더해진다.
- ```where```이 빠지면 set에서 설정한 column의 모든 Data에 적용되니 실무에서 대참사가 일어날 수 있다. 주의하자.

```sql
insert into stock (id, 상품명, 가격) values (10000, '테스트', 1000);
delete
from stock 
where id = 10000;
```
- id 10000의 Data를 Insert 해주고, delete 해주는 예시다.
- 행을 삭제하려면 ```delete / from / where``` 이 3가지를 해야된다. ```delete/ from```만으로 delete를 해버리면, table의 모든 컬럼의 데이터가 날아가니 주의하자. 
- 삭제하려는 Table에 Foreign Key로 사용중인 Column이 존재한다면, 해당 행은 삭제가 불가능하다.

```sql
update A inner join B on <condition>
set 
where <row condition>
```
- join table도 update 사용이 가능하다.

```sql
delete 
from A inner join B on <condition>
where <row condition>
```
- join table도 delete 사용이 가능하다.

```sql
delete A
from A inner join B on <condition>
where <row condition>
```
- delete 뒤에 table명이 명확히 들어가면 join된 table에서 A Table의 안에서의 정보만이 삭제된다.
- 전부 다 삭제하고 싶으면 A, B 라고 두면 된다.
TODO: Postgresql에서는 위 내용이 안된다.

# Union
```sql
select * from stock
union
select * from stock2
```
- select 결과를 합쳐준다.

```sql
select * from stock where id = 1
union
select * from stock where id = 100
```
- ```select * from stock where id = 1 or 100```과 같은 효과를 낼 수도 있다.
- *주의할 점*은 Column의 개수만 가지고 있어야한다. MySQL에서는 컬럼명이 달라도 개수만 같으면 된다.
  - 이렇다고 Column 명을 다르게 두고 사용하는 것은 바람직하지 않은 것 같다.
- Union 시에는 중복 데이터는 제거해주며 중복데이터 쓰려면 ```union all```을 쓰면 된다.
- Join은 table을 양 옆으로 붙이고 싶을 떄 쓰는 것과 비슷하고 union은 수직으로 붙이고 싶을 때 사용한다.

# view
- view는 가상의 테이블이며 테이블 처럼 사용할 수 있다.
```sql
create view <view> as
select col1, col2, ...
from <table>
```
- view를 생성하는 방버이다.
- select로 찾았던 행들을 테이블로 저장하고 싶을 때 사용한다.

```sql
create view vew2 as
select 상품명
from product 
inner join sales
on sales.id = product.id;
```
- select에서 *을 사용하면, 테이블에 id라는 중복 컬럼이 있어서 Postgresql에서는 오류가난다. 컬럼을 명확히 해야할 것 같다.
---
- 복잡한 join 결과들을 view로 만들어 두면 재사용할 수 있어 편리해진다.
- 실제 테이블은 아니라서 용량을 많이 차지하지 않는다.
- table에 컬럼 변경 필요 시 veiw 만들어서 먼저 실험 가능
- view안에서 또 select해서 view를 만들수도 있다.
- view는 실제 테이블이 생성되는게 아니라 select 문법을 테이블형태로 눈속임해주는 것 뿐이다.

# Stored procedure
- sql 쿠ㅓ리문을 한 단어로 축약. 즉, 함수와 같다.

<div align="center">

![functions](image.png)

</div>
- Postgresql 에서는 Functions로 되어있다.
- ```get_all```이라는 Function을 만들어보자.
  - 우클릭 -  Create new funnction

```sql
CREATE OR REPLACE function public.get_all()
RETURNS TABLE (
    id int4,
    상품명 varchar(50),
    가격 int4
) AS $$
BEGIN
    RETURN QUERY SELECT * FROM product WHERE price > 5000;
END;
$$ LANGUAGE plpgsql;;
```
- Postgresql은 생각보다 만드는게 복잡했다.
- Table을 Return 해주면 위처럼 데이터 타입과 리턴할 Column명 리스트를 적어줘야된다..
- Return querty 실행으로 쿼리를 작성해준다.
- ```call get_all()```을 하면 실행된다. TODO: Postgresql에서 안됨