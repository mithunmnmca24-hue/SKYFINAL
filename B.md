# Booking Service - Mentor Interview Guide

Frontend: collects user input and sends HTTP request
Controller: receives request, does basic validation, calls service
DTO: carries only the needed request/response data
Service: contains business logic, rules, and orchestration
Model/Entity: maps Java object to database table
Repository: handles database operations
Database: stores persistent data
Response: sends back success/error result

## 1. Controller Layer Questions

### Q: What is the role of a Controller?
**A:** A Controller handles HTTP requests from the frontend/API clients, validates input, calls business logic from the Service layer, and returns responses. It acts as the entry point for API calls.

### Q: Why do we use @RestController?
**A:** `@RestController` automatically converts Java objects to JSON/XML (serialization). It combines `@Controller + @ResponseBody`, so every method returns data directly instead of a view template.

```java
@RestController
@RequestMapping("/bookings")
public class BookingController {
    // Every method returns JSON automatically
}
```

### Q: Difference between @Controller and @RestController?
**A:**
- `@Controller` → Used for web pages (returns view names like HTML)
- `@RestController` → Used for APIs (returns JSON/XML data)

### Q: How does request flow start from controller?
**A:** 
```
HTTP Request → Spring DispatcherServlet → Routes to @RequestMapping path 
→ Calls controller method → Returns ResponseEntity with status code
```

### Q: Which APIs did you create in Booking Service?
**A:**
1. **POST /bookings** - Create new booking
2. **GET /bookings/{bookingId}** - Get booking details
3. **PUT /bookings/{bookingId}/cancel** - Cancel booking

### Q: Why did you choose GET/POST/PUT/DELETE?
**A:**
- **GET** - Retrieve data (safe, idempotent)
- **POST** - Create new resource (not idempotent)
- **PUT** - Modify existing resource
- **DELETE** - Remove resource

### Q: Explain one API flow end-to-end (Booking Creation)
**A:**
```
1. Frontend sends POST /bookings with JSON (flightId, userId, seats, payment method)
2. Controller receives request → extracts parameters
3. Controller validates request (null checks)
4. Calls BookingService.createBooking()
5. Service validates passenger details → checks seat availability
6. Service locks seats for 5 minutes
7. Service processes payment (wallet/card)
8. Service saves booking to database
9. Service sends confirmation email
10. Controller returns ResponseEntity with status 201 CREATED and booking ID
```

### Q: How are request parameters handled?
**A:**
```java
@PostMapping
public ResponseEntity<BookingResponseDto> createBooking(@RequestBody Map<String, Object> request) {
    // @RequestBody receives JSON and converts it to Java Map
    Long flightId = Long.valueOf(request.get("flightId").toString());
    String passengerName = (String) request.get("passengerName");
}
```

### Q: Difference between @PathVariable and @RequestParam?
**A:**
```java
// @PathVariable - Inside URL path get values from url path(specific resource)
@GetMapping("/bookings/{bookingId}")  // /bookings/123
public ResponseEntity<BookingResponseDto> getBooking(@PathVariable Long bookingId)

// @RequestParam - In query string get values from query paramaters in url ( filetrs serach and sort)
@GetMapping("/bookings")  // /bookings?userId=5&status=CONFIRMED
public List<BookingResponseDto> getBookings(
    @RequestParam Long userId, 
    @RequestParam String status
)
```

### Q: How did you validate user input?
**A:**
```java
// Manual validation in Service layer
private void validatePassengerDetails(String passengerName, String passengerEmail, 
                                      String passengerPhone, Integer passengerAge) {
    if (passengerName == null || passengerName.isEmpty()) {
        throw new InvalidPassengerDetailsException("Passenger name required");
    }
    if (!passengerEmail.matches("^[A-Za-z0-9+_.-]+@(.+)$")) {
        throw new InvalidPassengerDetailsException("Invalid email format");
    }
    if (!passengerPhone.matches("\\d{10}")) {
        throw new InvalidPassengerDetailsException("Phone must be 10 digits");
    }
}
```

### Q: What happens if invalid data is sent?
**A:** Service throws `InvalidPassengerDetailsException`, which is caught by `@ControllerAdvice` global exception handler, returns HTTP 400 Bad Request with error message.

### Q: Why return ResponseEntity?
**A:**
```java
// Allows control over HTTP status code, headers, and body
ResponseEntity<BookingResponseDto> response = ResponseEntity
    .status(HttpStatus.CREATED)  // 201
    .body(bookingDto);

// Without ResponseEntity - can't set custom status codes
```

### Q: What status codes are returned?
**A:**
- **201 CREATED** - Booking successfully created
- **200 OK** - Get/cancel booking successful
- **400 BAD REQUEST** - Invalid input
- **402 PAYMENT_REQUIRED** - Payment failed
- **404 NOT_FOUND** - Booking not found
- **409 CONFLICT** - Duplicate passenger / Seat already booked

---

## 2. DTO Questions (Data Transfer Objects)

### Q: What is DTO?
**A:** DTO (Data Transfer Object) is a class that carries data between different layers. It only contains fields needed for that specific operation, not entire entity.

### Q: Why use DTO instead of Entity directly?
**A:**
```java
// WRONG - Exposing Entity directly
@PostMapping
public Booking createBooking(@RequestBody Booking booking) {
    return repository.save(booking);  // Exposes all fields including sensitive ones
}

// CORRECT - Using DTO
@PostMapping
public ResponseEntity<BookingResponseDto> createBooking(@RequestBody BookingRequestDto dto) {
    Booking booking = mapDtoToEntity(dto);
    Booking saved = repository.save(booking);
    return ResponseEntity.status(201).body(mapEntityToDto(saved));
}
```

**Benefits:**
- Security (hide sensitive fields like internal IDs)
- Performance (send only needed fields)
- API versioning (can change DTO without changing Entity)

### Q: Difference between DTO and Model/Entity?
**A:**
| Aspect | Entity | DTO |
|--------|--------|-----|
| **Purpose** | Database mapping | Data transfer |
| **Fields** | All database columns | Only needed fields |
| **Annotations** | @Entity, @Table, @Column | Plain POJO |
| **Usage** | Internal application | API request/response |
| **Security** | May have sensitive data | Controlled exposure |

### Q: Why should passwords/sensitive data not be in DTO?
**A:**
```java
// WRONG - DTO exposes password
public class UserResponseDto {
    private String email;
    private String password;  // NEVER expose this
}

// CORRECT - Only expose safe fields
public class UserResponseDto {
    private Long id;
    private String email;
    private String name;
    // password is never exposed
}
```

### Q: How does DTO improve performance?
**A:**
```java
// Entity has 50 fields (including unused associations)
public class User {
    private Long id;
    private String email;
    @OneToMany
    private List<Booking> bookings;  // May load 1000s of records!
}

// DTO has only 3 needed fields - smaller JSON, faster transfer
public class UserResponseDto {
    private Long id;
    private String email;
    private String name;
}
```

### Q: How did you convert DTO to Entity?
**A:**
```java
// Manual mapping (simple approach)
private Booking mapDtoToEntity(BookingRequestDto dto) {
    Booking booking = new Booking();
    booking.setFlightId(dto.getFlightId());
    booking.setUserId(dto.getUserId());
    booking.setSeatNumbers(dto.getSeatNumbers());
    booking.setPassengerName(dto.getPassengerName());
    booking.setTotalAmount(dto.getTotalAmount());
    return booking;
}

private BookingResponseDto mapEntityToDto(Booking booking) {
    BookingResponseDto dto = new BookingResponseDto();
    dto.setId(booking.getId());
    dto.setFlightId(booking.getFlightId());
    dto.setStatus(booking.getStatus());
    return dto;
}
```

---

## 3. Model / Entity Questions

### Q: What is an Entity?
**A:** An Entity is a Java class that maps to a database table. It represents a persistent object stored in the database.

### Q: Why use @Entity?
**A:**
```java
@Entity  // Tells JPA this class maps to database table
@Table(name = "bookings")  // Specifies table name
public class Booking {
    @Id  // Primary key
    @GeneratedValue(strategy = GenerationType.IDENTITY)  // Auto-increment
    private Long id;
    
    @Column(nullable = false)  // NOT NULL constraint
    private Long flightId;
}
```

