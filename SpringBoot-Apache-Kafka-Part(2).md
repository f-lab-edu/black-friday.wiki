# 쿠폰 발급 하기

## 쿠폰 발급 동작 원리

> CouponProducerService

* **쿠폰 발급 요청 메소드(sendMessage)**
<pre>
<code>
    private static final String TOPIC = "coupon_create";

    private final KafkaTemplate<String, String> kafkaTemplate;

    public void sendMessage(ProductCouponEpinRequest productCouponEpinRequest) throws JsonProcessingException {
        ObjectMapper objectMapper = new ObjectMapper();
        kafkaTemplate.send(TOPIC,objectMapper.writeValueAsString(productCouponEpinRequest));
    }
</code>
</pre>

* **sendMessage는** 쿠폰 생성에 필요한 정보를 카프카에 전달하는 메소드에 해당합니다.
* **kafkaTemplate.send**는 카프카로 전달하는 프로듀서에 해당하게 됩니다.
<br/>

> CouponConsumerService

* **쿠폰 발급 메소드(couponCreate)**
<pre>
<code>
/**
     * 쿠폰 생성 전달
     * @param epinDto
     * @throws Exception
     */
    private Map<String,String> couponCreate(String message) throws Exception {

        Map<String,String> sendMap = new HashMap<>();

        ObjectMapper mapper = new ObjectMapper();

        ProductCouponEpinRequest productCouponEpinRequest = mapper.readValue(message, ProductCouponEpinRequest.class);
        ProductCouponEpinDto epinDto = ProductCouponEpinDto.createOf(productCouponEpinRequest);

        ProductCouponDto configDto = new ProductCouponDto();
        configDto.setIdx(epinDto.getIdx());
        configDto= productCouponService.selectProductCoupon(configDto);
        if(configDto == null ){
           sendMap.put("status", HttpStatus.UNPROCESSABLE_ENTITY.name());
           sendMap.put("id",epinDto.getId());
           sendMap.put("idx",epinDto.getIdx()+"");
           sendMap.put("message","잘못된 접근입니다.");
           return sendMap;
        }

        if(configDto.getCouponCnt() == 0){
            sendMap.put("status", HttpStatus.UNPROCESSABLE_ENTITY.name());
            sendMap.put("id",epinDto.getId());
            sendMap.put("idx",epinDto.getIdx()+"");
            sendMap.put("message","해당 상품에 대한 쿠폰을 생성할 수 없습니다.");
            return sendMap;
        }

        String couponNum = "";

        //중복 쿠폰 검색을 필터를 위한 용도
        Map<String,String> existCouponsMap = new HashMap<>();
        //쿠폰생성
        while (true) {
            couponNum = CouponRandomUtil.randomMix(10);
            //중복된 쿠폰 정보가 이미 존재할 경우에 대한 체크
            if(existCouponsMap.get(couponNum) == null) {
                epinDto.setCouponNum(couponNum);
                ProductCouponEpinDto existCheck = productCouponService.selectProductCouponEpin(epinDto);
                if (existCheck == null) {
                    break;
                }else {
                    existCouponsMap.put(couponNum,couponNum);
                }
            }
        }

        sendMap.put("status", HttpStatus.OK.name());
        sendMap.put("id",epinDto.getId());
        sendMap.put("idx",epinDto.getIdx()+"");
        sendMap.put("couponNum",couponNum);
        sendMap.put("useType",epinDto.getUseType());
        return sendMap;
    }
</code>
</pre>

