# 낙관적 트랜잭션 관리 성능 테스트

JPA에서는 @Version 컬럼을 이용한 트랜잭션 관리를 할 수 있습니다. 일명 낙관적 락(Optimistic Lock)이라고 합니다. 

이번 내용은 지금까지 블랙 프라이데이에서 Java lock, Dead lock, Optimistic lock을 이용하여 성능 테스트를 했습니다.

하지만 Lock이라는 시스템을 적용하지 않고 순수 쿼리를 이용하여 동시성 제어를 하는 방법에 대하여 얘기하려고 합니다.


## Version 방식과 CAS(CompareAndSet) 방식의 성능 차이 비교

> 성능 테스트 조건
<pre>
<code>
stages: [
        {duration :'8m', target : 50},
    ],
    thresholds: {
        http_req_duration : ['avg < 1000','p(95) < 1000'], //95%가 100ms 안에 응답되도록 해보기
        http_req_failed: ['rate < 5.00'], //fail이 5% 아래여야함
    }
</code>
</pre>