### Q: Explain table relationships in Booking Service
**A:**
```
Booking (1) ----< BookingPassenger (Many)
  ├── One booking can have multiple passengers
  └── Each BookingPassenger references one booking

Booking (1) ----< SeatLock (Many)
  └── One booking can have multiple seat locks
```

### Q: Explain key annotations

**@Id** - Marks primary key
```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;  // Auto-increment in database
```

**@Column** - Specifies column properties
```java
@Column(nullable = false, length = 255)
private String passengerName;
```

**@OneToMany** - One entity has multiple related entities
```java
@OneToMany(mappedBy = "booking", cascade = CascadeType.ALL, fetch = FetchType.EAGER)
private List<BookingPassenger> passengers;// cascade it says it must affect table of otherr like passange rs and eager lad the tav=ble it is contede when booking take
```

**@ManyToOne** - Many entities point to one entity
```java
@ManyToOne
@JoinColumn(name = "booking_id")
private Booking booking;  // Many passengers belong to one booking
```

**@JoinColumn** - Specifies foreign key column
```java
@JoinColumn(name = "booking_id", nullable = false)
private Booking booking;  // Column named booking_id in database
```

### Q: Difference between OneToMany and ManyToMany?
**A:**
- **OneToMany** - One Booking → Many BookingPassengers (straight line)
- **ManyToMany** - Many Users → Many Flights (requires join table)

### Q: Why did you use cascade = CascadeType.ALL?
**A:**
```java
@OneToMany(mappedBy = "booking", cascade = CascadeType.ALL)
private List<BookingPassenger> passengers;
```
When a Booking is deleted, all associated BookingPassengers are automatically deleted (cascaded delete).

### Q: What is lazy loading vs eager loading?
**A:**
```java
// LAZY (default) - Load passengers only when accessed
@OneToMany(mappedBy = "booking", fetch = FetchType.LAZY)
private List<BookingPassenger> passengers;
Booking b = repository.findById(1);  // Database query 1
b.getPassengers();  // Database query 2 (on demand)

// EAGER - Load passengers with booking
@OneToMany(mappedBy = "booking", fetch = FetchType.EAGER)
private List<BookingPassenger> passengers;
Booking b = repository.findById(1);  // Database query includes passengers
```

---

## 4. Repository Layer Questions

### Q: What is JpaRepository?
**A:** JpaRepository provides pre-built database operations without writing SQL. Extends CrudRepository with pagination and batch operations.

```java
public interface BookingRepository extends JpaRepository<Booking, Long> {
    // Automatically gets: save(), findById(), findAll(), delete(), etc.
}
```

### Q: Difference between CrudRepository and JpaRepository?
**A:**
| Feature | CrudRepository | JpaRepository |
|---------|---|---|
| Basic CRUD | ✓ | ✓ |
| Pagination | ✗ | ✓ |
| Batch operations | ✗ | ✓ |
| Flush & delete batch | ✗ | ✓ |

### Q: How does Spring generate queries automatically?
**A:** Spring parses method names following naming conventions:
```java
// Method name → SQL Query
findByEmail() → SELECT * FROM bookings WHERE email = ?
findByFlightIdAndStatus() → SELECT * FROM bookings WHERE flightId = ? AND status = ?
findByStatusIn(List<String>) → SELECT * FROM bookings WHERE status IN (?, ?, ?)
```

### Q: Did you write custom queries?
**A:**
```java
// Custom JPQL query
@Repository
public interface BookingRepository extends JpaRepository<Booking, Long> {
    
    // Method name query - generates SQL automatically
    List<Booking> findByUserIdAndStatus(Long userId, String status);
    
    // Custom JPQL
    @Query("SELECT b FROM Booking b WHERE b.userId = ?1 AND b.status = ?2")
    List<Booking> findUserBookings(Long userId, String status);
}
```

### Q: Difference between JPQL and native SQL?
**A:**
```java
// JPQL - Object-oriented, database independent
@Query("SELECT b FROM Booking b WHERE b.flightId = ?1")
List<Booking> findByFlight(Long flightId);

// Native SQL - Raw SQL, database specific
@Query(value = "SELECT * FROM bookings WHERE flight_id = ?1", nativeQuery = true)
List<Booking> findByFlightNative(Long flightId);
```

---

## 5. Service Layer Questions

### Q: Why separate service layer?
**A:**
- **Separation of Concerns** - Each layer has one responsibility
- **Testability** - Easy to mock and test business logic
- **Reusability** - Service can be called from multiple controllers
- **Maintainability** - Changes to logic isolated in service

### Q: What logic is handled in Service?
**A:**
```java
@Service
public class BookingService {
    
    // Business logic - NOT in controller
    1. Validation (passenger details, seats, duplicates)
    2. Seat locking mechanism (AVAILABLE → HOLD)
    3. Payment processing (wallet/card)
    4. Database operations via repository
    5. Inter-service calls (Flight Service, Payment Service)
    6. Email notifications
}
```

### Q: Why use @Autowired?
**A:**
```java
// Dependency Injection - Spring automatically provides dependencies
@Service
public class BookingService {
    
    @Autowired
    private BookingRepository repository;  // Spring injects this
    
    @Autowired
    private FlightServiceClient flightClient;
}
```

### Q: Constructor injection vs field injection?
**A:**
```java
// WRONG - Field injection (can be null, hard to test)
@Service
public class BookingService {
    @Autowired
    private BookingRepository repository;
}

// CORRECT - Constructor injection (required, immutable, testable)
@Service
@RequiredArgsConstructor  // Creates constructor
public class BookingService {
    private final BookingRepository repository;  // Required dependency
    private final FlightServiceClient flightClient;
}
```

### Q: Why use @Transactional?
**A:**
```java
@Transactional  // All-or-nothing guarantee
public Booking createBooking(Long flightId, Long userId, List<String> seats, ...) {
    validateSeats();
    lockSeats();           // Database change 1
    processPayment();      // Database change 2
    saveBooking();         // Database change 3
    
    // If ANY step fails → entire transaction rolls back
    // Prevents inconsistent state (locked seats with no booking)
}
```

---

## 6. Microservices Architecture Questions

### Q: Why microservices instead of monolithic?
**A:**
| Monolithic | Microservices |
|-----------|---|
| Single large app | Multiple small apps |
| One database | Separate databases |
| Tight coupling | Loose coupling |
| Hard to scale | Scale individual services |
| One failure crashes all | Isolate failures |

### Q: How many services are there?
**A:** 8 services in Skyline Airways:
1. **Auth Service** - User authentication, wallet management
2. **Flight Service** - Flight info, seat management
3. **Booking Service** - Booking creation, management
4. **Payment Service** - Payment processing
5. **Notification Service** - Email/SMS
6. **API Gateway** - Route requests to services
7. **Service Registry (Eureka)** - Discover services
8. **Database Migration** - Schema migrations

### Q: How do services communicate?
**A:**
```java
// Booking Service calls Flight Service via Feign Client
@FeignClient(name = "flight-service")
public interface FlightServiceClient {
    @PostMapping("/flights/{flightId}/seats/validate")
    void validateSeatsAvailable(@PathVariable Long flightId, @RequestBody Map<String, List<String>> request);
    
    @PostMapping("/flights/{flightId}/seats/hold")
    void holdSeats(@PathVariable Long flightId, @RequestBody Map<String, List<String>> request);
}

// In BookingService
public Booking createBooking(...) {
    flightServiceClient.validateSeatsAvailable(flightId, seats);
    flightServiceClient.holdSeats(flightId, seats);
}
```

### Q: Did you use API Gateway?
**A:** Yes, API Gateway routes requests to services:
```
Frontend → API Gateway :8080 → Routes to services
   ├─ /bookings → Booking Service :8082
   ├─ /flights → Flight Service :8083
   └─ /payments → Payment Service :8085
```

### Q: Did you use Eureka Server?
**A:** Yes, for service discovery:
```properties
# Each service registers with Eureka
spring.cloud.discovery.client.serviceUrl.defaultZone=http://localhost:8761/eureka
```
When Booking Service needs Flight Service, it queries Eureka instead of hardcoding IPs.

### Q: What happens if one service fails?
**A:**
- Booking Service tries to call Flight Service
- Flight Service is down → Request times out
- Without fallback → Booking fails
- Solution: Use Circuit Breaker pattern (Hystrix/Resilience4j)

-------------------------------------------

