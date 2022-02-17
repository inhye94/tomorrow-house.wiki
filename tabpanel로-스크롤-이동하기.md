## 🥲 이 위키를 작성한 이유
- 작업 위치: product-tab에 스크롤 이벤트 구현
- 작업 내용: tab 클릭하면 tabpanel로 스크롤이 사라락 이동
- 필요한 요소: tabpanel의 위치

나는 offsetTop과 scrollTo를 사용했지만 강사님은 다른 방법을 이용했다.  
모야모야 내가 또 놓친게 있나보다 하면서 찾아보니 정말로 뭔가를 놓치고 있었다.


## 🎯 요소의 위치 구하기
### 1. element.offsetTop
- `parentNode`를 기준으로, 요소의 Y축 위치를 반환
- 절대위치가 아니므로 사용에 주의를 기울여야한다.

[MDN offsetTop](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/offsetTop)

### 2. element.getBoundingClientRect().top
- `viewport`를 기준으로 요소의 좌표 객체를 반환

[MDN getBoundingClientRect](https://developer.mozilla.org/ko/docs/Web/API/Element/getBoundingClientRect)

## 🎢 스크롤 이동
### 1. scrollTo
- ~로 이동
- 지정한 위치로 스크롤한다.

### 2. scrollBy
- ~만큼 이동
- 지정한 크기만큼 스크롤을 이동한다.
- element.getBoundingClientRect().top와 함께 사용하면, 뷰포트를 기준으로 상대적인 거리만큼 스크롤 할 수 있다.
