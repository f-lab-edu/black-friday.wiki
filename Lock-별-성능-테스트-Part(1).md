# Lock 별 성능 테스트의 의의

* Lock 종류에 따른 속도를 비교하고 더 나은 조건을 찾아가는 것에 의의를 둔다.
* Lock을 통한 동시성 이슈 즉 적합성 검사에서의 중요성을 알아보고자 한다.
<br/>

> 제품 상품 및 재고 유효성 체크 코드
<pre>
<code>
//유효성 테스트 코드
Map<String,Object> map = new HashMap<>();
ProductDto productDto = null;
//상품 사용여부 체크
if(product != null ){
    productDto = new ProductDto(product);
    if(productDto.getUseYn().equals("N")) {
        return new ResultVO<>("FAIL", "중지된 상품 상품입니다.");
    }
}else {
    return new ResultVO<>("FAIL", "존재하지 않는 상품입니다.");
}

List<ProductItemDto> resultItemDto = new ArrayList<>();

ProductDefaultDto searchDto = new ProductDefaultDto();
searchDto.setPNum(productDto.getPNum());
productDto.setItemList(productRepository.selectProductItemList(searchDto));

//상품 유효성 체크
if(!productDto.getItemList().isEmpty()){
    for(OrderItemDto itemDto : orderDto.getItemList()) {
        for (ProductItemDto pItemDto : productDto.getItemList()) {
            if (Objects.equals(itemDto.getPitmIdx(), pItemDto.getIdx())){
                //개수가 작을 경우
                if(itemDto.getPCnt() > pItemDto.getPItmCnt()){
                    return new ResultVO<>("FAIL","신청하신 상품의 개수가 부족합니다.");
                }
                resultItemDto.add(pItemDto);
            }
        }
    }
}
</code>
</pre>
<br/>


> 부하 조건
<pre>
<code>
stages: [
		{duration :'1m', target : 50},
		{duration :'3m', target : 100},
		{duration :'5m', target : 300},
		{duration :'8m', target : 500},
		{duration :'5m', target : 300},
		{duration :'3m', target : 100},
		{duration :'1m', target : 50}
	],
	thresholds: {
		http_req_duration : ['avg < 1000','p(95) < 1000'], //95%가 100ms 안에 응답되도록 해보기
		http_req_failed: ['rate < 5.00'], //fail이 5% 아래여야함
	}
</code>
</pre>


- http_req_duration : 전체 요청중 95%는 1000ms 안에 응답이 발생해야합니다.
- http_req_failed : api 요청에 status 가 5% 아래여야 제일 좋은 환경이라고 할 수 있습니다.
<br/>


### Lock을 걸지 않은 상태에서의 주문 처리 발생시 재고 현황 비교

> 부하 테스트 결과

![Untitled](https://github.com/f-lab-edu/black-friday/assets/67618667/82771108-fb07-47b5-9cef-aad911f03f89)

- 총 요청 들어온 개수는 1031980 번의 응답 요청이 발생을 하였습니다.

- 요청 및 응답 처리 속도는 평균 404.96ms 를 만족하였고 95% 요청을 1000ms 아래로 잡은 내용에서는 정상적으로 작동한것을 알 수 있습니다.

- http_req_failed에 대한 조건인 실패율은 5% 미만이라고 하였지만, 총 78.83% 실패율을 보였습니다. 이것은 전체 1031980 중  813530번이 실패하였다고 할 수 있습니다. 
  - 다만 이 결과는 status 결과가 200이라는 전제 하에 이루어진 경우이기 때문에 이 결과는 온전히 실패한 결과라고 볼 수는 없습니다.
  - 왜냐하면 재고 수량 이슈에 따른 예외처리로 인한 결과 또한 실패로 간주하기 때문입니다.


> 적합성 검사

* 조건 : lock이 추가가 되어있지 않고 단순히 유효성 체크만 추가가 된 상황 재현
* 초기 상품 재고량 : 1000개 
<br/>

> 상품 확인을 위한 쿼리
<pre>
<code>
SELECT
 	a.p_num ,
 	SUM(b.p_cnt)
  FROM orders a
  JOIN (
  		select
  		 	o_idx,
  		 	p_cnt
  		  FROM order_item
  ) b ON a.idx = b.o_idx
  GROUP BY a.p_num;
  
  //기존 상품 하나당 한 옵션에 대한 주문만을 진행하였습니다.
  //해당 조회는 상품 번호와 주문한 개수를 조회하여 상품별로 나열했습니다.
</code>
</pre>
<br/>

> DB 상품 재고 결과

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/907203d2-9894-4725-880e-060da6b180a9)



왼쪽 : 주문 결과 , 오른 : 상품 재고 결과