## 7. Database Questions

### Q: Which database did you use?
**A:** MySQL 8.0.33 - relational database

### Q: How did backend connect to DB?
**A:**
```properties
# application.properties / application.yml
spring.datasource.url=jdbc:mysql://localhost:3306/skyline_airways_booking
spring.datasource.username=root
spring.datasource.password=root@39
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
```

### Q: Explain your database schema (Booking Service)
**A:**
```sql
-- Main booking records
CREATE TABLE bookings (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    flight_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    passenger_name VARCHAR(255),
    passenger_email VARCHAR(255),
    total_amount DECIMAL(10, 2),
    status VARCHAR(50),  -- PENDING_PAYMENT, CONFIRMED, CANCELLED
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Additional passengers (1 booking : N passengers)
CREATE TABLE booking_passenger (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    booking_id BIGINT NOT NULL FOREIGN KEY REFERENCES bookings(id),
    name VARCHAR(255),
    email VARCHAR(255),
    aadhaar_number VARCHAR(20)
);

-- Temporary seat locks for 5-minute reservation
CREATE TABLE seat_lock (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    flight_id BIGINT NOT NULL,
    seat_number VARCHAR(10),
    booking_id BIGINT,
    lock_status VARCHAR(50),  -- HOLD, RELEASED
    expiry_time TIMESTAMP
);
```

### Q: How are tables connected?
**A:**
```
bookings (1) ----< (N) booking_passenger
  └─ Foreign key: booking_passenger.booking_id references bookings.id
  └─ Cascade delete: Delete booking → delete all passengers

bookings (1) ----< (N) seat_lock
  └─ One booking can have multiple seat locks
```

### Q: Who designed the database schema?
**A:** I designed the database structure based on business requirements:
- Identified entities (Booking, Passenger, SeatLock)
- Defined relationships (1:N)
- Added constraints (NOT NULL, UNIQUE email)
- Optimized for queries (indexed flight_id, user_id)
- Then entities were mapped using JPA annotations

---

## 8. Authentication & Security Questions

### Q: Did you use JWT for authentication?
**A:** Yes, JWT tokens are used in Auth Service:
```
1. User logs in → Auth Service generates JWT token
2. JWT contains: user_id, email, roles, expiry
3. Frontend stores JWT in localStorage
4. Every request includes: Authorization: Bearer <JWT_TOKEN>
5. API Gateway validates JWT before routing to services
```

### Q: How authentication works?
**A:**
```
Login Request
    ↓
Auth Service validates credentials
    ↓
If valid: Generate JWT token with user_id, roles
    ↓
Return JWT to frontend
    ↓
Frontend stores JWT
    ↓
Include JWT in all future requests (Authorization header)
    ↓
API Gateway/Services validate JWT
    ↓
Grant/Deny access
```

### Q: How are passwords stored?
**A:** Passwords are hashed using BCrypt:
```java
// When user signs up
String hashedPassword = bcryptEncoder.encode(plainPassword);
user.setPassword(hashedPassword);
repository.save(user);

// When user logs in
if (bcryptEncoder.matches(plainPassword, storedHashedPassword)) {
    // Password correct - generate JWT
}
```

---

## 9. Exception Handling Questions

### Q: How did you handle errors globally?
**A:**
```java
@ControllerAdvice  // Global exception handler
public class GlobalExceptionHandler {
    
    @ExceptionHandler(InvalidPassengerDetailsException.class)
    public ResponseEntity<ErrorResponse> handleInvalidPassenger(InvalidPassengerDetailsException e) {
        return ResponseEntity.status(400).body(new ErrorResponse(e.getMessage()));
    }
    
    @ExceptionHandler(PaymentFailedException.class)
    public ResponseEntity<ErrorResponse> handlePaymentFailed(PaymentFailedException e) {
        return ResponseEntity.status(402).body(new ErrorResponse("Payment failed: " + e.getMessage()));
    }
}
```

### Q: Difference between checked and unchecked exceptions?
**A:**
- **Checked** - Must be caught/declared (IOException, SQLException)
- **Unchecked** - Runtime errors, don't need to catch (NullPointerException, IndexOutOfBoundsException)

---

## 10. Project Flow Questions ⭐ (MOST IMPORTANT)

### Q: Explain complete booking flow end-to-end

**Frontend → Backend → Database**

```
STEP 1: User enters booking details in React frontend
   └─ Flight ID: 1, Seats: A1, A2, Passenger: John, Email: john@example.com
      Payment Method: WALLET

STEP 2: Frontend sends HTTP POST request
   └─ POST http://api-gateway:8080/bookings
   └─ Body: { flightId: 1, userId: 5, seatNumbers: ["A1", "A2"], ... }

STEP 3: API Gateway receives request
   └─ Validates JWT token from Authorization header
   └─ Routes /bookings to Booking Service (localhost:8082)

STEP 4: BookingController receives request
   └─ @PostMapping("/bookings")
   └─ Extracts parameters from JSON
   └─ Calls: bookingService.createBooking(...)

STEP 5: BookingService validates data
   └─ Check passenger name not empty
   └─ Check email format valid
   └─ Check phone has 10 digits
   └─ Check no duplicate passengers
   └─ If validation fails → throw InvalidPassengerDetailsException → HTTP 400

STEP 6: BookingService calls Flight Service via Feign Client
   └─ POST http://flight-service:8083/flights/1/seats/validate
   └─ Checks if seats A1, A2 are AVAILABLE
   └─ If seats occupied/locked → throw SeatNotAvailableException → HTTP 409

STEP 7: BookingService displays seats (5-minute hold)
   └─ POST http://flight-service:8083/flights/1/seats/hold
   └─ Flight Service updates seat status: AVAILABLE → HOLD
   └─ Creates SeatLock record with 5-minute expiry

STEP 8: BookingService creates booking record
   └─ INSERT INTO bookings VALUES (...)
   └─ Creates Booking entity with status = PENDING_PAYMENT
   └─ Saves to MySQL via repository.save(booking)

STEP 9: BookingService processes payment
   └─ User chose WALLET payment
   └─ Calls Auth Service: POST /wallet/deduct
   └─ Auth Service deducts from user's wallet

STEP 10: Payment Success Branch
   └─ Updates booking status: PENDING_PAYMENT → CONFIRMED
   └─ Calls Flight Service: POST /flights/1/seats/book
   └─ Flight Service updates seats: HOLD → BOOKED
   └─ Deletes SeatLock record

STEP 11: BookingService sends confirmation email
   └─ Calls Notification Service: POST /notifications/email
   └─ Email sent to john@example.com with booking details

STEP 12: BookingController returns response
   └─ HTTP 201 CREATED
   └─ Response body:
        {
          "bookingId": 42,
          "flightId": 1,
          "status": "CONFIRMED",
          "seatNumbers": ["A1", "A2"],
          "totalAmount": 15000
        }

STEP 13: Frontend receives response
   └─ Displays confirmation: "Booking successful! ID: 42"
   └─ Shows booking details
   └─ Stores bookingId for future queries

---

FAILURE SCENARIO (Payment fails):
   └─ STEP 9: Payment deduction fails (insufficient balance)
   └─ BookingService throws PaymentFailedException
   └─ @Transactional rollback: Deletes booking record from database
   └─ Calls Flight Service: POST /flights/1/seats/release
   └─ Flight Service updates seats: HOLD → AVAILABLE
   └─ Controller returns HTTP 402 PAYMENT_REQUIRED with error message
   └─ Frontend shows: "Payment failed. Insufficient wallet balance."
```

---

## 11. Real Coding Questions

### Q: In Controller - Why this endpoint?
Looking at BookingController.java:
```java
@PostMapping  // Why POST not GET?
public ResponseEntity<BookingResponseDto> createBooking(@RequestBody Map<String, Object> request)
```
**Answer:** POST is used for creating new resources. GET is only for retrieving data. POST is safer - data in body, not visible in URL history.

### Q: In DTO - Why these fields only?
Looking at BookingResponseDto:
```java
public class BookingResponseDto {
    private Long id;
    private String status;
    private BigDecimal totalAmount;
    // Why no passengerEmail, passengerPhone, aadhaarNumber?
}
```
**Answer:** Response DTO contains only fields needed by frontend. We don't expose sensitive fields like aadhaar/phone to prevent data leakage.