- **couponCreate 동작원리**
    - 1-1) 쿠폰 발급 서비스에서의 sendMessage 결과에 대한 **컨슈머**가 받습니다.
        - message로 온 데이터는 역직렬화되어 문자열로 날라오게 됩니다.
    - 1-2) 받은 메세지 결과를 토대로 **ProductCouponEpinRequest**로 매핑을 합니다.
        - **ProductCouponEpinRequest**는 쿠폰 생성을 위한 Dto에 해당합니다.
    - 1-3) **selectProductCoupon**를 통해 쿠폰 Config 정보를 가져옵니다.
        - **selectProductCoupon**은 어떤 이벤트에 대한 쿠폰인지를 확인하는 절차입니다.
    - 1-4) 이벤트에 대한 쿠폰 생성 조건이 이상이 없다면, 쿠폰 랜덤 생성을 통해 쿠폰을 발급합니다.
        - 중복 쿠폰이 생성되지 않을 때까지 **while** 문을 돌게 됩니다.
    - 1-5) 쿠폰이 생성되면 **sendMap**에 담아 리턴합니다.
<br/>

- **쿠폰 반환 및 데이터베이스에 등록(couponInsert)**
<pre>
<code>
/**
 * 쿠폰 생성 결과 처리
 * @param message
 * @throws Exception
 */
@KafkaListener(topics = "coupon_create", groupId = "couponGroup")
public void couponInsert(String message) throws Exception {

    Map<String,String> map = couponCreate(message);
    ProductCouponEpinDto dto = new ProductCouponEpinDto();
    dto.setId(map.get("id"));
    dto.setIdx(Long.parseLong(map.get("idx")));

    if(map.get("status").equals(HttpStatus.OK.name())) {
        dto.setCouponNum(map.get("couponNum"));
        dto.setUseType(map.get("useType"));
        dto.setUseStatus(CouponUseStatus.NONE.name());
        productCouponService.insertProductCouponEpin(dto);
    }

    CompletableFuture<String> future = couponConsumerMap.get(dto.getId()+"_"+dto.getIdx());
    if (future != null) {
        if(!map.get("status").equals(HttpStatus.OK.name())) {
            logger.error("### non-blocking future exception . ### ");
            future.completeExceptionally(new Exception(map.get("message")));
        }else {
            future.complete(dto.getCouponNum());
            logger.error("### non-blocking 실행. ### {} :", dto.getCouponNum());
            couponConsumerMap.remove(dto.getId() + "_" + dto.getIdx());
        }
    } else {
        logger.error("### non-blocking future 없음 . ### ");
    }
}


/**
 * 쿠폰 발급 초기값 생성(비동기 )
 * @param code
 * @return
 */
public CompletableFuture<String> waitForString(String code){
    CompletableFuture<String> future = new CompletableFuture<>();
    couponConsumerMap.put(code,future);
    return future;
}
</code>
</pre>

- **couponInsert** 동작원리
    - **2-1) couponCreate** 부분의 결과를 가져오게 됩니다.
    - **2-2)** 해당 결과를 **ProductCouponEpinDto**에 담아 **insertProductCouponEpin** 실행합니다.
        - **insertProductCouponEpin** 쿠폰 정보를 데이터베이스에 저장하게 됩니다.
    - **2-3) CompletableFuture**는 **non-blocking** 처리를 통해 쿠폰 발급 요청한 API로 쿠폰 결과를 반환하게 됩니다.
    - **2-4)** 만약에 **couponCreate** 단계에서 **sendMap**의 status 값이 200이 아니라면, **future.completeExceptionally**를 통해 예외 발생을 API 호출 쪽으로 전달합니다.
- **waitForString** 메소드
    - 쿠폰 생성 결과에 대한 논 블로킹 요청을 하기 전 초기값 세팅을 하는 메소드에 해당합니다.
<br/>

>Controller

