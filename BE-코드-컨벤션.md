# 코드 컨벤션

## 기본 코드 스타일
- `우테코`

## 롬복
- `@Getter`
- `@Builder`
- `@EqualsAndHashCode`
- `@NoArgsConstructor`
- `@RequiredArgsConstructor`

## 구체적인 코드 컨벤션

### 클래스
- 클래스 첫 줄 개행

### 엔티티
- 엔티티 객체 필드 간 개행
- 개행 알잘딱깔센

### DTO와 VO
- DTO는 `record`
- VO는 `class`

### 메서드 파라미터 줄 분리

```java
public boolean sendMail(
    String fromEmail,
    String toEmail,
    String subject,
    String content
) {
  ...
}
```

### enum 클래스
```java
@Getter
@RequiredArgsConstructor
public enum OrderStatus { // enum은 첫 줄 공백 x
    INIT("주문생성"),
    CANCELED("주문취소"),
    PAYMENT_COMPLETED("결제완료"),
    PAYMENT_FAILED("결제실패"),
    RECEIVED("주문접수"),
    COMPLETED("처리완료"), // 마지막 값에 콤마 포함 세미콜론은 줄 분리
    ;

    private final String text;
}
```

### 클래스 구성 순서
1. 상수
2. 멤버 변수(필드)
3. 생성자
4. 정적 팩토리 메서드
5. 일반 메서드
6. getter
7. equals & hashcode

### 애플리케이션 메서드 순서
1. Read
2. Create
3. Update
4. Delete

### 어노테이션 순서
중요도 높을수록 클래스에 가깝게

```java
@RequiredArgsConstructor
@Transactional(readOnly = true)
@Service
public class ProductService {
  ...
}

@DisplayName("테스트 이름")
@Test
public class ProductTest {
  ...
}
```

### `@Transactional`
- 클래스 레벨에 `@Transactional(readOnly = true)` 명시
- 메서드 레벨에 `@Transactional` 명시

### 테스트 

- 메서드 네이밍
  - `@DisplayName`에 구체적으로 작성
  - 메서드 이름은 호출하는 메서드로 (중복될 경우 뒤에 숫자 추가해서 구분)

- 테스트 어노테이션 순서
  - `@DisplayName`
  - `@ParameterizedTest`
  - `@Value`
  - `@Test`

- given-when-then 주석 대신 개행 사용

### 테스트 방식
- Controller: 추후 작성
- Service: 추후 작성
- Repository
  - query creation으로 작성된 부분은 테스트 X
  - JPQL 작성한 부분만 테스트
- Domain: 추후 작성