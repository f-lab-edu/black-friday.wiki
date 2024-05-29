## 이커머스 결제 시스템 Mocks server 구축

### Mocks server란
+ 목(Mocks) 서버란 실제 서버처럼 HTTP나 HTTPS 요청과 응답을 주고 받을 수 있는 가짜 서버를 말합니다.
  + 다양한 요청에 특정한 반응을 반환하도록 구성할 수 있습니다.
  + 프록시를 기록하고 선택적으로 요청과 응답을 수정할 수 있습니다.
  + 목서버가 예상되는 요청을 받았을땐 이미 작성된 특정 반응을 반환하고 예상되지 않는 요청인 경우 404를 리턴합니다.

### Mocks server를 구축하려는 이유
+ 이커머스에서 결제 부분은 필수적인 부분에 해당합니다. 
  + 결제 시스템 API 종류에는 `토스 페이`,`네이버 페이`, `카카오 페이` , `페이코 페이` 등이 있습니다.
+ 실제 결제 서비스를 연동하여 개발하는 것과 API를 연동하기위한 준비 단계가 많이 필요한 부분들이 있습니다.
  + 프로젝트의 목적은 대용량 트래픽에서의 결제 서비스 성능을 확인하려는 것이기 떄문에 실제 연동에 비중을 두지 않고 가짜 서버를 구축하기로 하였습니다.


### Mocks server 종류

+ json-server
  + 짧은 시간에 REST API 를 구축해주는 라이브러리입니다.
  + npm을 이용하여 json-server를 구축할 수 있습니다.
<pre>
<code>
npm i -g json-server // json-server 라이브러리를 설치
</code>
</pre>

* db.json이라는 json 파일을 생성하였다고 해보겠습니다.
<pre>
<code>
{
  "data": [
      {
          "id": 1,
          "title": "테스트"
      }
  ]
}
</code>
</pre>

* json-server를 실행해보자
<pre>
<code>
json-server --watch db.json --port 3001
</code>
</pre>