### Q: In Model - Why this relationship?
Looking at Booking.java:
```java
@OneToMany(mappedBy = "booking", cascade = CascadeType.ALL)
private List<BookingPassenger> passengers;
```
**Answer:** One booking can have multiple passengers (family bookings). If we delete a booking, we want to automatically delete all associated passengers (cascade). This prevents orphaned passenger records.

### Q: In Service - Why business logic here?
Looking at BookingService.java:
```java
@Transactional
public Booking createBooking(...)
```
**Answer:** Service layer contains business logic (validation, payment, notifications) separate from controller (HTTP handling) and repository (database access). This follows Single Responsibility Principle and makes code testable and reusable.

---

## 12. Important Spring Boot Questions

### Q: What is Spring Boot?
**A:** Spring Boot simplifies creating production-ready Spring applications. It provides:
- Auto-configuration (no manual setup)
- Embedded server (no need for Tomcat installation)
- Starter dependencies (simplified pom.xml)
- Actuator (monitoring endpoints)

### Q: Advantages of Spring Boot?
**A:**
1. **Auto-configuration** - Automatically configures Spring application
2. **Embedded servers** - Tomcat/Jetty built-in
3. **Production-ready** - Monitoring, metrics built-in
4. **Rapid development** - Less boilerplate code
5. **Microservices-friendly** - Easy to scale

### Q: What is Dependency Injection?
**A:**
```java
// WITHOUT DI - Tight coupling
public class BookingService {
    private BookingRepository repository = new BookingRepository();  // Hard dependency
}

// WITH DI - Loose coupling
@Service
@RequiredArgsConstructor
public class BookingService {
    private final BookingRepository repository;  // Spring injects this
}
```

### Q: What is Inversion of Control?
**A:** Framework controls object creation and lifecycle, not the developer:
```java
// Without IoC - Developer manages objects
BookingRepository repo = new BookingRepository();
BookingService service = new BookingService(repo);

// With IoC (Spring) - Framework manages objects
@Service
public class BookingService {
    @Autowired  // Spring creates and injects
    private BookingRepository repository;
}
```

### Q: What are beans?
**A:** Beans are objects managed by Spring Container:
```java
@Service  // Marks as Spring Bean
public class BookingService { }

@Repository  // Marks repository as Spring Bean
public class BookingRepository { }

// Spring creates instances and manages their lifecycle
```

### Q: What is @SpringBootApplication?
**A:**
```java
@SpringBootApplication  // Combines 3 annotations:
                        // @Configuration
                        // @ComponentScan
                        // @EnableAutoConfiguration
public class BookingServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(BookingServiceApplication.class, args);
    }
}
```

### Q: Why Maven/Gradle?
**A:** Build tools that:
- Manage dependencies (download JARs)
- Build project (compile, test, package)
- Standardize project structure
- Enable CI/CD

```xml
<!-- pom.xml dependency example -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>3.2.0</version>
</dependency>
```

---

## 13. Questions Based on Database Design

### Q: How did you design database tables?
**A:** I identified entities and relationships:
1. **Entities identified:**
   - Booking (main booking record)
   - BookingPassenger (additional passengers)
   - SeatLock (temporary holds)

2. **Relationships designed:**
   - Booking (1) to BookingPassenger (N)
   - Booking (1) to SeatLock (N)

3. **Constraints added:**
   - NOT NULL on required fields
   - FOREIGN KEY for relationships
   - AUTO_INCREMENT for IDs
   - DEFAULT timestamp for auditability

### Q: Did you normalize tables?
**A:** Yes, normalized to 3NF (Third Normal Form):
```
✓ No duplicate data (passenger name in booking_passenger, not in bookings)
✓ Each table has single responsibility
✓ Foreign keys link tables without redundancy
```

### Q: Why foreign keys?
**A:**
```sql
-- Foreign key ensures referential integrity
ALTER TABLE booking_passenger 
ADD FOREIGN KEY (booking_id) REFERENCES bookings(id) ON DELETE CASCADE;

-- If we try to delete booking: automatically deletes passengers
-- If we try to insert passenger with non-existent booking_id: rejected
```

---

## 14. Scenario-Based Questions

### Q: What if two users book same seat simultaneously?
**A:**
```
User 1: Book seat A1
User 2: Book seat A1 (at same time)

SOLUTION - Seat Lock + Transaction:
1. User 1 validates A1 is AVAILABLE
2. User 2 validates A1 is AVAILABLE
3. User 1 locks A1 (AVAILABLE → HOLD)
4. User 2 tries to lock A1 but it's already HOLD
5. User 2 gets error: "Seat already locked by another user"
6. Prevents double-booking
```

### Q: How will microservices scale?
**A:**
```
API Gateway (Load Balancer) :8080
    ├─ Booking Service instance 1 :8082 (handles requests, can add more)
    ├─ Booking Service instance 2 :8082 (horizontal scaling)
    ├─ Booking Service instance 3 :8082
    └─ Eureka discovers all instances
```
Each service can be deployed separately, scaled independently.

### Q: What if database connection fails?
**A:**
- **Immediate impact:** Booking requests fail with 500 error
- **Without failover:** All bookings fail until DB recovers
- **Solution:** 
  - Connection pooling (HikariCP reuses connections)
  - Retry logic with exponential backoff
  - Cache for read-heavy operations
  - Database replication for failover

### Q: How do you secure APIs?
**A:**
1. **JWT Authentication** - Token-based, stateless
2. **HTTPS/TLS** - Encrypted communication
3. **API Gateway** - Centralized auth gateway
4. **Role-based Access** - Different endpoints for different roles
5. **Input Validation** - Prevent SQL injection, XSS
6. **Rate Limiting** - Prevent DDoS attacks

### Q: How would you deploy this project?
**A:**
```
Development: mvn spring-boot:run
Testing: mvn test
Build: mvn clean install
Package: java -jar target/booking-service-0.0.1-SNAPSHOT.jar

Docker deployment:
1. Create Dockerfile
2. Build image: docker build -t booking-service:1.0 .
3. Run container: docker run -p 8082:8082 booking-service:1.0

Kubernetes/Cloud:
1. Create deployment YAML
2. Deploy to Azure/AWS/GCP
3. Services auto-discovered via Eureka
```

---

## 15. Key Files Mentors Will Open

### BookingServiceApplication.java
```java
@SpringBootApplication
@EnableFeignClients  // Enables Feign for service calls
@EnableScheduling   // Enables scheduled tasks
public class BookingServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(BookingServiceApplication.class, args);
    }
}
```
**Be ready to explain:** Why @EnableFeignClients? Why @EnableScheduling? What does @SpringBootApplication do?

### BookingController.java
**Be ready to explain:** API endpoints, why POST/PUT/GET, request/response flow, status codes

### BookingService.java
**Be ready to explain:** Transaction flow, validation logic, payment processing, inter-service calls

### Booking.java (Entity)
**Be ready to explain:** Entity-to-table mapping, relationships, JPA annotations, constraints

### BookingRepository.java
**Be ready to explain:** How Spring generates queries, custom query methods

### application.properties / application.yml
**Be ready to explain:** Database connection, service discovery, Feign configuration

### pom.xml
**Be ready to explain:** Dependencies (Spring Boot, Feign, JPA, MySQL), versions

---

## 16. One-Liner Answers (Remember These!)

| Question | Answer |
|----------|--------|
| What is a Controller? | Entry point for API requests, handles HTTP |
| What is a DTO? | Lightweight object carrying data between layers |
| What is an Entity? | Java class mapping to database table |
| What is a Repository? | Interface for database operations |
| What is a Service? | Contains business logic, called by controllers |
| Why @Transactional? | All-or-nothing guarantee for database operations |
| Why Feign Client? | Declarative REST client for inter-service communication |
| Why Eureka? | Service discovery - find services by name |
| Why microservices? | Scale independently, isolate failures |
| Why DTO not Entity? | Security, performance, API versioning |

---

## 18. Exception Handling in Detail

### 18.1 Types of Exceptions in Booking Service

**Custom Business Exceptions:**
```java
// When passenger details are invalid
public class InvalidPassengerDetailsException extends RuntimeException {
    public InvalidPassengerDetailsException(String message) {
        super(message);
    }
}

// When same passenger books twice
public class DuplicatePassengerException extends RuntimeException {
    public DuplicatePassengerException(String message) {
        super(message);
    }
}

// When payment fails
public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message) {
        super(message);
    }
}
```

