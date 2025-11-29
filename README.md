# Event-Driven Microservices Starter (Spring Boot + Kafka + Outbox + Saga)

This starter contains three Spring Boot services (Order, Inventory, Payment) wired together with Apache Kafka.
It demonstrates the Outbox pattern, basic choreography saga, retries/DLQ setup, and idempotency.

## Requirements
- JDK 17+
- Maven 3.9+
- Docker (for Kafka via docker-compose)
- (Optional) PostgreSQL if running each service locally with a DB, otherwise use Docker for DBs

## Quick Start (Dev)
1) Start Kafka:
```bash
cd infra && docker compose up -d
```
This launches Zookeeper + Kafka and creates topics on first start (manual commands are in `infra/kafka-topics.md`).

2) Run services (in 3 terminals):
```bash
cd order-service && ./mvnw spring-boot:run
cd inventory-service && ./mvnw spring-boot:run
cd payment-service && ./mvnw spring-boot:run
```
Each service listens on:
- Order: http://localhost:8081
- Inventory: http://localhost:8082
- Payment: http://localhost:8083

3) Create an order:
```bash
curl -X POST http://localhost:8081/orders -H "Content-Type: application/json" -d '{
  "items":[{"sku":"SKU1","qty":2}],
  "totalAmount": 123.45
}'
```
Watch logs: Inventory reserves, Payment succeeds, Order confirms.

## What’s included
- **Spring Kafka** producers/consumers
- **Outbox table** + scheduled dispatcher
- **Idempotency** store (processed events table)
- **Retry & DLQ** using Spring Kafka DefaultErrorHandler
- **Actuator + Micrometer** hooks ready for Prometheus
- **Docker Compose** for Kafka
- **Dockerfiles** for services

## Notes
- For simplicity, persistence is H2 (file) by default; switch to Postgres by updating `application.yml` and dependencies.
- Topics: `order.events`, `inventory.events`, `payment.events`. DLQs are suffixed with `.DLT`.
- Use the aggregate ID as the Kafka key for ordering per aggregate.
