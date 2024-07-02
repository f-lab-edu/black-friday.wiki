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


## 낙관적 락(Version) 테스트


> JPA에서 제공하는 Lock 방식에 해당합니다.
<pre>
<code>
 @Lock(LockModeType.OPTIMISTIC_FORCE_INCREMENT)
 @Query("select p from Product p where p.pNum = :productNum")
 Product selectProductoptimisticLock(@Param("productNum") String productNum);
</code>
</pre>


> 재고 업데이트 방식
* UPDATE는 service단에서 재고 정보를 minus메소드를 이용하여 차감하고 그 결과를 업데이트 하는 방식을 적용
<pre>
<code>
//ProductItem Dto 메소드에 해당합니다.
public void minusItemCnt(int cnt) {
        this.pItmCnt -= cnt;
}

//minusItemCnt 결과를 바로 상품 재고에 덮어쓰는 방식을 적용
public boolean updateProductItemPcnt(ProductItemDto itemDto) throws Exception {
    QProductItem qProductItem = QProductItem.productItem;
    return jpaQueryFactory.update(qProductItem)
            .set(qProductItem.pItmCnt,itemDto.getPItmCnt())
            .where(new BooleanBuilder().and(qProductItem.idx.eq(itemDto.getIdx())))
            .execute() > 0;
}
</code>
</pre>


> k6 결과

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/90d0788d-81f3-4d9a-86ad-09c7f451b199)
* 응답 속도는 1000ms 아래인 것을 확인할 수 있었습니다.


> 적합성 검사 결과

왼쪽은 주문 결과이며 , 오른쪽은 상품 재고 현황입니다.

적합성 결과 서로 일치함을 확인하였습니다.

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/f12c59c6-c3e9-4a70-b80b-901d78b0c506)


## CAS(CompareAndSet) 방식 테스트


> 동시성 제어 체크를 위한 코드
<pre>
<code>
@Modifying
@Query(value="update product_item set p_itm_cnt = p_itm_cnt - :cnt where idx = :idx and p_itm_cnt >= :cnt",nativeQuery = true)
int updateProductItemPcntCompareAndSet(@Param("idx") long idx, @Param("cnt") int cnt);
</code>
</pre>
<br/>

* 위 코드의 조건은 해당 상품의 재고가 구매하는 개수보다 크거나 같을 경우에만 업데이트 되도록 하는 쿼리입니다.
* 위의 쿼리를 만족하는 이유는 MYSQL 기준으로 `격리수준`에 따라 적용되는 범위가 달라집니다.
  - `MYSQL 격리수준`에 대한 내용은 다른 글에서 자세히 알아보겠습니다.

* 총 10개 항목의 재고수는 모두 1000개입니다.


> k6 결과

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/61019b83-5b4f-4810-87b0-c9b04ed98e0b)


http_reqs : 총 1098335번의 요청이 발생하였고, 구매 성공률은 0.26%에 해당합니다.

http_req_duration : 클라이언트로부터의 요청 응답시간은 처음 목표했던 1000ms 보다 훨씬 아래인 23.04ms 결과가 나왔습니다.


> 적합성 검사 결과
* 왼쪽은 사용자 상품 구매 개수이며, 오른쪽은 상품에 대한 재고 수량입니다.

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/d4e4fb02-6a5c-4221-9108-b8e15bbfbd44)


상품 구매 개수와 남은 재고수량의 합이 모두 1000이라는 일관성있는 결과가 나왔으므로, 동시성 제어가 완벽하게 이루어진것임을 확인할 수 있었습니다.


### JPA @Version (낙관적 락) 과 CAS를 이용한 동시성 제어에 대한 성능차이 결과

Version을 이용한 성능 부하 테스트에서는 95% 응답 결과가 26.2ms 결과가 나왔고, CAS를 이용하여 성능테스트 결과는 95% 응답 결과가 23.04로 좀 더 우세한 결과를 도출하였습니다.

다만 동시성 제어에 대한 두 방식 모두 적합성에서 우수하게 나타내고 있다는 점은 동일하게 볼 수 있었습니다.

### 결론
낙관적 락도 좋지만 최대한 DB 자원에 무리가 가지 않고 `격리수준`에 따라 성능을 개선할 수 있는 방법은 CAS를 이용하여 처리하는 것이 더 좋겠다는 생각이 들었습니다.

만약 금액적인 부분이 정말 중요한 은행 관련된 그런 부류일 경우에는 `격리수준`이 하이레벨이어야 하겠지만 그렇지 않다면 Lock을 적용하기 보단 순수 쿼리를 이용하여 적합성을 확인하는 방법이 좋지 않을까 생각이 듭니다.