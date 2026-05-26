# Database map for Skyline Airways

This project uses **two ways** to create or update database tables:

1. **Flyway SQL migrations** in `backend/db-migration/src/main/resources/db/migration`
2. **JPA/Hibernate auto schema update** from the `@Entity` classes in each service, because several services use `spring.jpa.hibernate.ddl-auto: update`

## Important note
There is one naming mismatch in the codebase:
- **Flyway migration** creates `flight_seat_classes` and `flight_seat_classes_seats`
- **flight-service JPA entities** map to `seat_classes` and `seat_class_seats`

So, depending on which module actually starts first and which schema is already present, the real table names may differ.

---

## 0) How Flyway Migrations are Executed

### File: `backend/db-migration/src/main/java/com/skylineairways/dbmigration/FlywayMigrationRunner.java`

This Java class is responsible for running all the SQL migration files. Here's a line-by-line explanation:

```java
package com.skylineairways.dbmigration;
```
- Package declaration: this class belongs to the `dbmigration` package

```java
import javax.sql.DataSource;
```
- Imports `DataSource` class - this handles the database connection

```java
import org.flywaydb.core.Flyway;
```
- Imports the `Flyway` class - this is the library that runs the SQL migrations

```java
import org.springframework.boot.CommandLineRunner;
```
- Imports `CommandLineRunner` - an interface that Spring calls automatically when the app starts

```java
import org.springframework.beans.factory.annotation.Value;
```
- Imports `@Value` annotation - reads values from `application.yml` config file

```java
import org.springframework.stereotype.Component;
```
- Imports `@Component` annotation - tells Spring to manage this class automatically

```java
@Component
```
- This annotation makes Spring create an instance of this class automatically at startup
- Spring will add it to the application context

```java
public class FlywayMigrationRunner implements CommandLineRunner {
```
- The class implements `CommandLineRunner`
- This interface forces the class to have a `run()` method that gets called during app startup

```java
    private final DataSource dataSource;
    private final String locations;
```
- Two class variables:
  - `dataSource`: database connection pool
  - `locations`: path to the SQL migration files (like `classpath:db/migration`)

```java
    public FlywayMigrationRunner(
            DataSource dataSource,
            @Value("${app.flyway.locations:classpath:db/migration}") String locations) {
```
- Constructor that Spring calls to create this class
- **`DataSource dataSource`**: Spring provides this automatically (from MySQL connection config)
- **`@Value("${app.flyway.locations:classpath:db/migration}")`**: reads the value from `application.yml`
  - Looks for `app.flyway.locations` property
  - If not found, defaults to `classpath:db/migration` (the SQL files folder)

```java
        this.dataSource = dataSource;
        this.locations = locations;
```
- Stores the values in class variables for later use

```java
    @Override
    public void run(String... args) {
```
- This method is called automatically by Spring Boot when the app starts
- The method from the `CommandLineRunner` interface is overridden

```java
        Flyway flyway = Flyway.configure()
                .dataSource(dataSource)
                .locations(locations)
                .baselineOnMigrate(true)
                .baselineVersion("0")
                .load();
```
- Creates a `Flyway` object with configuration:
  - **`.dataSource(dataSource)`**: tells Flyway how to connect to MySQL
  - **`.locations(locations)`**: tells Flyway where the SQL files are (e.g., `db/migration` folder)
  - **`.baselineOnMigrate(true)`**: if the database already has data from before Flyway was used, this sets a baseline so Flyway doesn't try to reapply old migrations
  - **`.baselineVersion("0")`**: sets baseline version to 0 (meaning migrations starting from V1)
  - **`.load()`**: actually creates the Flyway object with all these settings

```java
        flyway.repair();
```
- Repairs any failed migrations in the database
- Checks the `flyway_schema_history` table and fixes any broken records
- This is important if a migration partially failed and left the database in a bad state

```java
        flyway.migrate();
```
- Runs all pending migrations
- Scans the `db/migration` folder for SQL files like `V1__create_tables.sql`, `V2__create_booking_passengers_table.sql`, etc.
- For each new file not yet recorded in `flyway_schema_history`, it runs the SQL and records that it was executed
- If V1, V2, V3 are already executed, this only runs V4, V5, etc. (whichever are new)

