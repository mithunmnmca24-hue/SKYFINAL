# Topic | JUnit 4 | JUnit 5 (Jupiter)
--- | --- | ---
Package | `org.junit.*` | `org.junit.jupiter.*`
Annotations | `@Test`, `@Before`, `@After`, `@BeforeClass`, `@AfterClass` | `@Test`, `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`
Execution / Extensibility | Runners (`@RunWith`) and Rules (`@Rule`) | Extension model (`Extension`), `@ExtendWith`
Parameterized tests | `@RunWith(Parameterized.class)` | `@ParameterizedTest` with `@ValueSource`, `@MethodSource`, etc.
Assertions & Assumptions | `org.junit.Assert`, basic assertions | `org.junit.jupiter.api.Assertions` (`assertAll`, `assertThrows`, richer APIs)
Dynamic / Nested tests | No built-in support | `@Nested`, `DynamicTest`
Migration notes | Use `junit-vintage-engine` to run older tests on the JUnit Platform | Preferred for new tests; Spring Boot 3 includes JUnit Jupiter by default

# Test Files in Skyview Backend 

This document explains the test files in each backend service, along with the import statements and bean types used in the tests.

---

## 1. Common test patterns used across the project

Most test files follow one of these styles:

- Unit tests with Mockito: use `@ExtendWith(MockitoExtension.class)` and `@Mock`
- Spring MVC style tests: focus on controller behavior and `ResponseEntity`
- Spring Boot context tests: verify that the application loads successfully
- WebFlux / gateway tests: use reactive test helpers like `MockServerWebExchange`

### Common import groups

#### JUnit imports
These are used for test lifecycle and assertions:

- `org.junit.jupiter.api.Test` - marks a test method
- `org.junit.jupiter.api.BeforeEach` - runs setup before every test
- `org.junit.jupiter.api.extension.ExtendWith` - connects Mockito or Spring extensions
- `org.junit.jupiter.api.Assertions` - assertion methods like:
	- `assertEquals` - checks that two values are the same
	- `assertThrows` - checks that code throws the expected exception
	- `assertNull` - checks that a value is null

#### Mockito imports
These are used to isolate the unit under test:

- `@Mock` - creates fake dependencies
- `when(...)` - stubs method return values
- `verify(...)` - checks interactions with mocks
- `any()`, `eq(...)` - flexible argument matching
- `ArgumentCaptor` - captures values passed into a mock
- `mock(...)` - creates ad-hoc mock objects

#### Spring test imports
These are used when the test touches Spring classes:

- `ResponseEntity` - checks HTTP responses returned by controllers
- `HttpStatus` - verifies status codes such as OK, CREATED, NOT_FOUND
- `MockServerHttpRequest` and `MockServerWebExchange` - used in API gateway tests
- `ReflectionTestUtils` - injects private fields in test setup

#### Project-specific imports
These are the application classes being tested:

- DTOs such as `AuthResponse`, `LoginRequest`, `RegisterRequest`, `BookingResponseDto`, `PaymentResponse`
- Models such as `User`, `Flight`, `SeatClass`, `Booking`, `BookingPassenger`
- Services, repositories, clients, and security helpers from the same service package

### Bean types used in tests

Most tests do not start the full Spring container. Instead, they use these bean styles:

- Mockito mocks for services, repositories, and clients
- Manually created controller objects using constructor injection
- Manually created service objects using mocked dependencies
- Reactive gateway objects for API gateway behavior
- Real DTO/model beans to check response mapping and business logic

---

## 2. auth-service test files

### AuthServiceApplicationTests.java
- Checks that the auth service Spring Boot application starts correctly.
- This is a smoke test for startup configuration.
- Usually imports `SpringBootTest` and may contain no assertions other than context loading.

### GlobalExceptionHandlerTest.java
- Tests the global error handler in the auth service.
- Verifies that exceptions are converted into proper HTTP responses.
- Important for user-friendly API error messages.

### WalletServiceTest.java
- Tests wallet balance and money-related business logic.
- Typically checks add, deduct, and fetch operations.
- Uses mock repository or in-memory behavior.

### SeatLockServiceTest.java
- Tests seat locking behavior for the auth service side of the flow.
- Checks that seats are reserved, released, or timed out correctly.

### FlightServiceTest.java
- Tests flight management logic in auth-service.
- Usually covers flight creation, retrieval, updating, and seat updates.

### FlightCleanupSchedulerTest.java
- Tests scheduled cleanup logic.
- Verifies that outdated or expired flight-related data is removed automatically.

### BrevoEmailSendTest.java
- Tests email sending integration with Brevo.
- Focuses on whether email payloads are built and sent correctly.

### AuthServiceTest.java
- Tests the core authentication business logic.
- Covers registration, login, validation, password encoding, and token generation.
- Uses mocked `UserRepository`, `WalletRepository`, `PasswordEncoder`, `JwtUtil`, and `AuthEmailService`.
- This is one of the most important unit tests in the auth service.

### AuthEmailServiceTest.java
- Tests email notification behavior for auth flows.
- Covers registration and login emails.

### AdminAuthServiceTest.java
- Tests admin-specific authentication behavior.
- Usually validates admin login, role checks, and privileged operations.