### 18.2 Null Pointer Exception Handling

**Problem:** If null value passed, NullPointerException crashes application

**Solution 1: Validation in Controller**
```java
@PostMapping
public ResponseEntity<BookingResponseDto> createBooking(@RequestBody Map<String, Object> request) {
    // Null checks before processing
    if (request == null) {
        throw new IllegalArgumentException("Request body cannot be null");
    }
    
    Long flightId = request.get("flightId") != null 
        ? Long.valueOf(request.get("flightId").toString())
        : null;
    
    if (flightId == null) {
        throw new IllegalArgumentException("flightId is required");
    }
    
    String passengerName = (String) request.get("passengerName");
    if (passengerName == null || passengerName.isEmpty()) {
        throw new InvalidPassengerDetailsException("Passenger name cannot be null or empty");
    }
}
```

**Solution 2: Validation in Service**
```java
@Service
public class BookingService {
    
    private void validatePassengerDetails(String name, String email, String phone) {
        // Throw custom exception instead of NullPointerException
        if (name == null || name.trim().isEmpty()) {
            throw new InvalidPassengerDetailsException("Passenger name is required");
        }
        
        if (email == null || !email.matches("^[A-Za-z0-9+_.-]+@(.+)$")) {
            throw new InvalidPassengerDetailsException("Valid email is required");
        }
        
        if (phone == null || !phone.matches("\\d{10}")) {
            throw new InvalidPassengerDetailsException("Phone must be 10 digits");
        }
    }
}
```

**Solution 3: Using Java Optional (Best Practice)**
```java
import java.util.Optional;

public ResponseEntity<BookingResponseDto> createBooking(@RequestBody Map<String, Object> request) {
    Long flightId = Optional.ofNullable(request.get("flightId"))
        .map(f -> Long.valueOf(f.toString()))
        .orElseThrow(() -> new IllegalArgumentException("flightId is required"));
    
    String name = Optional.ofNullable((String) request.get("passengerName"))
        .filter(n -> !n.isEmpty())
        .orElseThrow(() -> new InvalidPassengerDetailsException("Passenger name required"));
}
```

### 18.3 Global Exception Handler (@ControllerAdvice)

**Creates centralized error handling for entire application:**

```java
@ControllerAdvice  // Applies to all controllers
@Slf4j
public class GlobalExceptionHandler {
    
    // Handle custom InvalidPassengerDetailsException
    @ExceptionHandler(InvalidPassengerDetailsException.class)
    public ResponseEntity<ErrorResponse> handleInvalidPassenger(
            InvalidPassengerDetailsException e, HttpServletRequest request) {
        
        log.error("Invalid passenger details error at {} - {}", request.getRequestURI(), e.getMessage());
        
        ErrorResponse error = new ErrorResponse();
        error.setStatus(400);
        error.setMessage(e.getMessage());
        error.setTimestamp(LocalDateTime.now());
        error.setPath(request.getRequestURI());
        
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(error);
    }
    
    // Handle PaymentFailedException
    @ExceptionHandler(PaymentFailedException.class)
    public ResponseEntity<ErrorResponse> handlePaymentFailed(
            PaymentFailedException e, HttpServletRequest request) {
        
        log.error("Payment failed at {} - {}", request.getRequestURI(), e.getMessage());
        
        ErrorResponse error = new ErrorResponse();
        error.setStatus(402);  // Payment required
        error.setMessage("Payment processing failed: " + e.getMessage());
        error.setTimestamp(LocalDateTime.now());
        error.setPath(request.getRequestURI());
        
        return ResponseEntity.status(HttpStatus.PAYMENT_REQUIRED).body(error);
    }
    
    // Handle DuplicatePassengerException
    @ExceptionHandler(DuplicatePassengerException.class)
    public ResponseEntity<ErrorResponse> handleDuplicatePassenger(
            DuplicatePassengerException e, HttpServletRequest request) {
        
        log.warn("Duplicate passenger attempt at {} - {}", request.getRequestURI(), e.getMessage());
        
        ErrorResponse error = new ErrorResponse();
        error.setStatus(409);  // Conflict
        error.setMessage(e.getMessage());
        error.setTimestamp(LocalDateTime.now());
        error.setPath(request.getRequestURI());
        
        return ResponseEntity.status(HttpStatus.CONFLICT).body(error);
    }
    
    // Handle NULL POINTER EXCEPTION
    @ExceptionHandler(NullPointerException.class)
    public ResponseEntity<ErrorResponse> handleNullPointer(
            NullPointerException e, HttpServletRequest request) {
        
        log.error("NULL POINTER EXCEPTION at {}", request.getRequestURI(), e);
        
        ErrorResponse error = new ErrorResponse();
        error.setStatus(500);
        error.setMessage("Internal server error: Unexpected null value");
        error.setTimestamp(LocalDateTime.now());
        error.setPath(request.getRequestURI());
        
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }
    
    // Handle Generic Exceptions
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(
            Exception e, HttpServletRequest request) {
        
        log.error("Unexpected error at {}", request.getRequestURI(), e);
        
        ErrorResponse error = new ErrorResponse();
        error.setStatus(500);
        error.setMessage("An unexpected error occurred");
        error.setTimestamp(LocalDateTime.now());
        error.setPath(request.getRequestURI());
        
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }
}
```

**ErrorResponse DTO:**
```java
@Data
public class ErrorResponse {
    private int status;                    // HTTP status code
    private String message;                // Error message
    private LocalDateTime timestamp;       // When error occurred
    private String path;                   // API endpoint that failed
}
```

### 18.4 Complete Exception Flow

```
User sends invalid request
    ↓
Controller validates input
    ↓
If null/invalid → throw InvalidPassengerDetailsException
    ↓
@ControllerAdvice catches exception
    ↓
Logs error: "Invalid passenger details: name is empty"
    ↓
Creates ErrorResponse with status 400
    ↓
Returns HTTP 400 BAD REQUEST with error details
    ↓
Frontend receives error: { status: 400, message: "Passenger name required", ... }
    ↓
Frontend displays error message to user
```

---

## 19. Reading Logs - How to Debug Issues

### 19.1 Where are logs stored?

**In development (Console/Terminal):**
```
During: mvn spring-boot:run
Logs appear in terminal in real-time
```

**In production (Log files):**
```properties
# application.properties
logging.file.name=logs/booking-service.log
logging.file.max-size=10MB
logging.file.max-history=30
```

### 19.2 Log Levels

```
TRACE   → Detailed diagnostic info (rarely used)
DEBUG   → Development debugging info
INFO    → General information flow
WARN    → Warning messages (recoverable issues)
ERROR   → Errors (unrecoverable issues)
```

### 19.3 Reading Booking Service Logs

**Log Pattern in application.properties:**
```properties
logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss} - %msg%n
# Output: 2026-05-18 14:23:45 - Creating booking for user 5 on flight 1
```

**Example Log Output When Booking Created:**
```
2026-05-18 14:23:45 - INFO  - Creating booking for user 5 on flight 1 - walletPayment: true
2026-05-18 14:23:46 - DEBUG - Validating seat availability for flight 1 seats: [A1, A2]
2026-05-18 14:23:46 - DEBUG - Placing HOLD on seats for flight 1 seats: [A1, A2]
2026-05-18 14:23:47 - INFO  - Booking created with ID: 42, status: PENDING_PAYMENT
2026-05-18 14:23:48 - INFO  - Processing WALLET payment for user 5, amount: 15000
2026-05-18 14:23:49 - INFO  - Payment successful, booking status updated to CONFIRMED
2026-05-18 14:23:50 - INFO  - Booking confirmation email sent to john@example.com
```

**Example Log When Error Occurs:**
```
2026-05-18 14:24:10 - INFO  - Creating booking for user 5 on flight 1
2026-05-18 14:24:11 - ERROR - Invalid passenger email format: "invalid-email"
2026-05-18 14:24:11 - WARN  - Booking creation failed, seats remain AVAILABLE
```

### 19.4 How to Enable DEBUG Logging

**For specific service:**
```properties
# application.properties
logging.level.com.skylineairways.booking=DEBUG
logging.level.com.skylineairways.booking.service.BookingService=DEBUG

# More detailed
logging.level.org.springframework.web=DEBUG
logging.level.org.springframework.data=DEBUG
```

