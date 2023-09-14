# TravelUs 리팩토링

## 리팩토링의 목표

- 기존 페이지 렌더링 속도 최적화 (Image Compression 라이브러리 사용)
- 서버 데이터 관리 용이 및 중복 요청 최소화, 코드 단순화 (React Query 사용)
- 기존 API 관련 코드 중복 최소화 (재사용 목적인 axiosInstance 를 만들어 로직 단순화)
- Lighthouse 검사에 따른 지표 향상
- 웹 표준 준수 (접근성 및 SEO 향상)

## 담당 페이지

1. 사용자 프로필 및 프로필 편집 페이지
2. 팔로우 페이지

### 1. 사용자 프로필 및 편집

1. 사용자 프로필 라우터 주소 변경
- [사용자 프로필 라우터 관련 이슈 모음](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/issues/106)
    - 사용자 프로필 useParams로 이동 변경
        - 기존의 이전 페이지에서 데이터를 받아오는게 아닌 현재 페이지에서 렌더링하기 위함
        
1. 사용자 프로필 통합 및 페이지 렌더링 향상, 사용자 UI/UX 개선
- [사용자 프로필 관련 이슈 모음](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/issues/119)

1. 사용자 프로필 편집의 프로필 이미지 압축
- 기존 imageValidation (이미지 유효성 검사) 에 `browser-image-compression` 라이브러리 적용
    1. [이미지 압축 라이브러리 도입](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/pull/134/commits/078d873c33b2d5f5647020aeb80c3d2db5c3b219)
    2. [API 로직 imgInstance로 코드 단순화](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/pull/134/commits/2fea53cc10ee3627f979b8790ae91950d1ed9cc9)
    3. [이미지 압축 크기 입력 받고 사용](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/pull/134/commits/8c3eb527367ae489d01717ea96e3f1607f52dfb8)

### 1-1 사용자 프로필 페이지 Lighthouse
|                                리팩토링 전                        | 리팩토링 후|                                                        
| :-------------------------------------------------------------------------------------------------------------------: | :------: |
|![프로필 리팩토링 전](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/assets/108723143/0af0dc7d-c0b5-4854-bc5f-c08774110c17)|![프로필 리팩토링 이후](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/assets/108723143/00951952-8f7e-461d-8a00-06a075dc4c4c)| 

### 2. 팔로우 페이지

- [팔로우 관련 이슈 모음](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/issues/115)
    1. 팔로우 및 팔로잉 페이지의 중복 컴포넌트 통합
    2. 팔로우 페이지 useParams로 이동 변경
        - 기존의 이전 페이지에서 데이터를 받아오는게 아닌 현재 페이지에서 렌더링하기 위함
    3. 팔로우 페이지 렌더링 속도 향상
- [팔로우 페이지 무한 스크롤 적용](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/commit/cbdc429c827ae56e9809c1bec7c0212c7980f92f)
    

### 2-1 팔로우 페이지 Lighthouse

|                                리팩토링 전                        | 리팩토링 후|                                                        
| :-------------------------------------------------------------------------------------------------------------------: | :------: |
|![팔로우 리팩토링 이전](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/assets/108723143/ff5a8fbb-a872-46a9-aaa1-f789788fa678)|![팔로우 리팩토링 이후](https://github.com/FRONTENDSCHOOL5/final-04-fearless4/assets/108723143/a62541f0-e0b7-49db-b410-acda494715a9)| 