초기 재고량은 1000 이었지만 오히려 1000 보다 초과하여 주문이 발생하였습니다.

이유 : 동시성 이슈로 같은 재고에 대한 접근이 모두 허용되므로 이러한 원인이 발생하였습니다. 

적합성 검사 x (실패)


### 비관적 Lock을 이용한 성능 테스트


<pre>
<code>
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select p from Product p where p.pNum = :productNum")
Product selectProductPessimisticLock(@Param("productNum") String productNum);
</code>
</pre>

* JPA 에서는 LocakModyType로 PESSIMISTIC_WRITE를 제공합니다. 비관적 LOCK에 해당하며 MYSQL에서 `for UPDATE`에 해당합니다.



> 부하 테스트

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/cf3928cf-e5ce-4264-af21-cd51a67ceec4)



- 총 요청 들어온 개수는 1031065번의 응답 요청이 발생을 하였습니다.
- 요청 및 응답 처리 속도는 평균 405.44ms 를 만족하였고 95% 요청을 1000ms 아래로 잡은 내용에서는 정상적으로 작동한 것을 알 수 있습니다.
- http_req_failed에 대한 조건인 실패율은 5% 미만이라고 하였지만, 총 85.79% 실패율을 보였습니다. 이것은 전체 1031065중  884619번이 실패하였다고 할 수 있습니다. 
   - 다만 이 결과는 status 결과가 200이라는 전제 하에 이루어진 경우이기 때문에 이 결과는 온전히 실패한 결과라고 볼 수는 없습니다. 
   - 왜냐하면 재고 수량 이슈에 따른 예외처리로 인한 결과 또한 실패로 간주하기 때문입니다.


> 적합성 검사

기대효과 : db lock을 사용하기 때문에 데이터 적합성에서 이슈가 없어야 합니다.

- 왼쪽(주문결과)과 오른쪽(상품재고결과)을 비교하였을 때  주문 상품 개수와 재고 개수가 서로 50000을 넘어가지 않고 합이 50000임을 확인을 통해 적합성 검사에서 통과된 것을 알 수 있습니다.

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/9adbbb64-a47f-4bf4-a635-e00b882babbf)
<br/>

### 낙관적 LOCK 테스트
* 낙관적 락은 JPA에서 제공하는 기술로 version 컬럼을 도입하므로써 업데이트시 버전과 일치하지 않을 경우 에러를 발생시켜 동시성을 유지하는 기술입니다.

> 낙관적 락 생성 쿼리
<pre>
<code>
//강제로 버전을 업데이트 하는 lock 타입입니다.
@Lock(LockModeType.OPTIMISTIC_FORCE_INCREMENT)
@Query("select p from Product p where p.pNum = :productNum")
Product selectProductoptimisticLock(@Param("productNum") String productNum);
</code>
</pre>
<br/>


* 낙관적 락은 코드를 어떻게 작성하냐에 따라 성능이 차이가 발생할 수 있습니다.
* 코드 작성 별 성능을 확인해보았습니다.

> 첫번째 적용한 코드
<pre>
<code>	
     while(true) {
          try{
              orderService.insertOrderOptimisticLock(dto); //주문 처리
          }catch (ObjectOptimisticLockingFailureException e) {
              log.error("### 낙관적 락 버전 불일치 발생 ### {}",e.getMessage());
          }
      }
  // 주문 처리시 상품의 version 컬럼 값이 불일치 할 경우 다시 while 문을 통해 재 주문처리에
  //진입하도록 설계
</code>
</pre>


> 우려 점
* 대량의 api 요청이 발생하기 떄문에 특정 사용자에게 무한 기다림 현상이 발생할 수 있겠다는 생각이 들었습니다.
* 왜냐하면 version 컬럼의 숫자를 통해 해당 업데이트 일치 여부를 확인하게 되는데 지속적으로 while 문을 통해 version이 불일치하게 되면 문제가 될 수 있을거라 판단 됩니다.

> k6 결과

첫번쨰 결과 성공률은 0%에 해당하고 실패율은 99.97% 결과가 나왔습니다. 뭔가 결과가 이상하게 나왔네요.

아마 우려했던 반복문의 이슈가 있지 않았을까 하는 생각이 듭니다.

그리고 1000 ms 안에 동작을 해야하는데 59초정도 응답 요청이 발생하였습니다. 이것만으로 보아도 해당 코드가 문제가 많은 코드임을 알 수 있습니다.

> 적합성 검사

적합성 결과 두 데이터 테이블을 보게 된다면 둘다 적합성 이슈는 확인 되지 않았습니다.

이것을 통해 데이터 동시성 제어에 관해서는 락이 제대로 걸리고 있다는 것을 알 수 있었습니다.

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/d49066c1-33b4-499e-b385-ef6145f99e12)


