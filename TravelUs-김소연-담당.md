## 리팩토링의 목표

- 성능 개선
- React Query 로 코드 변경
- axiosInstance 사용
- UI 개선
- 웹 접근성을 고려한 시맨틱 코드로 변경

## 담당 페이지

1. 홈피드 페이지
2. 검색 페이지

### 1. 홈 피드 페이지
* homefeed 페이지에 무한 스크롤 적용
   - useInfiniteQuery 훅과 react-intersection-observer 라이브러리를 이용한 무한스크롤 기능 
- 탑버튼 추가

### 1-1 홈피드 Lighthouse
|                                리팩토링 전                        | 리팩토링 후|                                                        
| :-------------------------------------------------------------------------------------------------------------------: | :------: |
|![homefeed(전)](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/assets/84113107/57d4f5fd-5c4a-4874-9421-8ee227db2a49)|![homefeed(후)](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/assets/84113107/8a52bf01-ef29-4e89-8dbc-f12423b88e99)
  | 

### 2. 검색 페이지

- 검색 더보기 기능
사용자 검색 결과는 10개씩 로드되고 더보기 버튼을 클릭시 10개씩 추가 로드되도록 변경

### 2-1 검색페이지 성능 측정


    