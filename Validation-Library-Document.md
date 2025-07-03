> 작성자 : 임성준

---

# Spring Boot Validation

## 개념

- 데이터 유효성 검증(Validation) 은 클라이언트가 전달한 요청 값이 서버에서 기대한 조건을 만족하는지 확인하는 절차입니다.

- Spring Boot에서는 javax.validation(JSR-380), Hibernate Validator를 이용해 간편하게 검증 가능합니다.

## 사용하는 어노테이션

- 주로 javax.validation.constraints 패키지의 어노테이션을 사용합니다.

|     어노테이션      | 설명                                 |
| :-----------------: | :----------------------------------- |
|      @NotNull       | 값이 null이 아니어야 함              |
|      @NotBlank      | 문자열이 null, "", " "가 아니어야 함 |
|  @Size(min=, max=)  | 문자열/컬렉션 크기 제한              |
|       @Email        | 이메일 형식 검증                     |
| @Pattern(regexp="") | 정규표현식 검증                      |
|     @Min, @Max      | 최소/최대값 검증                     |

## 적용 방법

### DTO에 적용

```java
public class UserRequestDto {
@NotBlank(message = "이름은 필수 입력입니다.")
private String name;

    @Email(message = "올바른 이메일 형식이 아닙니다.")
    private String email;

}
```

### Controller에서 사용

```java
@PostMapping("/user")
public ResponseEntity<String> createUser(@Valid @RequestBody UserRequestDto requestDto) {
// 유효성 검증 통과 시 처리
return ResponseEntity.ok("유저 생성 완료");
}
```

- `@Valid` 또는 `@Validated` 어노테이션을 반드시 붙여야 검증이 수행됩니다.