## 적합성은 통과했으니 속도를 개선해보기

첫번째 테스트 코드 제일 기초 코드를 적용했을 때는 예상외로 많은 시간이 걸렸습니다. 

특정 사용자에게 무한루프와 비슷한 현상이 발생하여 요청 시간이 오래 걸렸을 거라 추측되는 부분들이 있습니다.

이번에는 그러한 부분들을 배제할 수 있는 형태로 코드를 짜도록 해보았습니다.


> 캐싱을 통해 쿼리를 최소화 하여 조회되도록 처리
<pre>
<code>
//db lock
Product product = productRepository.selectProductoptimisticLock(dto.getPNum());

while(true) {
    try{
        //캐싱 정보
        int cacheVersion = (int) cacheManager.getCache("productVersion").get(dto.getPNum()).get();
        //캐싱 정보가 불일치 할 경우 예외처리
        if(cacheVersion != product.getVersion()) {
            throw new OptimisticLockException("캐싱 product version 불일치");
        }

         orderService.insertOrderOptimisticLock(dto,product);
         //마지막에는 for update이기 떄문에 무조건 업데이트 진행
         product = productRepository.save(product);

         // 업데이트 후에는 캐시 갱신
         cacheManager.getCache("productVersion").put(dto.getPNum(), product.getVersion());

        }catch (OptimisticLockException e) {
            log.error("### 낙관적 락 버전 불일치 발생 ### {}",e.getMessage());
            product = productRepository.selectProductoptimisticLock(dto.getPNum());
        }
}
</code>
</pre>

> k6 결과
![image](https://github.com/f-lab-edu/black-friday/assets/67618667/5a9ec254-4669-423e-84c3-921545eab8ce)


충분히 속도가 1000ms 아래로 내려온 것을 알 수 있었습니다.

캐싱을 적용하였을 경우 좀 더 속도가 개선되었습니다. 캐싱을 통해 불필요한 상품 조회가 줄어들었다는 장점이 발휘된 것으로 보입니다.


**하지만 아직은 많이 부족합니다.** 

결국 while문을 계속 타기 때문에 무한루프의 여지가 늘 있는 불안한 코드에 해당합니다.

그리하여 무한정 접근보다는 특정 제한 갯수를 정하여 처리하는 것이 좀 더 좋을 것으로 보입니다.

제한 횟수를 3으로 설정하여 도출한 결과를 확인해보겠습니다.

<pre>
<code>
    public void insertOrderOptimisticLockAsyncCacheNoLimit(OrderDto dto) throws Exception {

        //db lock
        Product product = productRepository.selectProductoptimisticLock(dto.getPNum());

        int count = 1;
        boolean flag = true;

        while(true) {
            try{
                if(count > 3){
                    flag = false;
                    break;
                }
                //캐싱 정보
                int cacheVersion = (int) cacheManager.getCache("productVersion").get(dto.getPNum()).get();
                //캐싱 정보가 불일치 할 경우 예외처리
                if(cacheVersion != product.getVersion()) {
                    throw new OptimisticLockException("캐싱 product version 불일치");
                }

                orderService.insertOrderOptimisticLock(dto,product);
                //마지막에는 for update이기 떄문에 무조건 업데이트 진행
                product = productRepository.save(product);

                // 업데이트 후에는 캐시 갱신
                cacheManager.getCache("productVersion").put(dto.getPNum(), product.getVersion());
            }catch (OptimisticLockException e) {
                log.error("### 낙관적 락 버전 불일치 발생 ### {}",e.getMessage());
                count++;
                Thread.sleep(100);
                product = productRepository.selectProductoptimisticLock(dto.getPNum());
            }
        }

        if(!flag) {
            throw new OptimisticLockException("3번의 재시도 결과 실패하였습니다.");
        }

    }
</code>
</pre>

* while 횟수를 3개로 제한을 두었고 thread.sleep(100) 설정하여 동작되도록 하였습니다.
* 이렇게 설정할 경우 무한루프빠지는 경우는 없을 것으로 판단됩니다.


> 결과
![image](https://github.com/f-lab-edu/black-friday/assets/67618667/8038eab3-dc77-4e68-9e45-a242008c9d5e)

테스트 결과 낙관적 락 모든 테스트 중 현재 테스트가 제일 응답 속도가 빨랐으며, 무한정 루프를 걱정하지 않아도 되는 조건에 해당하게 되었습니다.

**하지만 이 보다 더 좋은 코드는 분명히 존재합니다.** 그리고 낙관적 락을 이용하여 조금 더 성능이 좋은 프로세스를 구축할 수 있는 여지가 있다고 보입니다.

좀 더 공부하여 이보다 발전된 코드를 도출할 수 있도록 할 계획입니다.