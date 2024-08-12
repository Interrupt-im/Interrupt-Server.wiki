HTTP API 의 URI 매핑 규칙은 다음과 같다.
- uri resource는 복수로 표기한다.
- HTTP Method 규칙
  - 조회: `GET`
  - 생성: `POST`
  - 수정: `PUT`
    - 수정하고자 하는 도메인의 엔티티는 언제든 변경될 수 있으므로 엔티티 자체를 변경한다는 의미의 `PUT` 을 사용 한다.
  - 삭제: `DELETE`