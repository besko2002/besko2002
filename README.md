# Hi, I'm Adham 👋

I'm a junior backend developer based in Cairo, Egypt. I mainly work with **Java and Spring Boot**, and I'm looking for a junior backend role.

I learn by building projects and working through the problems that come up along the way: two people booking the same seat, a payment arriving after an order is cancelled, or a message being delivered twice. I like figuring out how to handle those cases and writing tests to check the behavior.

**Stack:** Java 21 · Spring Boot · PostgreSQL · Apache Kafka · Redis · Docker · JUnit / Testcontainers · React + TypeScript · PHP/Laravel · Python/Flask

## Projects

| Project | What I worked on |
|---|---|
| [**Order Processing Microservices**](https://github.com/besko2002/order-processing-microservices) | An order flow across six Spring Boot services using **Kafka**. I worked on Saga compensation, a transactional outbox, idempotent consumers, Stripe checkout, and a JWT gateway with Redis rate limiting. Includes Prometheus/Grafana/Jaeger, 463 backend tests with Testcontainers, and 98 frontend tests. |
| [**Movie Reservation System**](https://github.com/besko2002/movie-reservation-system) | A cinema booking REST API built as a modular monolith. Timed seat holds and a PostgreSQL partial unique index prevent double-booking; signature-verified Stripe webhooks confirm payments and trigger refunds when needed. |
| [**HR Management System**](https://github.com/besko2002/hr-management-system) | A Spring Boot + React HR platform with recursive CTEs for the org hierarchy, manager-scoped leave approvals, and an idempotent monthly payroll engine. Payroll uses `BigDecimal` and immutable payslip snapshots, with PDF and Excel exports. |
| [**School Gradebook**](https://github.com/besko2002/school-gradebook) | A Laravel + PostgreSQL school portal with role-based access, CSV roster import with dry-run validation, term rollover that preserves history, audited grade revisions, and 115 automated tests. |
| [**Image Colorization**](https://github.com/besko2002/full-stack-image-colorization) | A Flask + PyTorch backend for colorizing black-and-white photos, with JWT authentication and access-controlled uploads and results. Inference requires a separately supplied trained checkpoint; setup details are in the README. |

## Contact

- **Email:** [eadham517@gmail.com](mailto:eadham517@gmail.com)
