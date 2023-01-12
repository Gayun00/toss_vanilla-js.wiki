### window.history 
 history 객체의 참조를 반환한다. 현재 브라우저의 세션 히스토리, 즉 현재 탭/프레임에서 방문한 페이지 내역을 조작할 수 있는 인터페이스를 제공해준다. (출처: [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/history))

<br>

### pushState(state object, title, URL)

state object: pushState 를 통해 새로 생성되는 history 엔트리와 관련된 객체
title: ''를 담으면 된다; 현재 사파리를 제외한 모든 브라우저에서 무시되는 파라미터
URL (optional): history에 담길 새로운 URL이자, 브라우저 주소창에 입력되는 path. 현재 웹 페이지와 같은 origin을 가진 절대경로를 입력하거나, 상대경로를 입력해야 한다.


```
// pushState 이벤트 사용 예시
let stateObj = {
    foo: "bar",
}
history.pushState(stateObj, "", "bar.html");
```
<br>

### popstate 이벤트
브라우저에서 history 엔트리에 변경사항이 생길 때 호출되는 이벤트

단, history.pushState() 또는 history.replaceState()는 popstate 이벤트를 발생시키지 않는다. 브라우저의 뒤로가기 버튼이나 history.back() 호출 등을 통해서만 발생된다. (출처: [MDN](https://developer.mozilla.org/ko/docs/Web/API/Window/popstate_event))