### JwtAuthenticationFilterTest.java
- Tests the JWT filter that protects auth-service endpoints.
- Verifies that valid tokens are accepted and invalid or missing tokens are rejected.

### SeatClassTest.java
- Tests the seat class model and its data structure.
- Verifies fields such as class type, rows, columns, and pricing.

### RestSecurityHandlersTest.java
- Tests security handlers for unauthorized and access-denied cases.
- Verifies correct HTTP response behavior for security failures.

### JwtUtilTest.java
- Tests helper methods for JWT creation and parsing.
- Verifies token generation, claims, subject extraction, and expiration handling.

### JwtSecurityUtilTest.java
- Tests additional JWT security utilities.
- Usually covers parsing and validation helper behavior.

### WalletControllerTest.java
- Tests wallet API endpoints.
- Checks that controller methods return the correct HTTP status and body.

### SeatControllerTest.java
- Tests seat-related REST endpoints in auth-service.
- Usually validates seat lock and release API responses.

### FlightControllerTest.java
- Tests flight REST endpoints in auth-service.
- Verifies list, create, and seat occupancy responses.

### BookingControllerTest.java
- Tests booking REST endpoints in auth-service.
- Verifies booking creation, cancellation, or booking lookup behavior.

### AuthControllerTest.java
- Tests login, registration, and email-related auth endpoints.
- Verifies HTTP status codes such as CREATED, OK, and BAD_GATEWAY.

### DefaultAdminSeederTest.java
- Tests default admin user seeding at startup.
- Verifies that an admin account is created if missing.

### AdminAuthControllerTest.java
- Tests admin login or admin auth API endpoints.
- Confirms response status and payload for admin-specific routes.

### Bean and import pattern in auth-service tests
- Service tests usually mock repositories, encoders, email services, and JWT helpers.
- Controller tests usually create controller objects manually in `@BeforeEach`.
- Security tests often use request/response helper classes and JWT utilities.

### Small snippets (auth-service)
```java
// Typical controller test imports and setup
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class AuthControllerTest {
	@Mock AuthService authService;
	@Mock AuthEmailService authEmailService;
	private AuthController authController;

	@BeforeEach void setUp() {
		authController = new AuthController(authService, authEmailService);
	}
}
```
---

## 3. booking-service test files

### BookingServiceApplicationTest.java
- Verifies that the booking service application starts successfully.

### GlobalExceptionHandlerTest.java
- Tests booking-service exception translation into API responses.

### SeatLockServiceTest.java
- Tests booking-side seat lock handling.
- Ensures seat reservation and release behavior works as expected.

### EmailServiceTest.java
- Tests booking confirmation email behavior.
- Verifies email content and email send success/failure paths.

### BookingServiceTest.java
- Tests the main booking workflow.
- Covers booking creation, passenger validation, wallet payment handling, seat marking, and notification sending.
- Uses mocked `BookingRepository`, `SeatLockService`, `FlightServiceClient`, `PaymentServiceClient`, `NotificationServiceClient`, and `AuthServiceClient`.

### BookingServiceSeatLockingTest.java
- Focuses specifically on seat-locking integration during booking.
- Verifies that selected seats are locked and released correctly.

### SeatControllerTest.java
- Tests seat-related endpoints in booking-service.
- Usually returns seat state or seat lock status.

### BookingControllerTest.java
- Tests booking REST endpoints.
- Verifies that booking requests are accepted and converted into proper response objects.

### Bean and import pattern in booking-service tests
- Service tests commonly mock repositories and microservice clients.
- Controller tests usually use `ResponseEntity` and mocked services.
- DTOs and model beans are used to verify booking data mapping.

### Small snippets (booking-service)
```java
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class BookingServiceTest {
	@Mock BookingRepository bookingRepository;
	@Mock FlightServiceClient flightServiceClient;
	@BeforeEach void setUp() {
		bookingService = new BookingService(bookingRepository, /* other mocks */);
	}
}
```
---

## 4. flight-service test files

### FlightServiceApplicationTest.java
- Verifies the flight service application context loads.

### GlobalExceptionHandlerTest.java
- Tests exception handling in flight-service.
- Ensures proper error status and messages.

### SeatClassTest.java
- Tests the seat class domain object.
- Checks row count, column count, pricing, and seat collection behavior.

### FlightServiceTest.java
- Tests flight business logic.
- Covers flight creation, listing, updating, seat occupancy, and validation.

### FlightControllerTest.java
- Tests REST endpoints for flight management.
- Verifies successful responses for list, create, and seat occupancy operations.

### Bean and import pattern in flight-service tests
- Uses model classes such as `Flight` and `SeatClass`.
- Service tests mock repository or related service layers.
- Controller tests return `ResponseEntity` and check HTTP status codes.

### Small snippets (flight-service)
```java
import static org.mockito.Mockito.when;
import org.mockito.Mock;

class FlightControllerTest {
	@Mock FlightService flightService;
	@Test void getFlightsReturnsOk() {
		when(flightService.listFlights()).thenReturn(List.of(new Flight()));
		// call controller and assert ResponseEntity status
	}
}
```
---

