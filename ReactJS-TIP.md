# Redux 사용 시에 주의 사항
Redux는 Reducer 에서 제공하는 객체를 절대로 변경하지 않는다고 가정합니다. 매번 새 상태 개체를 반환해야합니다. 
- https://github.com/reduxjs/redux/issues/585
- https://redux.js.org/troubleshooting


# axios method 방식을 사용 시에 객체 매핑 방법이 다릅니다.
- https://firework-ham.tistory.com/74?category=868007?category=868007