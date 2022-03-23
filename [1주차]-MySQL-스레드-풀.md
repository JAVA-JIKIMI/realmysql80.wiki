# MySQL 스레드 풀

> 😢  MySQL 서버 엔터프라이즈 에디션은 스레드 풀(Thread Pool) 기능을 제공하지만 MySQL 커뮤니티 에디션은 스레드 풀 기능을 지원하지 않는다.
> 

![그림1.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/50a82547-3209-41d9-a141-0a732c40c64a/그림1.png)

# MySQL 커뮤니티 에디션 스레드 모델

- 클라이언트가 MySQL 서버에 접속하게 되면 클라이언트의 요청을 처리해 줄 스레드를 생성한다.
- 클라이언트가 작업을 마치고 커넥션을 종료하면 커넥션을 담당하던 스레드는 다시 스레드 캐시로 되돌아간다.
- 스레드 캐시에 일정 개수 이상의 대기 중인 스레드가 있으면 스레드 캐시에 넣지 않고 스레드를 종료시킨다.
- 스레드 캐시에는 일정 개수의 스레드만 스레드 캐시에 존재하게 한다.
- 이때 스레드 캐시에 유지할 수 있는 최대 스레드 개수는 thread_cache_size 시스템 변수로 설정한다.
- 하지만 이는 클라이언트에 대한 설정으로 접속하는 스레드가 많아지게 되면 MySQL 서버에 부하가 발생할수 있다.

# MySQL 엔터프라이즈 에디션 스레드 풀

- MySQL 커뮤니티 에디션에서도 스레드 풀 기능을 사용하고자 한다면 동일 버전의 Percona Server에서 스레드 풀 플러그인 라이브러리를 MySQL 커뮤니티 에디션 서버에 설치해서 사용하면 된다.
- 스레드 풀은 내부적으로 사용자의 요청을 처리하는 스레드 개수를 줄여서 MySQL 서버의 CPU가 제한된 개수의 스레드 처리에만 집중할 수 있게 서버의 자원 소모를 줄이는 것을 목적으로 한다.
- 만약 스레드 풀이 처리 중인 작업이 있는 경우에는 thread_pool_oversubscribe 시스템 변수(기본값은 3)에 설정된 개수 만큼 추가로 더 받아들여서 처리한다. (단, 이 값이 너무 크면 스케줄링해야 할 스레드가 많아져서 스레드 풀이 비효율적으로 작동할 수도 있다.)
- 모든 스레드 그룹의 스레드가 각자 작업을 처리하고 있는 상태에서 새로운 쿼리 요청이 들어오더라도 스레드 풀은 thread_pool_stall_limit 시간 동안 기다려야만 새로 들어온 요청을 처리할 수 있다. (thread_pool_stall_limit을 0에 가까운 값으로 설정해야 한다면 스레드 풀을 사용하지 않는 편이 나을것이다)

## 이럴때는 스레드 풀을 사용하는게 좋다

- 트랜잭션이 증가할 경우, MySQL 서버의 CPU 성능을 효율적으로 사용할 수 있도록 쿼리 수행 시점을 제한할 수 있다.
- 클라이언트 접근이 max-connections 값 이후로 접근 요청하게 되면 해당 요청은 거절되면서 오류가 발생할 수 있지만 스레드 풀을 사용하여 오류없이 가용성을 증가시킬 수 있다.
- 쿼리가 지연되거나 오랜시간 수행될 때 데드락을 피할 수 있다.

## 이럴때는 스레드 풀을 피하는게 좋다

- 데이터베이스 부하에 무관하게 언제나 빨리 끝나는 쿼리를 사용할때는 스레드 풀로 관리되는게 오히려 비효율적이다.
- 많은 커넥션들이 동시 수행될 때 MySQL 서버는 ‘핫 스팟'을 더 오랜 시간 점유하기 위해 필요한 ‘핫 스팟'들을 가짐?

## 스레드 캐시와 스레드 풀은 같은 의미 아닐까?

- 기능만 살펴보았을땐 비슷하다고 생각할 수 있다.
- 차이는 어느 측면에서 제공하는 기능인지 생각해보면 알수 있다.
- 스레드 캐시는 클라이언트 사이드에 부하를 줄이기 위한 노력으로 커넥션을 재사용하기 위한 용도이다.
- 스레드풀은 서버 사이드에서 부하를 줄이기 위해 스레드 사용을 제한하기 위한 용도이다.
- 쓰레드 캐시 설정만 알맞게 적용한다면 스레드 풀을 어느정도는 커버할 수 있다.

## 참고

- [https://yelimkim98.tistory.com/52?category=964499](https://yelimkim98.tistory.com/52?category=964499)
- [http://www.yes24.com/Product/Goods/103415627](http://www.yes24.com/Product/Goods/103415627)
- [https://yhjin.tistory.com/m/92](https://yhjin.tistory.com/m/92)
- [https://xdhyix.wordpress.com/2017/04/12/mariadb-mysql-percona-server-threadpool-정리/](https://xdhyix.wordpress.com/2017/04/12/mariadb-mysql-percona-server-threadpool-%EC%A0%95%EB%A6%AC/)
- [https://dba.stackexchange.com/questions/86989/whats-the-advantage-of-thread-pool-in-mysql-mariadb](https://dba.stackexchange.com/questions/86989/whats-the-advantage-of-thread-pool-in-mysql-mariadb)
- [https://jiku90.tistory.com/14](https://jiku90.tistory.com/14)