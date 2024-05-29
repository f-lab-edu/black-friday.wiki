# RESTful API를 꼭 사용해야하는가?

## RESTful 이란?
+ HTTP를 이용하여 서버와 통신하는 규칙
  + HTTP Method 등으로 규칙이 이미 존재
    + `POST`, `GET`, `PATCH`, `DELETE`, `PUT` 등
+ URI 와 HTTP Method를 조합하여 자원에 대한 접근과 어떤 동작을 하는지를 알려주기 쉽게 정의한 규칙


## RESTful 장점
+ HTTP Method랑 URI로 무슨 동작인지가 명확함
  + 개발자가 메소드에서 처리해줘야할 작업이 명확해짐
  + 오류의 여지가 적어진다.
  + FE 입장에서 URI와 HTTP Method를 보고 어떤 동작인지 추론하기가 쉽다

## RESTful을 이용하여 개발하려고 하는 이유
평상시 백엔드를 개발할때 `GET`과 `POST` 만을 이용하여 개발을 했었습니다.

그래서 이번 프로젝트를 진행할때는 FE와의 협업에 도움이 될 수 있는 방식을 사용하고자 하여 `RESTful` 규칙을 적용하기로 하였습니다.