**For Feign Client debugging:**
```properties
logging.level.org.springframework.cloud.openfeign.FeignClientFactoryBean=DEBUG
```

### 19.5 Viewing Logs in IDE

**In VS Code with Spring Boot extension:**
```
1. Run: mvn spring-boot:run
2. Output panel shows real-time logs
3. Search logs using Ctrl+F
4. Filter by ERROR or specific keywords
```

**Common log patterns to search:**
```
ERROR        → Find all errors
InvalidPassengerDetailsException  → Find specific exceptions
Creating booking  → Find booking creation attempts
Payment failed    → Find payment issues
```

### 19.6 Log Analysis Example

**If user reports: "Booking failed with no error message"**

**Look for logs:**
```
2026-05-18 14:30:00 - INFO  - Creating booking for user 123 on flight 45
2026-05-18 14:30:01 - DEBUG - Validating passenger details
2026-05-18 14:30:02 - ERROR - NullPointerException: passengerEmail is null
                              at BookingService.validatePassengerDetails (line 145)
```

**Root cause:** Frontend sent null email → Service crashed → User got 500 error

**Fix:** Add null check in validation or in controller

---

## 20. Frontend User Interaction Flow

### 20.1 Complete User Journey (Booking Example)

```
┌─────────────────────────────────────────────────────────────────┐
│ FRONTEND (React) - What User Sees                               │
├─────────────────────────────────────────────────────────────────┤

SCREEN 1: Flight Search
├─ User sees list of flights: [Flight 1 (Delhi→Mumbai), Flight 2...]
├─ Clicks on Flight 1
└─ Navigates to Booking Page

SCREEN 2: Seat Selection
├─ User sees seat map (A1, A2... A20, B1... etc.)
├─ User clicks seats A1, A2 (selected = red)
├─ System shows: "You have selected 2 seats"
└─ Continues to Passenger Details

SCREEN 3: Passenger Details Form
├─ Main Passenger:
│  ├─ [John Doe] ← User types name
│  ├─ [john@example.com] ← User types email
│  ├─ [9876543210] ← User types phone
│  └─ [30] ← User selects age
│
├─ Additional Passenger (if 2 seats):
│  ├─ [Jane Doe]
│  ├─ [jane@example.com]
│  └─ [9876543211]
│
├─ Preferences:
│  ├─ Meal: [Vegetarian ▼]
│  ├─ ☑ Wheelchair assistance
│
└─ Validates on blur:
   ├─ Email format check (real-time error if invalid)
   ├─ Phone must be 10 digits (real-time error if invalid)
   └─ No duplicate passengers (error shown on submit)

SCREEN 4: Payment Method
├─ User chooses payment method:
│  ├─ ○ Wallet (User has ₹15000 in wallet) ← Selected
│  └─ ○ Card / UPI
│
├─ Shows: "Total Amount: ₹15,000"
└─ [Book Now] button

SCREEN 5: Processing (Loading State)
├─ Shows spinning loader: "Processing your booking..."
├─ Disables [Book Now] button (prevents double-click)
└─ Waits for backend response

SCREEN 6: Success
├─ Shows confirmation:
│  ├─ ✓ Booking Successful!
│  ├─ Booking ID: 42
│  ├─ Flight: Delhi → Mumbai
│  ├─ Seats: A1, A2
│  ├─ Amount: ₹15,000 (paid from wallet)
│  └─ Confirmation email sent to john@example.com
│
└─ Offers options: [View Booking] [Download Ticket] [New Booking]

OR

SCREEN 6: Error
├─ Shows error modal:
│  ├─ ✗ Booking Failed
│  ├─ "Invalid email format: invalid-email"
│  │ (or) "Seat A1 is already booked by another user"
│  │ (or) "Insufficient wallet balance. Required: ₹15000, Available: ₹5000"
│  └─ [Try Again] [Go Back] buttons
│
└─ Data is preserved for retry

└─────────────────────────────────────────────────────────────────┘
```

### 20.2 Frontend Code Example (React)

```javascript
// src/pages/BookingPage.jsx
import React, { useState } from 'react';
import axios from 'axios';

function BookingPage() {
    const [formData, setFormData] = useState({
        flightId: null,
        seatNumbers: [],
        passengerName: '',
        passengerEmail: '',
        passengerPhone: '',
        additionalPassengers: [],
        paymentMethod: 'WALLET',
        totalAmount: 0
    });
    
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState(null);
    const [success, setSuccess] = useState(null);
    
    // User types in form
    const handleInputChange = (e) => {
        const { name, value } = e.target;
        setFormData({ ...formData, [name]: value });
        
        // Real-time validation
        if (name === 'passengerEmail') {
            const emailRegex = /^[A-Za-z0-9+_.-]+@(.+)$/;
            if (!emailRegex.test(value)) {
                setError('Invalid email format');
            } else {
                setError(null);
            }
        }
    };
    
    // User clicks seat
    const handleSeatClick = (seat) => {
        if (formData.seatNumbers.includes(seat)) {
            setFormData({
                ...formData,
                seatNumbers: formData.seatNumbers.filter(s => s !== seat)
            });
        } else {
            setFormData({
                ...formData,
                seatNumbers: [...formData.seatNumbers, seat]
            });
        }
    };
    
    // User clicks [Book Now]
    const handleSubmit = async (e) => {
        e.preventDefault();
        
        // Frontend validation before sending
        if (!formData.passengerName) {
            setError('Passenger name is required');
            return;
        }
        if (formData.seatNumbers.length === 0) {
            setError('Please select at least one seat');
            return;
        }
        
        setLoading(true);
        setError(null);
        
        try {
            // Send request to backend
            const response = await axios.post(
                'http://api-gateway:8080/bookings',
                {
                    flightId: formData.flightId,
                    userId: localStorage.getItem('userId'),  // From login
                    seatNumbers: formData.seatNumbers,
                    passengerName: formData.passengerName,
                    passengerEmail: formData.passengerEmail,
                    passengerPhone: formData.passengerPhone,
                    totalAmount: formData.totalAmount,
                    paymentMethod: formData.paymentMethod,
                    additionalPassengers: formData.additionalPassengers
                },
                {
                    headers: {
                        'Authorization': `Bearer ${localStorage.getItem('token')}`,
                        'Content-Type': 'application/json'
                    }
                }
            );
            
            // Success response received
            setSuccess({
                bookingId: response.data.id,
                status: response.data.status,
                message: 'Booking confirmed successfully!'
            });
            
            // Show confirmation screen
            setTimeout(() => {
                navigate(`/bookings/${response.data.id}`);
            }, 2000);
            
        } catch (err) {
            // Error response received
            if (err.response?.status === 400) {
                // Bad request - validation error
                setError(err.response.data.message);
                // e.g., "Invalid passenger email format"
            } else if (err.response?.status === 402) {
                // Payment required/failed
                setError(err.response.data.message);
                // e.g., "Insufficient wallet balance"
            } else if (err.response?.status === 409) {
                // Conflict - duplicate/already booked
                setError(err.response.data.message);
                // e.g., "Seat A1 is already booked"
            } else {
                setError('Booking failed. Please try again.');
            }
        } finally {
            setLoading(false);
        }
    };
    
    return (
        <div className="booking-container">
            <h1>Book Your Flight</h1>
            
            {/* Show errors */}
            {error && <div className="error-banner">{error}</div>}
            
            {/* Show success */}
            {success && <div className="success-banner">✓ {success.message}</div>}
            
            <form onSubmit={handleSubmit}>
                <div className="section">
                    <h3>Passenger Details</h3>
                    <input
                        type="text"
                        name="passengerName"
                        placeholder="Full Name"
                        value={formData.passengerName}
                        onChange={handleInputChange}
                        required
                    />
                    <input
                        type="email"
                        name="passengerEmail"
                        placeholder="Email"
                        value={formData.passengerEmail}
                        onChange={handleInputChange}
                        required
                    />
                    <input
                        type="tel"
                        name="passengerPhone"
                        placeholder="Phone (10 digits)"
                        value={formData.passengerPhone}
                        onChange={handleInputChange}
                        maxLength="10"
                        required
                    />
                </div>
                
                <div className="section">
                    <h3>Select Seats</h3>
                    <div className="seat-map">
                        {['A1', 'A2', 'A3', 'B1', 'B2', 'B3'].map(seat => (
                            <button
                                key={seat}
                                className={`seat ${formData.seatNumbers.includes(seat) ? 'selected' : ''}`}
                                onClick={() => handleSeatClick(seat)}
                                type="button"
                            >
                                {seat}
                            </button>
                        ))}
                    </div>
                </div>
                
                <div className="section">
                    <h3>Payment Method</h3>
                    <label>
                        <input
                            type="radio"
                            name="paymentMethod"
                            value="WALLET"
                            checked={formData.paymentMethod === 'WALLET'}
                            onChange={handleInputChange}
                        />
                        Wallet
                    </label>
                    <label>
                        <input
                            type="radio"
                            name="paymentMethod"
                            value="CARD"
                            checked={formData.paymentMethod === 'CARD'}
                            onChange={handleInputChange}
                        />
                        Card
                    </label>
                </div>
                
                <button type="submit" disabled={loading}>
                    {loading ? 'Processing...' : 'Book Now'}
                </button>
            </form>
        </div>
    );
}

export default BookingPage;
```

