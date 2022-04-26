## select_type

- SELECT 문의 유형을 출력하는 항목
- SELECT 문이 단순히 FROM 절에 위치한 것인지, 서브쿼리인지, UNION 절로 묶인 SELECT 문인지 등의 정보를 제공
    - SIMPLE : UNION이나 내부 쿼리가 없는 SELECT 문이라는 걸 의미한다.
    - PRIMARY : 서브쿼리가 포함된 SQL 문이 있을 때 첫 번째 SELECT 문에 해당하는 구문에 표시되는 유형
    - SUBQUERY : 독립적으로 수행되는 서브쿼리를 의미
    - DERIVED : FROM 절에 서브쿼리라는 의미
    - UNION : UNION 및 UNION ALL 구문으로 합쳐진 SELECT 문에서 첫 번째 SELECT 구문을 제외한 이후의 SELECT 구문에 해당한다는 걸 나타낸다.
    - UNION RESULT : UNION ALL이 아닌 UNION 구문으로 SELECT 절을 결합했을때 출력된다.
    - DEPENDENT SUBQUERY : UNION 또는 UNION ALL을 사용하는 서브쿼리가 메인 테이블의 영향을 받는 경우로, UNION으로 연결된 단위 쿼리들 중에서 처음으로 작성한 단위 쿼리에 해당되는 경우이다.
    - DEPENDENT UNION : UNION 또는 UNION ALL을 사용하는 서브쿼리가 메인 테이블의 영향을 받는 경우로, UNION으로 연결된 단위 쿼리 중 첫 번째 단위 쿼리를 제외하고 두 번째 단위 쿼리에 해당되는 경우
    - UNCACHEABLE SUBQUERY : 말 그대로 메모리에 상주하여 재활용되어야 할 서브쿼리가 재사용되지 못할 때 출력된다.
    - MATERIALIZED : IN 절 구문에 연결된 서브쿼리가 임시 테이블을 생성한 뒤, 조인이나 가공 작업을 수행할 때 출력되는 유형

## type

- 테이블의 데이터를 어떻게 찾을지에 관한 정보를 제공
- 테이블을 처음부터 끝까지 전부 확인할지 아니면 인덱스를 통해 바로 데이터를 찾아갈지 등을 해석
    - system : 테이블에 데이터가 없거나 한개만 있는 경우로, 성능상 최상의 type이라고 할 수 있다.
    - const : 조회되는 데이터가 단 1건일때 출력되는 유형으로, 성능상 매우 유리한 방식이다. 고유 인덱스나 기본 키를 사용하여 단 1건의 데이터에만 접근하면 되므로 속도나 리소스 사용 측면에서 지향해야 할 타입이다.
    - eq_ref : 조인이 수행될 때 드리븐 테이블의 데이터에 접근하며 고유 인덱스 또는 기본 키로 단 1건의 데이터를 조회하는 방식
    - ref : eq_ref 유형과 유사한 방식으로, 조인을 수행할 때 드리븐 테이블의 데이터 접근 범위가 2개 이상일 경우를 의미
    - ref_or_null : ref 유형과 유사하지만 IS NULL 구문에 대해 인덱스를 활용하도록 최적화된 방식
    - range : 테이블 내의 연속된 데이터 범위를 조회하는 유형으로 범위 스캔을 수행하는 방식

## extra

- SQL 문을 어떻게 수행할 것인지에 관한 추가 정보를 보여주는 항목
    - Distinct : 중복이 제거되어 유일한 값을 찾을 때 출력되는 정보
    - Using where : WHERE 절의 필터 조건을 사용할 경우
    - Using temporary : 데이터의 중간 결과를 저장하고자 임시 테이블을 생성
    - Using index : 물리적인 데이터 파일을 읽지 않고 인덱스만을 읽어서 SQL 문의 요청사항을 처리할 수 있는 경우를 의미
    - Using filesort : 정렬이 필요한 데이터를 메모리에 올리고 정렬 작업을 수행
    - Using join buffer : 조인을 수행하기 위해 중간 데이터 결과를 저장하는 조인 버퍼를 사용
    - Using union/ Using intersect/ Using sort_union
    - Using index condition : Using where 방식과 달리, 필터 조건을 스토리지 엔진으로 전달하여 필터링 작업에 대한 Mysql 엔진의 부하를 줄이는 방식이라고 이해하면 된다.
    - Using index condition(BKA) : Using index condition 유형과 비슷하나, 데이터를 검색하기 위해 배치 키 액세스를 사용하는 방식
    - Using index for group-by : Group by 구문이나 Distinct 구문이 포함될 때 인덱스로 정렬 작업을 수행
    - Not exists : 하나의 일치하는 행을 찾으면 추가로 행을 더 검색하지 않아도 될 때 출력되는 유형