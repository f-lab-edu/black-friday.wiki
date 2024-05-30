## 성능 테스트 상황설정
+ 상황 : 블랙 프라이데이날 상품 목록에 대한 테스트
+ api : /api/product/list/blackfriday
+ 의의 : 특별 할인가가 적용되는 날 대용량 트래픽이 발생한다는 전제를 둠

> 성능 부하 조건
  + 5분간 3명씩 접속
  + 10분간 5명씩 접속
  + 15분간 10명씩 접속
  + 20분간 20명씩 접속 (피크로 예상)
  + 15분간 10명씩 접속
  + 10분간 5명씩 접속
  + 5분간 3명씩 접속
    + 해당 시퀀스의 응답 속도가 95%가 100ms 안에 응답되도록 확인이 되는지 체크

* k6 스크립트 적용 코드
<pre>
<code>
import http from 'k6/http';
import {check, sleep} from 'k6';
import {commonData} from "../common.js";

//k6 옵션 설정
export const options = {
    stages: [
        {duration :'5m', target : 3},
        {duration :'10m', target : 5},
        {duration :'15m', target : 10},
        {duration :'20m', target : 20},
        {duration :'15m', target : 10},
        {duration :'10m', target : 5},
        {duration :'5m', target : 3},
    ],
    thresholds: {
        http_req_duration : ['p(95) < 100'] //95%가 100ms 안에 응답되도록 해보기
    }
}
export default function (){
   //할인 적용이 들어가는 목록을 가져오는 api
   const res = http.get("http://host.docker.internal:8181/api/product/list/blackfriday");
    check(res, {
        'is status 200': (r) => r.status === 200,
    });
}
</code>
</pre>

* k6 실행

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/92ad46ea-1a83-420d-a004-7ccdff16e7df)


+ grafana k6 시각화 모니터링
  + 왼쪽사진(http_req_duration,요청의 총시간), 오른쪽사진(vus, 가상의 사용자)

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/a7babb08-2099-4213-9eea-5384ac5c2b0e)


* k6 Docker status 

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/ef251d2a-9937-4dde-b8fa-25eee8e0b874)


* k6 결과화면

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/115c8329-858d-4f1e-93b9-75d6861dc744)

* 기본적으로 vue가 최대 40~50 명이 지속적으로 접속하는 상황이 만들어지면 http_req_duration에서 p(95) 부분을 100ms로 유지하기가 어려웠습니다. 
* 20명까지는 그나마 100ms 를 유지할 수 있는 것으로 보입니다. 다만 성능 테스트 와중에 잠시 네트워크가 끊기는 바람에 p(95)가 잠시 157ms 까지 지연되는 상황이 발생하여 100ms 유지에 실패했다는 결과를 받았습니다.