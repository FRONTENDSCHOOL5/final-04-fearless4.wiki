# TravelUs 리팩토링
## 리팩토링의 목표
* API 요청 및 응답 처리 코드의 재사용성 및 유지 보수를 위한 모듈화 (axiosInstnace 사용)
* 서버 데이터 관리 및 중복 코드의 최소화를 위한 React Query 사용
* Lighthouse 검사를 통한 성능 개선 확인
## 담당 페이지
1. 게시글 작성 페이지
2. 게시글 수정 페이지
3. 게시글 상세 페이지
### 1. 게시글 작성 페이지
게시글 작성 라우터 주소 변경
### 1-1. 게시글 작성 페이지 Lighthouse
|                                리팩토링 전                        | 리팩토링 후|                                                        
| :-------------------------------------------------------------------------------------------------------------------: | :------: |
|![WritePost(전)](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/assets/113353436/d358c0ff-6b7a-4fce-9fa3-5e54732a743a)| ![WritePost(후)](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/assets/113353436/d358c0ff-6b7a-4fce-9fa3-5e54732a743a) | 
### 2. 게시글 수정 페이지
### 2-1. 게시글 수정 페이지 Lighthouse
### 3. 게시글 상세 페이지
### 3-1. 게시글 상세 페이지 Lighthouse