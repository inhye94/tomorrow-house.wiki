## 👽 헤맨 부분
- .button-wrapper의 배경
- .button-wrapper의 그라데이션

## 💯 해결
- .button-wrapper의 배경
  - [ ] padding-bottom 설정
  - [ ] background-color 설정
- .button-wrapper의 그라데이션
  - [ ] .button-wrapper::before 스타일 구현
  - [ ] background: linear-gradient 사용


```CSS
.button-wrapper {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    padding-bottom: 20px;
    background-color: $white;

    &::before {
      position: absolute;
      bottom: 55px + 20px;
      left: 0;
      display: block;
      width: 100%;
      height: 64px;
      background: linear-gradient(to top, $white 0%, transparent 100%);
      content: '';
    }

    button {
      width: 100%;
    }
  }

```
