## 👽 헤맨 부분
- .score-details 레이아웃
  - .score-stats-list의 크기
  - .score-stats-list 가운데 정렬

## 💯 해결
- .score-stats-list의 크기
  - **.score-stats-list**
  - `display: inline-block` 지정
- .score-stats-list 가운데 정렬
  - **.score-details**
  - `text-aline: center` 지정

```SCSS
.score-details {
  text-align: center;

  .score-stats-list {
      display: inline-block;
  }
}