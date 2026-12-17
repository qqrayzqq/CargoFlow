# CargoFlow

A Spring GraphQL API for managing shipments and carriers. Shippers can create shipments, get price estimates and track deliveries. Managers assign carriers and update shipment status. Anyone with a tracking number can see the route between cities and the status history.

**Frontend:** [cargoflow-frontend](https://github.com/qqrayzqq/CargoFlow-frontend)

---

## Getting Started

Use JDK 21, Docker with Compose v2 and OpenSSL. Start Docker and make sure ports `5433` (PostgreSQL), `9201` (Elasticsearch) and `8080` (API) are free. The repository includes the Maven Wrapper.

```bash
git clone https://github.com/qqrayzqq/CargoFlow.git
cd CargoFlow
export JWT_SECRET="$(openssl rand -base64 32)"
export JWT_EXPIRATION=86400000
./mvnw spring-boot:run
```

Both JWT settings are required. The command generates a local signing key and sets the token lifetime to 24 hours in milliseconds. Run the exports again in a new shell. If you change the key, log in again to get a new token. Keep the key out of Git.

Spring Boot starts PostgreSQL 17 and Elasticsearch 9 through Docker Compose. Liquibase applies the database migrations automatically. The jOOQ sources in `src/generated/java` are checked in, so the first build needs no code generation.

- Check [Actuator health](http://localhost:8080/actuator/health) for `UP` after startup.
- Open [GraphiQL](http://localhost:8080/graphiql) in the default `local` profile and try the [examples](#graphql-examples). HTTP clients can send `POST /graphql` with `Content-Type: application/json`.
- Stop the application with Ctrl+C. The PostgreSQL volume keeps your local data. Run `./mvnw spring-boot:run` again in the same shell to restart.

Use this configuration for local development on a trusted machine. The Compose file exposes database ports and disables Elasticsearch authentication.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.0.5 |
| API | Spring GraphQL |
| Database | PostgreSQL + jOOQ (no JPA/Hibernate) |
| Migrations | Liquibase |
| Search | Elasticsearch 9 (full-text autocomplete) |
| Security | Spring Security + JWT (stateless) |
| Infrastructure | Docker Compose (auto-start) |
| Observability | Spring Boot Actuator (`/actuator/health`, metrics) |
| Testing | JUnit Jupiter, Mockito, Spring Boot Test |
| CI | GitHub Actions |

> The repositories use jOOQ for explicit SQL joins and record mapping. GraphQL `@BatchMapping` loads parcels and events in batches when a query returns multiple shipments.

---

## Features

- **Auth** — register and login with JWT token response
- **Role hierarchy** — `ADMIN` → `MANAGER` → `SHIPPER`, with method-level authorization on protected operations
- **Shipment lifecycle** — create, track by number, assign carrier, update status, cancel; every status change creates a timestamped event (shipment timeline)
- **Carrier management** — create, deactivate, and reactivate carriers
- **Price calculation** — great-circle distance from Nominatim coordinates, chargeable weight and a fragile surcharge
- **Address autocomplete** — Elasticsearch `search_as_you_type` with full-text search
- **Event-driven indexing** — addresses indexed to ES after commit via `@TransactionalEventListener`
- **Pagination** — `getAllShipments(page, size)` with jOOQ `LIMIT/OFFSET`
- **Observability** — `/actuator/health` with component details (DB, ES, disk)
- **Global error handling** — `NOT_FOUND`, `BAD_REQUEST`, `UNAUTHORIZED`, `INTERNAL_ERROR` mapped to GraphQL `errors[]` via `@GraphQlExceptionHandler`

---

## Architecture

```mermaid
graph TD
    Client -->|HTTP + JWT Bearer| GraphQL[GraphQL Layer<br/>QueryMapping / MutationMapping]
    GraphQL -->|delegates| Service[Service Layer<br/>Transactional, business logic]
    Service -->|SQL via DSLContext| Repository[Repository Layer<br/>jOOQ, manual mapping]
    Service -->|HTTP, rate-limited| Nominatim[Nominatim API<br/>OpenStreetMap geocoding]
    Repository --> PostgreSQL[(PostgreSQL)]
    Service -->|ApplicationEvent after commit| ESListener[AddressIndexListener<br/>TransactionalEventListener]
    ESListener --> Elasticsearch[(Elasticsearch 9)]
    Client -->|no auth| Actuator[actuator/health]
```

---

## Shipment Status State Machine

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PICKED_UP
    PICKED_UP --> IN_TRANSIT
    IN_TRANSIT --> AT_HUB
    AT_HUB --> OUT_FOR_DELIVERY
    OUT_FOR_DELIVERY --> DELIVERED
    OUT_FOR_DELIVERY --> FAILED_ATTEMPT
    FAILED_ATTEMPT --> OUT_FOR_DELIVERY
    FAILED_ATTEMPT --> RETURNED

    CREATED --> CANCELLED
    PICKED_UP --> CANCELLED
    IN_TRANSIT --> CANCELLED
    AT_HUB --> CANCELLED
    OUT_FOR_DELIVERY --> CANCELLED
    FAILED_ATTEMPT --> CANCELLED

    DELIVERED --> [*]
    CANCELLED --> [*]
    RETURNED --> [*]
```

---

## Request Flow

```mermaid
sequenceDiagram
    participant Client
    participant JwtFilter
    participant GraphQL
    participant Service
    participant DB

    Client->>JwtFilter: POST /graphql + Bearer token
    JwtFilter->>JwtFilter: validate JWT, set SecurityContext
    JwtFilter->>GraphQL: forward request
    GraphQL->>GraphQL: @PreAuthorize check
    GraphQL->>Service: call service method
    Service->>DB: jOOQ query (DSLContext)
    DB-->>Service: result
    Service-->>GraphQL: domain object
    GraphQL-->>Client: JSON response
```

---

## Price Calculation

CargoFlow estimates the price in USD using a simplified air freight model.

1. On creation, the server geocodes both addresses using [Nominatim](https://nominatim.openstreetmap.org) and stores the coordinates in PostgreSQL.
2. It calculates the great-circle distance in kilometres using the haversine formula.
3. For each parcel, it takes the greater of the actual weight in kg and the volumetric weight (`width × height × length / 5000`, dimensions in cm). It sums these weights across the shipment.
4. It multiplies the total by the distance and the configured rate (default `0.01` per kg·km). If any parcel is fragile, the entire price is multiplied by `1.5`.

---

## GraphQL Examples

Run one operation at a time in GraphiQL. If a response contains `errors`, check the error message even if the HTTP status is 200.

### Register or log in

Register once with the following local test account. New users have the `SHIPPER` role.

```graphql
mutation {
  register(input: {
    username: "john_doe"
    email: "john@example.com"
    password: "secret123"
    fullName: "John Doe"
  })
}
```

If the account already exists, log in instead.

```graphql
mutation {
  login(input: { email: "john@example.com", password: "secret123" })
}
```

Both operations return a token string. In GraphiQL, open **Headers** and replace `<token>` with the returned value.

```json
{ "Authorization": "Bearer <token>" }
```

### Create a shipment

This step sends both addresses to the public Nominatim service. It requires internet access. Use public example addresses and avoid sending personal data. Save the returned `id` and `trackingNumber` for the next queries. The initial status is `CREATED`.

```graphql
mutation {
  createShipment(input: {
    fromAddress: { country: "DE", zip: "10115", city: "Berlin", street: "Unter den Linden", buildingNumber: "1" }
    toAddress:   { country: "IT", zip: "00100", city: "Rome", street: "Via del Corso", buildingNumber: "10" }
    parcels: [{ weight: 2.5, width: 30.0, height: 20.0, length: 40.0, isFragile: false }]
  }) {
    id
    trackingNumber
    status
  }
}
```

### Get shipment price (authenticated)

Replace `1` with the returned shipment ID. For this parcel the chargeable weight is 4.8 kg. The Berlin–Rome example costs approximately 57 USD, depending on the coordinates returned by Nominatim.

```graphql
query {
  shipmentPrice(id: 1)
}
```

### Track a shipment (no auth required)

Replace `A1B2C3D4E5F6` with the returned tracking number. To test public access, set the headers to `{}`. The response includes the two cities and timestamped status changes.

```graphql
query {
  getShipmentByTrackingNumber(trackingNumber: "A1B2C3D4E5F6") {
    trackingNumber
    status
    fromAddress { city }
    toAddress { city }
    events { status createdAt }
  }
}
```

### Address autocomplete (Elasticsearch)

Restore the `Authorization` header. The Berlin address should appear after Elasticsearch refreshes its index. If the result is empty immediately after creation, retry after a few seconds.

```graphql
query {
  searchAddresses(query: "Ber") {
    id
    city
    street
  }
}
```

---

## Security Model

The `/graphql` endpoint accepts anonymous requests for `register`, `login` and `getShipmentByTrackingNumber`. Protected operations require `Authorization: Bearer <token>`. Public tracking omits parcel details, street addresses and internal comments.

| Role | Access |
|---|---|
| `SHIPPER` | Create shipments, view own shipments, cancel, get price |
| `MANAGER` | Shipper permissions plus viewing all shipments, creating and assigning carriers, and updating status |
| `ADMIN` | Manager permissions plus activating or deactivating carriers and deactivating users |

---

## Testing

The integration tests need PostgreSQL and the JWT settings. Spring Boot does not start Compose for the test suite. From the repository root, with the application stopped, run the following in a fresh shell.

```bash
export JWT_SECRET="$(openssl rand -base64 32)"
export JWT_EXPIRATION=86400000
docker compose up -d --wait postgres
./mvnw test
docker compose stop postgres
```

If the application is already running, keep its database running and use just the two exports and `./mvnw test` in another terminal. The Spring context and repository tests mock the Elasticsearch repository. The other tests cover shipment and parcel services, price calculation and resolver delegation.

GitHub Actions runs the tests on pull requests and pushes to `master` and `develop`.

### Regenerating jOOQ sources

Only regenerate after a schema change. Start the application first so Liquibase migrates PostgreSQL. With the database still running, use another terminal in the repository root.

```bash
./mvnw generate-sources -Pcodegen
```

Review changes under `src/generated/java` before committing them.

---

## Database Schema

Liquibase manages the schema. Core tables include the following.

```
users ──────────────► shipments ──► parcels
                          │
              ┌───────────┴───────────┐
              ▼                       ▼
        from_address            to_address
         (addresses)            (addresses)
              │                       │
              └─── lat/lon stored ────┘
                   for price calc

shipments ──► shipment_events
shipments ──► carriers  (nullable — carrier assigned later)
```

---

## What I Learned Building This

- Writing complex SQL with jOOQ manually (multi-table LEFT JOINs, aliased self-joins, manual record mapping)
- Configuring stateless JWT authentication with Spring Security
- Integrating a third-party geocoding API (Nominatim) with rate limiting
- Implementing domain pricing logic with BigDecimal (haversine + volumetric weight)
- Indexing addresses in Elasticsearch after the database transaction commits
- Structuring a GraphQL API with role-based access control at the resolver level
- Writing tests at multiple layers: unit, integration, and resolver level
