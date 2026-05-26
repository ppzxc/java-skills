---
name: spring
description: >
  Use when writing, testing, or reviewing Spring Boot 4 code — controllers,
  services, repositories, security configuration, Spring test annotations
  (@WebMvcTest, @DataJpaTest, @SpringBootTest), ProblemDetail error handling,
  API versioning, or any Spring Framework 7 / Jakarta EE 11 patterns. — /java:spring, "spring coding", "스프링 코딩", "스프링 부트 개발", "스프링 테스트"
user-invocable: true
version: 0.0.10
---

# java:spring

## Trigger
- Spring @Service (트랜잭션/DI), @RestController, @Repository, @Component 파일 작성
- Spring 테스트 어노테이션 사용 (@WebMvcTest, @DataJpaTest, @SpringBootTest)
- ProblemDetail 에러 처리
- Spring Security 설정
- Spring Data JPA
- 순수 도메인 Service (비즈니스 로직만, 인프라 의존 없음) → java:coder

### 경계 예시 — `java:spring` vs `java:coder`

| 작업 | 스킬 |
|------|------|
| `@Service class OrderServiceImpl` — Spring DI/트랜잭션 포함 | `java:spring` |
| `@RestController class OrderController` — Spring MVC | `java:spring` |
| `@Repository class JpaOrderRepository` — Spring Data JPA | `java:spring` |
| `record CreateOrderRequest(...)` — 순수 DTO 정의 | `java:coder` |
| `interface OrderRepository` — 도메인 인터페이스 | `java:coder` |
| `class OrderNotFoundException` — 도메인 예외 | `java:coder` |

## Decision Tree

### 어떤 레이어 코드를 작성하는가?

```
레이어 선택:
│
├─ HTTP 요청/응답 처리 → @RestController
│   → @RequestMapping("/api/v1/resource")
│   → 비즈니스 로직 금지 (Service로 위임)
│   → @Valid 입력 검증
│   → 201 Created + Location 헤더 (생성 시)
│
├─ 비즈니스 로직 조율 → @Service
│   → 생성자 주입만
│   → @Transactional(readOnly = true) 클래스 기본값
│   → 쓰기 메서드: @Transactional(readOnly = false) 명시적 override 필수
│   ⚠️ readOnly=true 주의: Hibernate flush 모드 MANUAL → dirty checking 비활성화
│       → 변경 감지 저장 안 됨, 명시적 save 또는 @Transactional 쓰기 override 필수
│   ⚠️ 쓰기/읽기 메서드 혼재 시 클래스 레벨 @Transactional(readOnly=true) 적용 금지
│
├─ 데이터 접근 → @Repository + JpaRepository
│   → 커스텀 쿼리는 @Query 또는 QueryDSL
│   → N+1 주의 (Fetch Join, EntityGraph)
│
├─ 외부 HTTP 클라이언트 (동기/명령형) → RestClient (Spring 6.1+)
│   → Timeout 설정 필수
│   → Circuit Breaker 필수 (Resilience4j — Spring Cloud CircuitBreaker 인터페이스)
│   → Fallback 구현 필수 (Circuit Breaker 적용 시)
│   → Retry: 멱등성 확인 후 exponential backoff
│
└─ 외부 HTTP 클라이언트 (reactive) → WebClient
    → Reactor Netty 기반, non-blocking
    → 동기 환경에서는 RestClient 사용
```

### 에러 응답을 만들어야 한다면?

```
에러 처리 흐름 — 비즈니스 실패 vs 시스템 예외를 구분한다:
│
├─ 비즈니스 실패 (예측 가능한 도메인 규칙 위반)
│   → 도메인 레이어에서 Sealed Result 반환 (java:coder 참조)
│   → Controller에서 switch 패턴 매칭으로 ProblemDetail 변환:
│       return switch (service.placeOrder(cmd)) {
│           case Success(var order) -> ResponseEntity.ok(order);
│           case Failure(var reason, var code) ->
│               ResponseEntity.unprocessableEntity()
│                   .body(ProblemDetail.forStatusAndDetail(
│                       HttpStatusCode.valueOf(422), reason));
│       };
│   → @RestControllerAdvice에 비즈니스 실패 핸들러 추가 금지
│
├─ 시스템/인프라 예외 (DB 장애, 외부 API 오류 등)
│   → RuntimeException 계열 throw
│   → @RestControllerAdvice에서 일괄 처리:
│       ProblemDetail.forStatusAndDetail(HttpStatusCode, message)
│       problem.setTitle(), setType() 설정
│
└─ 검증 오류 (@Valid 실패)
    → MethodArgumentNotValidException 처리
    → errors 필드에 field→message 맵 추가
```

### 테스트를 작성한다면?

