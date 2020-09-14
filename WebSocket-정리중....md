WebSocket은 사용자의 브라우저와 서버 사이의 동적인 양방향 연결 채널을 구성하는 HTML5 프로토콜이다. 
WebSocket API를 통해 서버로 메시지를 보내고 요청 없이 응답을 받아오는 것이 가능하다.

HTTP는 클라이언트에 의해 초기화되기 때문에 서버가 변경사항을 클라이언트에게 알릴 수 있는 방법이 없지만 WebSocket의 연결은 HTTP 통신과는 다르게 클라언트가 특정 주기를 가지고 Polling하지 않아도 변경된 사항을 시기 적절하게 전달할 수 있는 지속적이고 완전한 양방향 연결 스트림을 만들어 주는 기술이다.


![websocket](https://www.netiq.com/documentation/access-manager-45/admin/graphics/client_ag_websoc_comm.png)

# Spring Websocket 문서 
- https://docs.spring.io/spring/docs/4.2.4.RELEASE/spring-framework-reference/html/websocket.html

# Spring Websocket CORS 
https://docs.spring.io/spring/docs/4.2.4.RELEASE/spring-framework-reference/html/websocket.html#websocket-server-allowed-origins

# 참고자료
- https://supawer0728.github.io/2018/03/30/spring-websocket/
- http://jmesnil.net/stomp-websocket/doc/#connection
- https://velog.io/@tlatldms/Spring-Boot-STOMP-JWT-Socket-%EC%9D%B8%EC%A6%9D%ED%95%98%EA%B8%B0
- https://docs.spring.io/spring-integration/archive/1.0.0.M6/reference/html/ch02s05.html
- https://github.com/lahsivjar/react-stomp/blob/master/API.md