---

## 21. Complete Data Flow: Frontend ↔ Backend

### 21.1 Data Flow Diagram

```
┌────────────────────────────────────────────────────────────────────────────────────┐
│                         COMPLETE REQUEST-RESPONSE CYCLE                            │
└────────────────────────────────────────────────────────────────────────────────────┘

USER INTERACTION (Frontend - React)
├─ User fills booking form and clicks [Book Now]
├─ JavaScript validates: name not empty, email format valid, seats selected
├─ Creates JavaScript object with booking data
└─ Sends HTTP POST request

↓↓↓ NETWORK - HTTP REQUEST ↓↓↓
POST http://api-gateway:8080/bookings
Headers:
  Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
  Content-Type: application/json

Body (JSON):
{
  "flightId": 1,
  "userId": 5,
  "seatNumbers": ["A1", "A2"],
  "passengerName": "John Doe",
  "passengerEmail": "john@example.com",
  "passengerPhone": "9876543210",
  "passengerAge": 30,
  "aadhaarNumber": "1234-5678-9012",
  "totalAmount": 15000,
  "paymentMethod": "WALLET",
  "mealPreference": "VEGETARIAN",
  "wheelchairAssistance": false,
  "additionalPassengers": [
    {
      "name": "Jane Doe",
      "email": "jane@example.com",
      "phone": "9876543211",
      "aadhaarNumber": "2345-6789-0123"
    }
  ]
}

↓↓↓ API GATEWAY (8080) ↓↓↓
├─ Receives HTTP request
├─ Extracts JWT token from Authorization header
├─ Validates JWT (checks expiry, signature)
├─ Routes request to Booking Service based on path (/bookings)
└─ Forwards request with JWT token to Booking Service

↓↓↓ BOOKING SERVICE (8082) ↓↓↓

FILE: BookingController.java
├─ @PostMapping("/bookings")
├─ public ResponseEntity<BookingResponseDto> createBooking(@RequestBody Map<String, Object> request)
├─ Receives: JSON → automatically converted to Java Map by Spring
├─ Extracts parameters:
│   ├─ flightId = 1
│   ├─ userId = 5
│   ├─ seatNumbers = ["A1", "A2"]
│   ├─ passengerName = "John Doe"
│   └─ ... other fields
│
├─ Validates request is not null
├─ Calls: bookingService.createBooking(...)
│
└─ Waits for response from Service layer

FILE: BookingService.java
├─ @Transactional
├─ public Booking createBooking(Long flightId, Long userId, List<String> seatNumbers, ...)
│
├─ STEP 1: Validate passenger details
│   ├─ Check passengerName not empty → if empty throw InvalidPassengerDetailsException
│   ├─ Check email format → if invalid throw InvalidPassengerDetailsException
│   ├─ Check phone has 10 digits → if invalid throw InvalidPassengerDetailsException
│   └─ Check passenger age 0-120 → if invalid throw InvalidPassengerDetailsException
│
├─ STEP 2: Call Flight Service (Feign Client)
│   ├─ @FeignClient(name = "flight-service")
│   ├─ Calls: flightServiceClient.validateSeatsAvailable(flightId, seatNumbers)
│   ├─ Sends HTTP POST to Flight Service (8083)
│   │   └─ Body: { "seatNumbers": ["A1", "A2"] }
│   ├─ Flight Service checks database: are seats AVAILABLE?
│   ├─ If not available → throws HttpClientErrorException (409)
│   └─ If available → returns success
│
├─ STEP 3: Lock seats temporarily
│   ├─ Calls: flightServiceClient.holdSeats(flightId, seatNumbers)
│   ├─ Flight Service updates database: AVAILABLE → HOLD
│   ├─ Creates SeatLock record with 5-minute expiry
│   └─ Returns success
│
├─ STEP 4: Create booking record
│   ├─ Creates Booking entity object
│   ├─ Sets all fields from parameters
│   ├─ Sets status = "PENDING_PAYMENT"
│   ├─ Sets createdAt = current timestamp
│   ├─ Calls: bookingRepository.save(booking)
│   │
│   └─ FILE: BookingRepository.java
│       ├─ Extends JpaRepository<Booking, Long>
│       ├─ Spring auto-generates save() method
│       ├─ Executes SQL: INSERT INTO bookings (flight_id, user_id, ...) VALUES (1, 5, ...)
│       ├─ Database returns generated ID (42)
│       └─ Returns saved Booking entity with id = 42
│
├─ STEP 5: Process payment
│   ├─ If WALLET payment:
│   │   ├─ Calls: authServiceClient.deductWallet(userId, totalAmount)
│   │   ├─ Auth Service receives: userId=5, amount=15000
│   │   ├─ Auth Service checks wallet balance in database
│   │   ├─ Deducts 15000 from wallet
│   │   ├─ Returns success OR "Insufficient balance"
│   │   │
│   │   ├─ If success:
│   │   │   ├─ Updates booking.status = "CONFIRMED"
│   │   │   ├─ Calls flightServiceClient.bookSeats() → HOLD → BOOKED
│   │   │   └─ Booking is complete
│   │   │
│   │   └─ If failure:
│   │       ├─ Throws PaymentFailedException
│   │       ├─ @Transactional creates rollback point
│   │       ├─ Database reverts: Booking DELETE, Seats HOLD → AVAILABLE
│   │       └─ Exception thrown
│   │
│   └─ If CARD payment:
│       ├─ Similar logic with Payment Service
│       └─ ... (similar flow)
│
├─ STEP 6: Send confirmation email
│   ├─ Calls: notificationServiceClient.sendBookingConfirmation(booking)
│   ├─ Notification Service receives booking details
│   ├─ Sends email to: john@example.com
│   │   Subject: "Booking Confirmation - Booking ID: 42"
│   │   Body: "You've booked Flight 1, Seats A1, A2. Amount: ₹15,000"
│   └─ Returns success
│
└─ Returns: Booking entity with all details

FILE: BookingController.java (continues)
├─ Receives Booking entity from Service
├─ Converts Booking → BookingResponseDto
│   ├─ Extracts only needed fields for response
│   ├─ Hides sensitive fields (aadhaar, internal IDs)
│   └─ DTO contains: { id: 42, flightId: 1, status: "CONFIRMED", ... }
│
├─ Creates ResponseEntity with:
│   ├─ HTTP Status: 201 CREATED
│   ├─ Body: BookingResponseDto (converted to JSON)
│   └─ Headers: Content-Type: application/json
│
└─ Sends response back

↓↓↓ NETWORK - HTTP RESPONSE ↓↓↓
HTTP/1.1 201 Created
Content-Type: application/json

Body (JSON):
{
  "id": 42,
  "flightId": 1,
  "userId": 5,
  "seatNumbers": ["A1", "A2"],
  "status": "CONFIRMED",
  "totalAmount": 15000,
  "createdAt": "2026-05-18T14:23:50Z"
}

↓↓↓ FRONTEND - REACT COMPONENT ↓↓↓
├─ axios.post() receives response
├─ response.status = 201
├─ response.data = {id: 42, status: "CONFIRMED" ...}
├─ Successfully block:
│   ├─ Show success message: "✓ Booking Successful!"
│   ├─ Display booking ID: 42
│   ├─ Navigate to: /bookings/42
│   └─ User sees confirmation screen
│
└─ User journey complete!

═══════════════════════════════════════════════════════════════════════════════════

FAILURE SCENARIO - Invalid Email
═══════════════════════════════════════════════════════════════════════════════════

Frontend sends: "passengerEmail": "invalid-email" (missing @)

↓ BOOKING SERVICE ↓
Service validates email regex: /^[A-Za-z0-9+_.-]+@(.+)$/
Email "invalid-email" does NOT match → throws InvalidPassengerDetailsException

↓ GLOBAL EXCEPTION HANDLER (@ControllerAdvice) ↓
├─ Catches InvalidPassengerDetailsException
├─ Creates ErrorResponse:
│   ├─ status: 400
│   ├─ message: "Invalid email format"
│   └─ timestamp: 2026-05-18T14:24:00Z
└─ Returns ResponseEntity with HttpStatus.BAD_REQUEST

↓ NETWORK - HTTP RESPONSE ↓
HTTP/1.1 400 Bad Request
Content-Type: application/json

Body:
{
  "status": 400,
  "message": "Invalid email format",
  "timestamp": "2026-05-18T14:24:00Z",
  "path": "/bookings"
}

↓ FRONTEND - REACT ↓
├─ axios catch block receives error
├─ err.response?.status = 400
├─ err.response.data.message = "Invalid email format"
├─ Sets error state: setError("Invalid email format")
├─ Renders error banner on page
└─ User sees red error at top: "✗ Invalid email format"

═══════════════════════════════════════════════════════════════════════════════════

FAILURE SCENARIO - Database Error (500)
═══════════════════════════════════════════════════════════════════════════════════

Unexpected NullPointerException in BookingService.java during payment processing

↓ GLOBAL EXCEPTION HANDLER ↓
├─ Catches NullPointerException
├─ Logs error: "NULL POINTER EXCEPTION at /bookings"
├─ Logs stack trace (for debugging)
├─ Creates ErrorResponse:
│   ├─ status: 500
│   ├─ message: "An unexpected error occurred"
│   └─ timestamp: current time
└─ Returns ResponseEntity with HttpStatus.INTERNAL_SERVER_ERROR

↓ NETWORK - HTTP RESPONSE ↓
HTTP/1.1 500 Internal Server Error
Body: { "status": 500, "message": "An unexpected error occurred", ... }

↓ @TRANSACTIONAL ROLLBACK ↓
├─ Exception thrown in @Transactional method
├─ Spring automatically rolls back all database changes:
│   ├─ DELETE booking record (if created)
│   ├─ Release seat locks (HOLD → AVAILABLE)
│   └─ Wallet remains unchanged
└─ No partial data left in database

↓ FRONTEND ↓
setError("An unexpected error occurred")
User sees error message and can retry

↓ DEVELOPER/MENTOR ↓
Checks logs:
2026-05-18 14:24:15 - ERROR - NULL POINTER EXCEPTION at /bookings
   at BookingService.processPayment(BookingService.java:185)
   ...stack trace...
```

