## 성능 테스트 상황설정
+ 상황 : 블랙 프라이데이날 주문 처리 테스트
+ api : /api/order
+ 의의 : 특별 할인가가 적용되는 날 대용량 트래픽이 발생한다는 전제를 둠


>성능 부하조건
+ 5분간 100명을 기준 주문
+ 8분간 300명을 기준 주문
+ 10분간 500명을 기준 주문
+ 8분간 300명을 기준 주문
+ 5분간 100명 주문
+ 총 응답되는 시간 조건
   + 평균 200ms, 95% 200ms로 나오도록 측정


* k6 스크립트
<pre>
<code>
import http from 'k6/http';
import {check, sleep} from 'k6';
import {commonData} from "../common.js";
import { randomIntBetween } from 'https://jslib.k6.io/k6-utils/1.2.0/index.js';

//k6 옵션 설정
// export const options = {
//     vus : 1,
//     duration : '1s',
// }
export const options = {
	stages: [
		{duration :'5m', target : 100},
		{duration :'8m', target : 300},
		{duration :'10m', target : 500},
		{duration :'8m', target : 300},
		{duration :'5m', target : 100},
		{duration :'2m', target : 0}
	],
	thresholds: {
		http_req_duration : ['avg < 200','p(95) < 200'] //95%가 100ms 안에 응답되도록 해보기
	}
}

//초기값 세팅
//로그인을 먼저 처리하여 token 값을 획득한다.
//그리고 상품 정보 10개를 가져온다.
export function setup() {
	// 2. setup code
	const url = commonData.process_url+'/api/member/login';
	let body =  JSON.stringify({ 'id': 'test', 'password': 'Test!234' });
	const params = {
		headers : {
			'Content-Type': 'application/json'
		}
	}
	const res = http.post(url,body,params);
	// console.log(res.headers.Authorization);
	// console.log(commonData.token);

	const res2 = http.get(commonData.process_url+"/api/product/list/v2/blackfriday?page=3");

	return {
		token : res.headers.Authorization,
		list : res2.json()
	};
}

//10개의 상품을 기준으로 랜덤을 통해 주문처리가 되도록 설정
export default function (data){
	let json = JSON.stringify(data);
	let obj = JSON.parse(json);

	commonData.token = obj.token;
	let products = obj.list;

	let num = randomIntBetween(0,9);
	let obj2 = products[num];
	console.log("product  : "+obj2);

	const url = commonData.process_url+'/api/order';
    const payload = JSON.stringify({
        pnum : obj2.pnum,
        itemList : [
            {
                "pitmIdx" : obj2.pitmIdx,
                "pcnt" : 1,
                "price" : obj2.price
            }
        ]
    });
    const params= {
        headers : {
            'Content-Type': 'application/json',
            Authorization : `Bearer ${commonData.token}`
        }
    }
    const res = http.post(url,payload,params);
    check(res, {
        'is status 200': (r) => r.status === 200,
    });
}

</code>
</pre>


* k6 결과

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/2d7450de-a9b5-4050-887b-b109738a0279)



* k6 grafana 모니터링 (응답 처리 시간)

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/18293c2f-71fe-4ace-bdaf-49b70da0daa3)


* k6 grafana 모니터링 (동시 사용자)

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/15b835d7-7c23-4890-9acb-f38dd000b296)


* k6 grafana docker 상태

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/89a88688-ea8a-4c94-9572-49441520a0dd)


### 결과 감상평
* 생각보다 500까지 주문 처리 요청을 할때도 이상 없이 잘돌아갔습니다..

### 번외편
* 생각보다 성능이 잘 안떨어져서 개수를 늘렸습니다.
<prev>
<code>
export const options = {
    stages: [
        {duration :'5m', target : 500},
        {duration :'10m', target : 1000},
        {duration :'15m', target : 3000},
        {duration :'20m', target : 5000},
        {duration :'15m', target : 3000},
        {duration :'10m', target : 1000},
        {duration :'5m', target : 500},
    ],
    thresholds: {
        http_req_duration : ['avg < 200','p(95) < 200'] //95%가 200ms 안에 응답되도록 해보기
    }
}
</code>
</prev>

* 결과

![image](https://github.com/f-lab-edu/black-friday/assets/67618667/20324638-05c0-459b-af0e-f62d9d165b6c)

* 실행 횟수는 610364 건중 69건 만이 타임아웃이 걸렸습니다.
* 95%가 200ms 안에 응답되도록 조건을 두었지만 실패하였습니다.