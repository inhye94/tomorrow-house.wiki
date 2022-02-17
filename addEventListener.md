## 🥕 내 방법
1. 하나의 핸들러 생성
2. 핸들러에 함수들 와르르 넣기
3. 요소와 핸들러를 addEventListener로 연결

## 🎃 강사님 방법
1. `기능별로 분리`하여 여러개의 핸들러 생성
2. addEventListener를 여러번 사용해서 요소에 여러개의 핸들러를 연결

핸들러가 덮이는거 아니야?? 
- 하나의 이벤트 유형에 다수의 핸들러를 부착할 수 있고
- 익명 함수, 반복문 내의 정의에서도 마찬가지다

[MDN addEventListener](https://developer.mozilla.org/ko/docs/Web/API/EventTarget/addEventListener)