### 21.2 Summary: File Flow for Booking Request

```
FRONTEND FILES:
├─ src/pages/BookingPage.jsx
│   └─ User fills form, clicks [Book Now]
│       └─ Calls: axios.post('http://api-gateway:8080/bookings', formData)
│
└─ src/api/axiosConfig.js
    └─ Interceptor adds Authorization header with JWT token

↓

API GATEWAY (8080)
├─ Routes: /bookings → http://booking-service:8082/bookings
└─ Validates JWT token

↓

BACKEND FILES (Booking Service):
├─ BookingController.java (@PostMapping "/bookings")
│   ├─ Receives JSON → converts to Map
│   ├─ Calls: bookingService.createBooking(...)
│   └─ Returns: ResponseEntity<BookingResponseDto>
│
├─ BookingService.java
│   ├─ Validates all inputs
│   ├─ Calls FlightServiceClient (interservice)
│   ├─ Calls AuthServiceClient (interservice)
│   ├─ Calls PaymentServiceClient (interservice)
│   ├─ Calls NotificationServiceClient (interservice)
│   └─ Persists to database via Repository
│
├─ BookingRepository.java
│   └─ Executes: bookingRepository.save(booking)
│       └─ SQL: INSERT INTO bookings ... (via JPA)
│
├─ GlobalExceptionHandler.java
│   └─ Catches exceptions, returns ErrorResponse
│
└─ Database (MySQL)
    ├─ Inserts into bookings table
    ├─ Inserts into booking_passenger table (if more passengers)
    ├─ Creates seat_lock records
    └─ Returns generated booking ID

↓

RESPONSE JSON → FRONTEND
├─ Status: 201 CREATED (or 400/402/409/500)
└─ Body: { "id": 42, "status": "CONFIRMED", ... }

↓

FRONTEND (React)
├─ Receives response
├─ If success (201):
│   ├─ Show confirmation screen
│   ├─ Store bookingId
│   └─ Navigate to /bookings/42
│
└─ If error (400/402/409/500):
    ├─ Extract error message
    ├─ Show error banner
    └─ Keep form data for retry
```

### 21.3 Where Each File is Located

```
Frontend (React):
├─ src/pages/BookingPage.jsx ← User interaction form
├─ src/components/PassengerForm.jsx ← Passenger input form
├─ src/components/SeatSelector.jsx ← Seat selection UI
├─ src/api/axiosConfig.js ← HTTP client with JWT headers
└─ src/styles/BookingPage.css ← Styling

Backend (Booking Service - Java Spring Boot):
├─ controller/BookingController.java ← API endpoint (@PostMapping)
├─ service/BookingService.java ← Business logic
├─ model/Booking.java ← Entity (maps to database)
├─ model/BookingPassenger.java ← Entity for additional passengers
├─ repository/BookingRepository.java ← Database operations
├─ client/FlightServiceClient.java ← Calls Flight Service
├─ client/AuthServiceClient.java ← Calls Auth Service
├─ client/PaymentServiceClient.java ← Calls Payment Service
├─ client/NotificationServiceClient.java ← Calls Notification Service
├─ dto/BookingRequestDto.java ← Request data structure
├─ dto/BookingResponseDto.java ← Response data structure
├─ exception/InvalidPassengerDetailsException.java ← Custom exception
├─ exception/PaymentFailedException.java ← Custom exception
├─ config/GlobalExceptionHandler.java ← Error handling
└─ application.properties ← Configuration (DB connection, logging)
```

---

## 22. Final Interview Tips

✅ **Always explain with flow**: Frontend → Controller → Service → Repository → Database → Response

✅ **Use Booking Service as example** for any question

✅ **Know the complete booking flow** - this is the foundation for 70% of questions

✅ **Be confident about:**
- Why layered architecture?
- Why @Transactional?
- Why microservices?
- Database schema design

✅ **Have code snippets ready** - Be prepared to open BookingService.java and explain specific lines

✅ **Mention constraints**: "We validate passenger details. If invalid, we throw InvalidPassengerDetailsException and return 400 Bad Request."

✅ **Stress on failure handling**: "If payment fails, transaction rolls back - seats are released, booking is not created, wallet is unchanged."

✅ **Ask clarifying questions if stuck**: "Can you clarify if you're asking about the booking flow or validation logic?"

✅ **Explain logging**: "We use log levels: DEBUG for detailed info, INFO for important events, ERROR for exceptions. Helps us debug issues quickly."

✅ **Mention exception handling**: "We use @ControllerAdvice for global exception handling. Any exception is caught, logged, and returned as JSON with appropriate HTTP status."

---

✅ **Always explain with flow**: Frontend → Controller → Service → Repository → Database → Response

✅ **Use Booking Service as example** for any question

✅ **Know the complete booking flow** - this is the foundation for 70% of questions

✅ **Be confident about:**
- Why layered architecture?
- Why @Transactional?
- Why microservices?
- Database schema design

✅ **Have code snippets ready** - Be prepared to open BookingService.java and explain specific lines

✅ **Mention constraints**: "We validate passenger details. If invalid, we throw InvalidPassengerDetailsException and return 400 Bad Request."

✅ **Stress on failure handling**: "If payment fails, transaction rolls back - seats are released, booking is not created, wallet is unchanged."

✅ **Ask clarifying questions if stuck**: "Can you clarify if you're asking about the booking flow or validation logic?"

---

