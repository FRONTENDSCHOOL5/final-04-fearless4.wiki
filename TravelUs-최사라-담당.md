## 리팩토링/기능 추가의 목표
- 중복된 코드 개선 
- 성능 개선
- React Query 로 코드 변경
- axiosInstance 사용
- UI 개선
- 웹 접근성을 고려한 시맨틱 코드로 변경
- 일부 피드백 받은 기능 추가 

## 담당 페이지
1. 상품 등록/수정 페이지<br>
2. 상품 정렬 페이지

### 1. 상품 등록/수정 페이지 
1-1. 분리되어있던 상품 등록/수정 페이지 한 페이지로 통합
- selectedProduct가 있을 경우 수정 페이지로 이동하고, 없을 경우 등록 페이지로 이동하게 함으로써 중복된 코드 개선 
```jsx
if (selectedProduct) {
				editProduct(selectedProduct.id, productData);
			} else {
				registrationProduct(productData);
			}
``` 
### 2. 상품 정렬 페이지
1-1 상품 정렬[사용자 프로필] 페이지 Lighthouse</h3>

리팩토링 전 | 리팩토링 후
-- | --
  |  

<!--EndFragment-->
</body>
</html>