# B-Tree 인덱스 vs 어댑티브 해시 인덱스

# B-Tree 인덱스

![111](https://user-images.githubusercontent.com/2491418/159692339-ecad97b7-ae5e-4044-b26c-4394c5ff9ea3.png)


[https://zorba91.tistory.com/293](https://zorba91.tistory.com/293)

- 트리 구조를 통해 인덱스를 순회하여 데이터를 조회하므로 log(N) 성능을 보여준다.
    
    > **🤔  왜 균형된 트리구조를 사용할까?**
    
    우선 트리구조를 사용하지 않는 다른 방법은 해시 테이블을 사용할 수 있다. 
    해시 테이블은 해시키를 사용하여 순회없이 바로 검색할 수 있다는 장점이 있지만 euqal이 아닌 >,< 등 범위 검색시에는 전혀 효율을 발휘하지 못한다. 
    또한 정렬되지 않은 트리구조는 순회시에 운이 좋을 경우에는 log(n)의 효율을 발휘하지만, 운이 좋지 않을 경우에는 O(n)이라는 최악의 효율을 발휘할 수 도 있기 때문에, 정렬된 트리구조를 사용하게 되었다.
    > 
- 데이터가 많아져도, 데이터 접근에 소요되는 비용이 크게 증가되지 않지만, 상황에 따라 효율지 좋지 않다.
- 자주 사용되는 데이터 탐색에도 매번 트리의 경로를 쫒아가야 한다.
- Mutex Lock이 과도하게 잡히게 되면, 적은 데이터 셋에도 불구하고 DB 자원 사용 효율이 떨어진다.

# 어댑티브 해시 인덱스

![222](https://user-images.githubusercontent.com/2491418/159692366-1f1ff419-0db7-41ca-90bb-e87c50161f57.png)

[https://tech.kakao.com/2016/04/07/innodb-adaptive-hash-index/](https://tech.kakao.com/2016/04/07/innodb-adaptive-hash-index/)

- 이런 단점을 해결하기 위해, B-Tree를 타지 않고 바로 데이터에 접근한다.
- 자주 사용되는 데이터 값만 내부적으로 판단하여 상황에 맞게 해시 값을 생성한다.
- 어댑티브 해시 인덱스에 할당되는 메모리는 전체 `Innodb_Buffer_Pool_Size`
의 `1/64`만큼으로 초기화 된다.
- 주의해야 할 점은 오래된 테이블인 경우에도 해시가 여전히 메모리에 남아있을 수 있다.

### 어댑티브 해시 인덱스 조회

```java
show variables like '%adaptive%';

// result
| Variable_name                      | Value |
| innodb_adaptive_flushing           |	ON   |
| innodb_adaptive_flushing_lwm       |	10   |
| innodb_adaptive_hash_index         |	ON   |
| innodb_adaptive_hash_index_parts   |	8    |
| innodb_adaptive_max_sleep_delay    |150000 |
```

### 어댑티브 해시 인덱스 수정

```java
set global innodb_adaptive_hash_index = 'ON';
```

## 참고

- [https://tech.kakao.com/2016/04/07/innodb-adaptive-hash-index/](https://tech.kakao.com/2016/04/07/innodb-adaptive-hash-index/)
- [https://zorba91.tistory.com/293](https://zorba91.tistory.com/293)
- [https://rebro.kr/167](https://rebro.kr/167)