### Summary

When the `db-migration` service starts:
1. Spring creates an instance of `FlywayMigrationRunner`
2. Spring calls the `run()` method
3. `run()` connects to MySQL using the DataSource
4. `run()` finds all SQL files in `backend/db-migration/src/main/resources/db/migration`
5. `run()` repairs any broken migrations
6. `run()` executes all new migrations (ones not yet in `flyway_schema_history`)
7. The database tables are now created/updated

This is the **ONLY** way the `db-migration` service creates tables. The other services (auth-service, booking-service, etc.) in their own microservices DO NOT have Flyway—they create tables through JPA/Hibernate's `ddl-auto: update` setting.

---

## 1) Tables created by Flyway migrations

### `backend/db-migration/src/main/resources/db/migration/V1__create_ t ables.sql`

| Table | Primary key | Foreign keys / references | Connects to |
|---|---|---|---|
| `users` | `id` | none | parent table for users |
| `admins` | `id` | none | admin users |
| `flights` | `id` | none | parent table for flight-related records |
| `flight_seat_classes` | `(flight_id, class_order)` | `flight_id` → `flights.id` | each seat class belongs to one flight |
| `flight_seat_classes_seats` | `(flight_id, class_order, seat_order)` | `(flight_id, class_order)` → `flight_seat_classes(flight_id, class_order)` | seats inside a specific flight seat class |
| `bookings` | `id` | `user_id` → `users.id`, `flight_id` → `flights.id` | booking belongs to one user and one flight |
| `booking_seat_numbers` | `(booking_id, seat_numbers_order)` | `booking_id` → `bookings.id` | seat numbers for a booking |
| `seat_locks` | `id` | `flight_id` → `flights.id`, `user_id` → `users.id` | temporary seat locks for a user on a flight |
| `payments` | `id` | `booking_id` → `bookings.id` | payment belongs to a booking |
| `notifications` | `id` | `user_id` → `users.id` | notification belongs to a user |

### `backend/db-migration/src/main/resources/db/migration/V2__create_booking_passengers_table.sql`

| Table | Primary key | Foreign keys / references | Connects to |
|---|---|---|---|
| `booking_passengers` | `id` | `booking_id` → `bookings.id` | passengers for one booking |

Unique constraints in this file:
- `(booking_id, email)`
- `(booking_id, phone)`
- `(booking_id, aadhaar_number)`
- `(booking_id, passport_number)`

### `backend/db-migration/src/main/resources/db/migration/V3__add_wallets_table.sql`

| Table | Primary key | Foreign keys / references | Connects to |
|---|---|---|---|
| `wallets` | `id` | `user_id` → `users.id` | one wallet per user |

---

## 2) Tables created or updated by JPA/Hibernate entities

### `backend/auth-service/src/main/java/com/skylineairways/auth/model/User.java`
- Table: `users`
- Primary key: `id`
- Foreign keys: none in the entity
- Notes: maps to the main user table

### `backend/auth-service/src/main/java/com/skylineairways/auth/model/AdminUser.java`
- Table: `admins`
- Primary key: `id`
- Foreign keys: none

### `backend/auth-service/src/main/java/com/skylineairways/auth/model/Flight.java`
- Table: `flights`
- Primary key: `id`
- Foreign keys: none in the entity
- Notes: contains basic flight fields and an `@ElementCollection` for `seatClasses`

### `backend/auth-service/src/main/java/com/skylineairways/auth/model/Booking.java`
- Table: `bookings`
- Primary key: `id`
- Foreign keys: logical links through `flightId` and `userId`
- Connects to:
  - `flights.id`
  - `users.id`

### `backend/auth-service/src/main/java/com/skylineairways/auth/model/SeatLock.java`
- Table: `seat_locks`
- Primary key: `id`
- Foreign keys: logical links through `flightId` and `userId`
- Connects to:
  - `flights.id`
  - `users.id`