* **쿠폰 발급 요청 API**
<pre>
<code>
public DeferredResult<?> createProductCouponEpin(@RequestBody ProductCouponEpinRequest productCouponEpinRequest,
                                                 @PathVariable String useType)  throws Exception {

        DeferredResult<ResponseEntity<?>> deferredResult = new DeferredResult<>(3000L);//timeout 3초

        try{
            if(!memberSession.isAuthenticated()){
                logger.error("### 인증되지 않은 접근. ### ");
                throw new NoExistAuthException("회원 인증을 진행해주시기 바랍니다.",HttpStatus.UNAUTHORIZED.name());
            }
            productCouponEpinRequest.setUseType(useType);

            //비동기 컨슈머 결과 확인
            CompletableFuture<String> future = couponConsumerService.waitForString(productCouponEpinRequest.getId()+"_"+productCouponEpinRequest.getIdx());
            future.thenAccept(result -> {
                deferredResult.setResult(ResponseEntity.ok(result));
            })
            .exceptionally(e -> {
                deferredResult.setResult(new ResponseEntity<>(e.getMessage(), HttpStatus.UNPROCESSABLE_ENTITY));
                deferredResult.setErrorResult(e);
                return null;
            });

            couponProducerService.sendMessage(productCouponEpinRequest);
        }catch(Exception e) {
              deferredResult.setResult(new ResponseEntity<>("쿠폰생성시 오류가 발생하였습니다.", HttpStatus.UNPROCESSABLE_ENTITY));
              deferredResult.setErrorResult(e);
              return deferredResult;
        }
        return deferredResult;
}
</code>
</pre>

- createProductCouponEpin 메소드 동작원리
    - 3-1) **DeferredResult**를 우선 선언합니다.
        - 해당 객체는 **CompletableFuture** 논 블로킹 처리에 대한 결과를 반환하기 위한 변수입니다.
            - **DeferredResult**에 대한 timeout은 3초로 3초간 처리 결과가 없을 시 timeout과 함께 api 요청 결과를 반환합니다.
    - 3-2)**couponConsumerService.waitForString**
        - 논 블로킹 처리시 CompletableFuture에 대한 초기값 설정에 해당합니다.
        - **thenAccept**을 통해 컨슈머 영역에서 **future.complete** 결과를 받아 처리하게 되는 구간입니다.
            - 컨슈머 결과에 대하여 반환이 되었을 시 **DeferredResult**에 담아 최종 리턴하게 됩니다.
        - future.exceptionally는 컨슈머 영역에서의 예외처리(future.completeExceptionally)에 대한 결과를 반환 받는 곳에 해당합니다.
            - 해당 결과를 DeferredResult에 담아 최종 반환합니다.
    - 3-3) couponProducerService.sendMessage(productCouponEpinRequest)
        - 카프카 서버로 쿠폰 호출 요청 내용을 전달하는 프로듀서에 해당합니다.
<br/>

## 여기서 알아야 할 중요한 사항
### 블로킹 방식과 논 블로킹 방식 호출 순서에 대한 이해

기본적으로 우리가 아는 방식으로 쿠폰 발급에 대한 프로세스를 구현한다고 한다면, 블로킹 방식을 구현하게 됩니다. 

아래는 **블로킹 방식**으로 구현했을 때 입니다.

