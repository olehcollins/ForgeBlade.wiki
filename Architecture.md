# Architecture

ForgeBlade is designed using **Clean Architecture**, supported by **Domain-Driven Design (DDD)** and **CQRS** patterns.

The goal is to produce a backend that is:

- maintainable
- testable
- scalable
- secure
- enterprise-aligned

---

## 🧱 Clean Architecture Overview

ForgeBlade follows the Clean Architecture rule:

> Dependencies always point inwards.

Meaning:

- Domain has no dependencies on anything.
- Application depends only on Domain.
- Infrastructure depends on Application.
- API depends on Application and Infrastructure.

---

## 📦 Layer Breakdown

### Domain Layer
The Domain layer contains the business core.

Includes:
- Entities (Employee, Shift, JobRole, etc.)
- Value Objects
- Domain Events
- Domain rules and validation

This layer must remain free from:
- database code
- framework code
- HTTP concerns

---

### Application Layer
The Application layer contains use cases and orchestration logic.

Includes:
- CQRS commands and queries
- MediatR handlers
- validation logic
- interfaces for persistence (repositories)
- interfaces for external services

This layer defines **what the system does**.

---

### Infrastructure Layer
The Infrastructure layer contains external implementations.

Includes:
- database access
- repository implementations
- integrations (email services, external APIs)
- caching, logging providers

This layer defines **how the system is technically executed**.

---

### API Layer
The API layer is responsible for HTTP.

Includes:
- controllers / endpoints
- authentication middleware
- Swagger configuration
- exception handling middleware

Controllers should contain minimal logic and should delegate work to the Application layer.

---

## 🔁 Request Flow

A typical API request flows like this:

1. API Controller receives HTTP request
2. Controller sends a CQRS request through MediatR
3. Application handler processes business logic
4. Handler uses interfaces to call infrastructure dependencies
5. Infrastructure performs database calls
6. Handler returns result to controller
7. Controller returns HTTP response

---

## 🧠 Why This Architecture?

This design ensures:

- Business logic stays protected
- Infrastructure can be swapped without rewriting logic
- Unit testing is easier (mock interfaces)
- The system scales without becoming a “spaghetti API”

---

## 📌 Key Benefits

| Benefit | Why it matters |
|--------|----------------|
| Testability | business logic can be tested without database |
| Maintainability | clear separation of responsibility |
| Scalability | CQRS enables clean expansion |
| Security | authentication isolated from domain logic |
| Flexibility | infrastructure can be replaced easily |

---

## 🏁 Conclusion

ForgeBlade’s architecture is designed to reflect modern backend engineering standards used in real companies, rather than simple tutorial-level API structure.