## 5. notification-service test files

### NotificationServiceApplicationTests.java
- Verifies that the notification service application starts correctly.

### GlobalExceptionHandlerTest.java
- Tests notification-service exception mapping.

### NotificationServiceTest.java
- Tests notification business logic.
- Verifies email or message notification creation and sending.

### NotificationControllerTest.java
- Tests notification API endpoints.
- Confirms controller calls the service and returns OK responses.

### Bean and import pattern in notification-service tests
- Mostly uses a mocked notification service and controller response checks.
- These tests are lightweight and focused on API behavior.

### Small snippets (notification-service)
```java
@ExtendWith(MockitoExtension.class)
class NotificationControllerTest {
	@Mock NotificationService notificationService;
	@Test void sendBookingConfirmationReturnsOk() {
		ResponseEntity<String> resp = new NotificationController(notificationService)
			.sendBookingConfirmation("a@b.com","details");
		assertEquals(HttpStatus.OK, resp.getStatusCode());
	}
}
```
---

## 6. payment-service test files

### PaymentServiceApplicationTests.java
- Verifies that the payment service starts successfully.

### GlobalExceptionHandlerTest.java
- Tests error responses from payment-service.

### PaymentServiceTest.java
- Tests payment logic such as processing, persistence, and payment lookup.
- Usually checks success and failure paths for transactions.

### PaymentControllerTest.java
- Tests payment REST endpoints.
- Verifies payment processing and fetch-by-booking behavior.

### Bean and import pattern in payment-service tests
- Uses `PaymentService`, `PaymentResponse`, and `ResponseEntity`.
- Service tests generally mock repositories or payment gateways.
- Controller tests check HTTP codes like OK and NOT_FOUND.

### Small snippets (payment-service)
```java
@ExtendWith(MockitoExtension.class)
class PaymentControllerTest {
	@Mock PaymentService paymentService;
	@Test void processPaymentReturnsOk() {
		when(paymentService.processPayment(10L, BigDecimal.valueOf(1000)))
			.thenReturn(new PaymentResponse());
		// call controller and assert OK
	}
}
```
---

## 7. api-gateway test files

### ApiGatewayApplicationTest.java
- Verifies that the API gateway application starts correctly.

### JwtAuthenticationFilterTest.java
- Tests the JWT filter used by the gateway.
- Verifies bypass for auth routes and header injection for secured routes.
- Uses reactive classes like `MockServerWebExchange`, `GatewayFilterChain`, and `Mono`.

### CorsConfigTest.java
- Tests CORS configuration in the gateway.
- Verifies that frontend-origin requests are allowed according to policy.

### Bean and import pattern in api-gateway tests
- Gateway tests use reactive Spring classes instead of MVC classes.
- Common imports include request/response mocks, `ReflectionTestUtils`, and JWT helpers.

### Small snippets (api-gateway)
```java
// JwtAuthenticationFilterTest: reactive example
MockServerWebExchange exchange = MockServerWebExchange.from(
	MockServerHttpRequest.get("/api/v1/bookings")
		.header(HttpHeaders.AUTHORIZATION, "Bearer " + token)
		.build());
GatewayFilterChain chain = mock(GatewayFilterChain.class);
filter.apply(new JwtAuthenticationFilter.Config()).filter(exchange, chain).block();
```
---

## 8. service-registry test files

### ServiceRegistryApplicationTest.java
- Verifies that the Eureka or service-registry application starts correctly.
- This is a basic smoke test for the registry service.

### Bean and import pattern in service-registry tests
- Usually very small.
- Mostly uses Spring Boot application startup imports and context-loading annotations.

---

## 9. db-migration test files

### DbMigrationApplicationTest.java
- Verifies that the database migration module starts successfully.
- Ensures migration configuration is valid.

### Bean and import pattern in db-migration tests
- Typically only startup-level test imports.
- May not use heavy mocking because the goal is configuration validation.

---

## 10. How to explain this to a mentor in simple words

You can say:

"Each service has its own test files. Controller tests check API responses, service tests check business rules, security tests check JWT and access control, and application tests check whether the Spring Boot app starts properly. Mockito is used to mock dependencies, JUnit is used to run and assert tests, and Spring test classes are used when HTTP or gateway behavior must be verified."

### Short explanation of bean types

- `@Mock` bean: fake dependency created by Mockito
- Real bean/model: actual domain object like `Flight`, `Booking`, `User`, `PaymentResponse`
- Controller bean: manually created using constructor injection in unit tests
- Spring Boot test bean: loaded automatically when the application context starts
- Reactive gateway bean: used for WebFlux filter testing

---

## 11. Final summary

These tests are designed to make sure that:

- authentication works
- bookings are created safely
- flights are managed correctly
- payments are processed properly
- notifications are sent
- the API gateway protects routes
- the application starts without errors

They also show a good testing structure: JUnit for testing, Mockito for mocking, Spring test support for web and gateway tests, and model/DTO classes for real data verification.

From backend\booking-service:
mvn test -DskipITs

From frontend:
npm test -- --run

If you want one specific test class/file:
mvn -Dtest=TestClassName test