![스크린샷 2024-06-13 021810](https://github.com/f-lab-edu/black-friday/assets/67618667/5b72f8b6-2123-45a8-b06f-4a2ec91058b3)

위의 사진 프로세스는 프로듀서로 부터 sendMessage로 전달합니다.

컨슈머가 해당 결과를 받은 후 전역변수에 쿠폰값을 저장합니다.

그 후 프로듀서 메소드에서 해당 쿠폰 정보를 확인하고 결과를 반환합니다.

😒😒하지만 여기서 실제 결과는 생각한 것과 다르게 행동합니다.

![스크린샷 2024-06-13 021931](https://github.com/f-lab-edu/black-friday/assets/67618667/250977c7-4ac0-4118-b855-99718b8c27cd)


위의 사진을 보게 되면 쿠폰 생성된 결과를 받기 전에 이미 sendMessage를 요청한 시점 이후에 바로 최종 결과를 반환합니다. 

그렇게 되면 쿠폰 결과 값은 null 이 됩니다.

### 왜 null 값을 도출하는가??

이런 결과가 도출된 이유는 블로킹 방식은 결국 호출하는 자의 입장에서 바라보게 됩니다.

말 그대로 프로듀서에서 sendMessage를 호출하고 난 후 한 사이클은 마무리 되는 입장에 있기에 최종 반환을 하게 됩니다.  

결국 컨슈머의 결과와 상관없이 마무리가 된다는 것입니다.

그렇기 때문에 아무리 컨슈머가 쿠폰을 생성하고 전역변수에 담아 전달한다고 할지라도 최종 결과는 null 값만을 반환하게 됩니다.


### 어떻게 해야 프로듀서 메소드에서 컨슈머 결과를 받을 수 있을까요?

**논 블로킹 방식**을 이용한다면, 이러한 문제를 해결할 수 있습니다.

위의 `Controller`에서는 CompletableFuture<String> future 사용하여 논 블로킹 방식을 적용하였습니다.

### 논 블로킹 방식을 적용한 경우 프로세스

![스크린샷 2024-06-13 023239](https://github.com/f-lab-edu/black-friday/assets/67618667/b21b675c-e99c-4a60-9922-3369dbb7832b)

위의 사진을 보게 되면 프로듀서는 **waitForString**을 통해 쿠폰 발급 반환에 대한 **future**를 초기화 생성합니다.  

그리고 나서 **future**에 대한 **Accept**(응답)값을 지속적으로 요청을 합니다.

그러한 와중에 **sendMessage**를 통해 쿠폰 발급 요청을 보냅니다. **sendMessage** 이후 원래라면 바로 반환이 완료가 되어야 하지만,

논 블로킹에 대한 처리가 완료가 되지 않았기 때문에 최종 반환을 하지 않습니다.

**future** 은 지속적으로 컨슈머에 요청을 보내면서 쿠폰 결과값을 기다립니다. 

그러다 컨슈머에서 쿠폰이 발급되고 쿠폰 정보를 **future**에 담아 **complete()**를 하게 되는 시점에서 최종 반환이 완료가 됩니다.

즉 논 블로킹이라는 말은 호출된 시점에서 그 호출이 완료되기를 기다리지 않고 다음을 진행하게 하는 방식을 의미합니다.

하지만 이러한 블로킹과 논블로킹 관계에서 논 블로킹에 대한 최종 결과가 확인 되게 하기 위해서는

**DeferredResult** 리턴하는 방식을 이용해야 합니다.


## DeferredResult란 무엇인가?

**DeferredResult**란 말그대로 지연된 결과를 의미합니다. 

**DeferredResult**를 반환 값으로 설정하게 된다면, 해당 객체에 대한 결과가 세팅이 되기 전까지 결과값을 반환하지 않습니다.

그리고 DefeeredResult는 **완료, 오류, 타임아웃** 등 상황을 감지하는 기능을 가지고 있습니다.


### DeferredResult를 적용한 이유는?

쿠폰 발급 과정에서 `CompletableFuture`을 사용하여 논 블로킹 방식을 적용하였다고 했습니다.

즉, sendMessage(쿠폰 발급 요청)과 별개로 future은 동작하고 있다는 것입니다. 

하지만, Completable 한에서는 논 블로킹 일지 몰라도 Future를 제외한 API 호출 메소드는 블로킹 방식이기 때문에 future와 별개로 sendMessage 호출 이후 결과값을 반환하게 됩니다. 

이렇게 될 경우 future에 대한 결과값을 받지 못한 상황이기에 그에 대한 쿠폰 생성 번호 값은 null로 전달이 되게 됩니다.

DeferredResult를 선언하는 순간 API 메소드 모든 결과가 마무리 되기전까지는 반환을 하지 않기 때문에 논블로킹 호출에 대한 결과까지 모두 받아 볼 수 있게 되어 쿠폰 생성 결과를 받아 볼 수 있습니다.