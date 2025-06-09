> ### [참고자료](https://medium.com/@nadinCodeHat/rest-api-naming-conventions-and-best-practices-1c4e781eb6a5)

## 1. 자원은 명사로 표현
- URI에는 동작(동사)을 포함하지 않고, 순수하게 자원을 나타내는 명사를 사용  
- **잘못된 예**  
  ```text
  POST /createUser
  GET  /getAllItems
  ```
- **올바른 예**  
  ```text
  POST /store/users
  GET  /store/items
  ```

## 2. 복수형 명사 사용
- 컬렉션 리소스는 복수형으로 표기  
- 싱글턴 리소스(주소 등)는 복수형 컬렉션 하위로 표현  
- **예시**  
  ```text
  # 컬렉션
  GET    /store/items
  GET    /store/items/{item-id}

  # 하위 리소스
  GET    /store/employees/{emp-id}/address
  ```

## 3. 하이픈(`-`) 사용으로 가독성 향상
- 언더스코어(`_`) 대신 하이픈을 쓰면 읽기 쉬움  
- **예시**  
  ```text
  GET /store/vendor-management/{vendor-id}
  GET /store/item-management/{item-id}/product-type
  ```

## 4. 계층 구조는 슬래시(`/`)로 구분, 끝에 슬래시 금지
- 리소스 간 상하위 관계를 명확히 표현  
- URI 끝에는 **슬래시**를 붙이지 않음  
- **올바른 예**  
  ```text
  GET /store/items
  GET /store/items/{item-id}
  ```
- **잘못된 예**  
  ```text
  GET /store/items/
  ```

## 5. 파일 확장자 제거
- `.json`, `.xml` 등 확장자는 URI에서 생략  
- **예시**  
  ```text
  GET /store/items
  GET /store/products
  ```

---

## 6. API 버전 관리
- 하위 호환성을 위해 URI 경로에 버전을 포함  
- **예시**  
  ```text
  GET /v1/store/items/{item-id}
  GET /v2/store/employees/{emp-id}/address
  ```

## 7. 쿼리 파라미터로 필터링·정렬·페이징 처리
- 별도 엔드포인트 생성 없이, 컬렉션 리소스에 파라미터 추가  
- **예시**  
  ```text
  # 그룹별 필터
  GET /store/items?group=124

  # 다중 필터
  GET /store/employees?department=IT&region=USA

  # 페이징 예시
  GET /store/items?page=2&size=50
  ```

## 8. HTTP 메서드와 URI 매핑

| HTTP 메서드 | 동작                 | URI 예시                |
| ----------- | -------------------- | ----------------------- |
| GET         | 리소스 조회          | GET    /employees/8345  |
| POST        | 리소스 생성          | POST   /employees       |
| PUT         | 리소스 전체 업데이트 | PUT    /employees/8345  |
| PATCH       | 리소스 부분 업데이트 | PATCH  /employees/8345  |
| DELETE      | 리소스 삭제          | DELETE /employees/8345  |
