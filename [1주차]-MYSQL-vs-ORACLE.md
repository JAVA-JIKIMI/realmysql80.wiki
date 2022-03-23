# MYSQL vs ORACLE

## 특징 별 차이

- MySQL은 GPL을 제공하지만, Oracle은 그렇지 않다.
- Oracle은 Linux, UNIX, Windows, Mac OS X 운영체제 까지만 호환이 가능하지만, MySQL은 거기에 더불어 Symbian, BSD, 그리고 AmigaOS에도 호환이 가능하다.
- MySQL은 full-text 그리고 해시 인덱스를 제공하지만, Oracle은 거기에 더불어 비트맵, function-based, 파티션등 다양한 기능을 추가적으로 제공한다.
- Oracle만 분산 데이터베이스를 제공한다.
- Oracle은 엔터프라이즈급 환경에서 더 적절하고, MySQL은 소규모 또는 중간 규모의 프로젝트에 적합하다.
- MySQL은 무료이고, Oracle은 라이센스 비용이 필요하다

## 차이점 비교 분석

[차이점 비교 (1)](https://www.notion.so/d156835c79d1471d8515fe16a8089c1b)

[타입 비교 (1)](https://www.notion.so/11c56125aab0432280be5536dbeda978)

## 문법 비교

### NULL 값 확인

```java
ex) (ORACLE) SELECT NVL(USER_ID,'') FROM KGON
ex) (MYSQL ) SELECT IFNULL(USER_ID,'') FROM KGON
```

### 현재날짜 시간 확인

```java
ex) (ORACLE) SELECT SYSDATE FROM DUAL;
ex) (MYSQL ) SELECT NOW() FROM DUAL;
```

### 날짜포맷 변환

```java
ex) (ORACLE) SELECT TO_CHAR(REG_DATE, 'YYYYMMDD HH24MISS') FROM DUAL;
ex) (MYSQL ) SELECT DATE_FORMAT(REG_DATE, '%Y%m%d%H%i%s') FROM DUAL;
```

### 요일변환의 숫자범위

```java
ex) (ORACLE) SELECT TO_CHAR(SYSDATE, 'D') FROM DUAL; [결과값: 오늘이 수요일인경우 4를 반환]
ex) (MYSQL ) SELECT DATE_FORMAT(NOW(), '%w') FROM DUAL; [결과값: 오늘이 수요일인경우 3을 반환]
```

### 문자 병합

```java
ex) (ORACLE) SELECT USER_ID FROM KGON WHERE USER_ID LIKE '%' || 'kgon' || '%'
ex) (MYSQL ) SELECT USER_ID FROM KGON WHERE USER_ID LIKE CONCAT('%','kgon','%')
```

### 형 변환

```java
ex) (ORACLE) SELECT TO_CHAR(632) FROM DUAL
ex) (MYSQL ) SELECT CAST(1234 AS CHAR) FROM DUAL
```

### 페이징 처리

```java
ex) (ORACLE) SELECT * FROM ( SELECT ROWNUM , A.* FROM (SELECT * FROM KGON) A )WHERE ROWNUM BETWEEN 0 AND 10
ex) (MYSQL ) SELECT * FROM KGON LIMIT 0, 10
```

## 참고

- [https://www.integrate.io/blog/oracle-vs-mysql/](https://www.integrate.io/blog/oracle-vs-mysql/)
- [https://kgon.tistory.com/33](https://kgon.tistory.com/33)