```
무엇을 테스트하는가?
│
├─ Controller (HTTP 레이어만)
│   → @WebMvcTest(MyController.class)
│   → @MockitoBean으로 Application Service 교체 (Spring Boot 4+)
│       Application Service = 비즈니스 로직 조율자 (@Service 어노테이션)
│       ※ Value Object, Entity, Domain Service는 Mock 금지 (java:tester 참조)
│   → MockMvc로 요청/응답 검증
│
├─ Repository (DB 쿼리)
│   → @DataJpaTest
│   → H2 인메모리 또는 @Testcontainers
│   → 실제 쿼리 실행 검증
│
└─ 전체 스택 통합
    → @SpringBootTest(webEnvironment = RANDOM_PORT)
    → @Testcontainers + PostgreSQL 컨테이너
    → RestAssured 또는 TestRestTemplate
```

### `@Mock` vs `@MockitoBean`?

```
스프링 컨텍스트가 필요한가?
│
├─ 필요 없음 (단위 테스트)
│   → @Mock (Mockito)
│   → @ExtendWith(MockitoExtension.class)
│
└─ 필요 (슬라이스/통합 테스트)
    → @MockitoBean (Spring Boot 4+, 구: @MockBean Deprecated)
    → @WebMvcTest, @DataJpaTest 안에서 사용
    → 테스트 전략/Mock 상세 사용법 → java:tester
```

NOTE: 테스트 전략(단위/통합 비율, TDD 사이클, Mock 범위 결정)은 → java:tester
      Spring 테스트 어노테이션 사용법(@WebMvcTest, @DataJpaTest, @SpringBootTest)은 이 스킬에서 제공

### JPA 관계에서 N+1이 발생한다면?

```
해결 전략:
│
├─ 단건 조회 (X-to-One 또는 단일 엔티티)
│   → Fetch Join:
│       @Query("SELECT o FROM Order o JOIN FETCH o.customer WHERE o.id = :id")
│
├─ 컬렉션(X-to-Many) 조회 — 페이징 없음
│   → @EntityGraph(attributePaths = {"lines"})
│   → 주의: Pageable과 함께 사용 금지 (아래 참조)
│
├─ 컬렉션(X-to-Many) + 페이징 (Pageable)
│   → ⚠️ Fetch Join/@EntityGraph 금지
│       이유: DB 단 페이징 불가 → 전체 데이터 메모리 로드 → OOM 위험
│       Hibernate 경고: "HHH90003004: applying in memory!"
│   → 해결: @BatchSize 또는 hibernate.default_batch_fetch_size 설정
│       @BatchSize(size = 100) on collection field
│       또는 application.yml: spring.jpa.properties.hibernate.default_batch_fetch_size=100
│
└─ 복잡한 조회 → QueryDSL + Projection DTO
    → record로 Projection 정의
    → 컬렉션 페이징 시에도 안전 (DB 단 페이징 동작)
```

### Spring Framework 7 / Spring Boot 4 주요 패턴 및 주의사항

```
SF 7 / SB 4 기준 추가 패턴:
│
├─ Null 안전성 → JSpecify 어노테이션 사용
│   → @Nullable, @NonNull (org.jspecify.annotations)
│   → 메서드 반환값, 파라미터에 명시 → AI/컴파일러 null 분석 향상
│
├─ 선언형 HTTP 클라이언트 → @HttpExchange
│   → interface에 @HttpExchange, @GetExchange, @PostExchange 등 선언
│   → HttpServiceProxyFactory로 구현체 생성 (RestClient 기반)
│   → WebClient 기반도 지원 (reactive 환경)
│
├─ JPA OSIV 경고
│   → Spring Boot 기본값: spring.jpa.open-in-view=true (성능 함정)
│   → Lazy 로딩이 View 레이어까지 열려 예측 불가능한 쿼리 발생
│   → 권장: spring.jpa.open-in-view=false (Service 레이어에서 모든 로딩 완료)
│
└─ @Transactional Self-Invocation 경고
    → 같은 클래스 내부에서 @Transactional 메서드 호출 시 AOP 미작동
    → this.writeMethod() 형태는 트랜잭션 미적용
    → 해결: 별도 @Service Bean으로 분리 또는 self-injection
```

## Quick Rules

DO:
- 생성자 주입만 (필드 주입 금지)
- `@Transactional(readOnly = true)` 클래스 기본값
- 에러 응답 → ProblemDetail (RFC 9457)
- Controller → `@Valid` 입력 검증
- Controller 테스트 → `@WebMvcTest`
- Repository 테스트 → `@DataJpaTest`
- 리소스 생성 응답 → `201 Created + Location 헤더` (비동기: 202, 즉시 미생성: 200)

DON'T:
- `@Autowired` 필드 주입
- Controller에 비즈니스 로직
- Repository 단순 조회 메서드에 `@Transactional` (단, `@Modifying` 벌크 쓰기/삭제 메서드는 `@Transactional` 필수)
- 스프링 컨텍스트 없는 단위 테스트에서 @MockitoBean 사용 (이때는 @Mock 써야 함)
- 연관 엔티티 EAGER 로딩 기본값

## Delegation

| 상황 | 위임 스킬 |
|------|----------|
| 순수 Java 코드 작성 | `java:coder` |
| 테스트 전략/TDD | `java:tester` |
| 코드 리뷰 | `java:reviewer` |

## References
- `references/spring-boot4-rules.md` — Controller, Service, Repository, 에러 처리, 테스트, 설정, Observability
