# Redux 사용 시에 주의 사항
Redux는 Reducer 에서 제공하는 객체를 절대로 변경하지 않는다고 가정합니다. 매번 새 상태 개체를 반환해야합니다. 
https://github.com/rackt/react-redux/blob/d5bf492ee35ad1be8ffd5fa6be689cd74df3b41e/src/components/createConnect.js#L91
- https://github.com/reduxjs/redux/issues/585
- https://redux.js.org/troubleshooting