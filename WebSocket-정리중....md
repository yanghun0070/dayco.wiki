WebSocket은 사용자의 브라우저와 서버 사이의 동적인 양방향 연결 채널을 구성하는 HTML5 프로토콜이다. 
WebSocket API를 통해 서버로 메시지를 보내고 요청 없이 응답을 받아오는 것이 가능합니다.

HTTP는 클라이언트에 의해 초기화되기 때문에 서버가 변경사항을 클라이언트에게 알릴 수 있는 방법이 없지만 WebSocket의 연결은 HTTP 통신과는 다르게 클라언트가 특정 주기를 가지고 Polling하지 않아도 변경된 사항을 시기 적절하게 전달할 수 있는 지속적이고 완전한 양방향 연결 스트림을 만들어 주는 기술입니다.


![websocket](https://www.netiq.com/documentation/access-manager-45/admin/graphics/client_ag_websoc_comm.png)

# Spring Websocket 문서 
- https://docs.spring.io/spring/docs/4.2.4.RELEASE/spring-framework-reference/html/websocket.html

# Spring Websocket CORS 
- https://docs.spring.io/spring/docs/4.2.4.RELEASE/spring-framework-reference/html/websocket.html#websocket-server-allowed-origins

# Websocket handshake

당신이 웹 소켓 서버를 개발 중이라도, 클라이언트는 여전히 웹 소켓 핸드쉐이킹 과정을 시작합니다.
클라이언트는 아래와 같아 보이는 매우 표준적인 HTTP 요청을 보낼것입니다.(HTTP 버전은 반드시 1.1. 혹은 그 이상이어하며, 반드시 GET방식이어야합니다.)
```
GET /chat HTTP/1.1
Host: example.com:8000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```
이외에도 클라이언트는 여러 메세지나 서브프로토콜을 추가해 보낼 수도 있습니다. User-Agent, Referer, Cookie 와 같은 공통 헤더나, 인증 헤더도 말이죠. 
잘못된 값을 가지거나 형식이 잘못된 헤더의 경우, 서버는 "400 Bad Request" 응답을 보내 즉시 소켓을 종료시켜야 합니다.
 HTTP 응답 바디에 핸드셰이크에 실패한 이유가 명시되어 있지만, 브라우저 상에서 명시적으로 나타내진 않습니다. 
서버가 웹소켓의 버전 인식을 실패할 경우, 인식 가능한 버전을 명시해 Sec-WebSocket-Version 요청을 보내야 합니다. (최신 가이드 v13에서 설명되어 있습니다) 
이제, 가장 흥미로운 헤더인 Sec-WebSocket-Key을 살펴봅니다.

서버가 보내는 핸드쉐이크 응답
위와 같은 요청을 받으면 서버 역시도 HTTP 구조의 응답을 보내주어야 합니다. 자세한 내용은 아래와 같습니다.(각각의 헤더 끝에는 \r\n을 그리고 가장 마지막에는 한번 더 \r\n을 넣는걸 잊지 마세요.)
```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```
- https://developer.mozilla.org/ko/docs/WebSockets/Writing_WebSocket_servers
- https://tools.ietf.org/html/rfc6455

# 참고자료
- https://supawer0728.github.io/2018/03/30/spring-websocket/
- http://jmesnil.net/stomp-websocket/doc/#connection
- https://velog.io/@tlatldms/Spring-Boot-STOMP-JWT-Socket-%EC%9D%B8%EC%A6%9D%ED%95%98%EA%B8%B0
- https://docs.spring.io/spring-integration/archive/1.0.0.M6/reference/html/ch02s05.html
- https://github.com/lahsivjar/react-stomp/blob/master/API.md