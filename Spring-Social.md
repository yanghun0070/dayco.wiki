# Spring Social 

## SPA (Single Page Application) 시에 어케 구축을 진행했는 지 관련해서 정리

### Server Side 

#### Social Application 등록

##### Google 
https://console.cloud.google.com/apis/credentials?project=dayco-webservice&folder=&organizationId=
OAuth 클라이언트 ID 만들기 
- 애플리케이션 유형
- 서비스명
- 승인된 리다이렉트 유형
-> http://localhost:9999/oauth2/callback/google 
- 등록 후에 Client ID, Client Secret 생성됬는 지 확인

##### Naver
https://developers.naver.com/apps/#/myapps/elrIWmnYK5P7xTfVii_X/config
'애플리케이션 등록' 버튼 클릭
- 애플리케이션 이름
- 사용 API
- 네이버아이디로로그인 Callback URL
->  http://localhost:9999/oauth2/callback/naver
- 등록 후에 Client ID, Client Secret 생성됬는 지 확인


##### Github 
https://github.com/settings/developers
'New OAuth App' 버튼 클릭
- Application name
- Homepage URL
- Authorization callback URL
->  http://localhost:9999/oauth2/callback/github
- 등록 후에 Client ID, Client Secret 생성됬는 지 확인

#### Spring Gradle 라이브러리 추가

```
dependencies {
compile group: 'org.springframework.boot', name: 'spring-boot-starter-oauth2-client', version: '2.2.6.RELEASE'
}
```

#### Client Side