### `backend/auth-service/src/main/java/com/skylineairways/auth/model/Wallet.java`
- Table: `wallets`
- Primary key: `id`
- Foreign key: `user_id` → `users.id`
- Connects to: one user has one wallet

---

### `backend/booking-service/src/main/java/com/skylineairways/booking/model/Booking.java`
- Table: `bookings`
- Primary key: `id`
- Foreign keys: logical links through `flightId` and `userId`
- Connects to:
  - `flights.id`
  - `users.id`
- Also has a one-to-many relationship with `booking_passengers`

### `backend/booking-service/src/main/java/com/skylineairways/booking/model/BookingPassenger.java`
- Table: `booking_passengers`
- Primary key: `id`
- Foreign key: `booking_id` → `bookings.id`
- Connects to: one booking has many passengers

### `backend/booking-service/src/main/java/com/skylineairways/booking/model/SeatLock.java`
- Table: `seat_locks`
- Primary key: `id`
- Foreign keys: logical links through `flightId` and `userId`
- Connects to:
  - `flights.id`
  - `users.id`

---

### `backend/flight-service/src/main/java/com/skylineairways/flight/model/Flight.java`
- Table: `flights`
- Primary key: `id`
- Foreign keys: none directly in the entity
- Connects to: `seat_classes` through the `SeatClass.flight` relationship

### `backend/flight-service/src/main/java/com/skylineairways/flight/model/SeatClass.java`
- Table: `seat_classes`
- Primary key: `id`
- Foreign key: `flight_id` → `flights.id`
- Connects to:
  - one flight
  - many seats in `seat_class_seats`

### `backend/flight-service/src/main/java/com/skylineairways/flight/model/Seat.java`
- Not a standalone table
- Stored as an embeddable inside `seat_class_seats`
- Columns belong to the seat collection table

---

### `backend/payment-service/src/main/java/com/skylineairways/payment/model/Payment.java`
- Table: `payments`
- Primary key: `id`
- Foreign key: `bookingId` / `booking_id` → `bookings.id`
- Connects to: one booking has one or more payment records depending on business logic

---

### `backend/notification-service/src/main/java/com/skylineairways/notification/model/Notification.java`
- Table: `notifications`
- Primary key: `id`
- Foreign keys: none in the current entity
- Notes: the Flyway migration version of this table includes `user_id` → `users.id`, but the current entity uses fields like `recipientEmail`, `subject`, `message`, `type`, and `status`

---

## 3) Quick relationship summary

| Parent table | Child table(s) | Relationship |
|---|---|---|
| `users` | `bookings`, `seat_locks`, `wallets`, `notifications` | one user can have many bookings/locks/notifications, one wallet |
| `flights` | `bookings`, `seat_locks`, `flight_seat_classes` / `seat_classes` | one flight can have many bookings, locks, and seat classes |
| `bookings` | `booking_seat_numbers`, `booking_passengers`, `payments` | one booking can have many seat numbers, passengers, and payment rows |
| `flight_seat_classes` or `seat_classes` | `flight_seat_classes_seats` or `seat_class_seats` | one seat class can have many seats |

---

## 4) Best place to check first

If you want to know where a table comes from, check in this order:

1. `backend/db-migration/src/main/resources/db/migration`
2. The matching `@Entity` class in the service module
3. The service `application.yml` for `ddl-auto: update`

---

## 5) Short answer

Yes, tables are created from both:
- **SQL migrations** for the shared schema
- **JPA entity classes** for service-specific schema updates

The most important table relationships are:
- `bookings.user_id` → `users.id`
- `bookings.flight_id` → `flights.id`
- `seat_locks.user_id` → `users.id`
- `seat_locks.flight_id` → `flights.id`
- `wallets.user_id` → `users.id`
- `payments.booking_id` → `bookings.id`
- `booking_passengers.booking_id` → `bookings.id`
- `notifications.user_id` → `users.id`
- `seat_classes.flight_id` → `flights.id`
- `seat_class_seats.seat_class_id` → `seat_classes.id`
