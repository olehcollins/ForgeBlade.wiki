# ForgeBlade – Employee & Operations Management API

Welcome to **ForgeBlade**, a backend-first **Employee and Operations Management System** built using modern **.NET architecture principles**.

This project exists to strengthen my advanced backend engineering skills and demonstrate enterprise-level API development practices such as:

- Clean Architecture
- Domain-Driven Design (DDD)
- CQRS using MediatR
- JWT Authentication and RBAC
- Containerisation with Docker
- Automated CI/CD with GitHub Actions
- Cloud deployment on Azure Container Apps

ForgeBlade is designed to be a **portfolio-quality backend API** that can realistically support a small-to-medium sized business.

---

## 🎯 Project Purpose

ForgeBlade is being developed to:

- Improve advanced C# and .NET engineering ability
- Build a real-world scalable backend system
- Apply patterns used in professional enterprise environments
- Produce a live cloud-hosted API that employers can view and test

This is not a simple CRUD demo — ForgeBlade is intended to simulate real operational systems.

---

## 🧱 Features (Current + Planned)

### Current
- JWT authentication
- Swagger UI for API documentation
- Health checks
- Clean Architecture structure
- CQRS implemented using MediatR
- GitHub Actions CI/CD pipeline
- Docker container build + push
- Azure Container Apps deployment

### Planned
- Employee management
- Job role management
- Shift scheduling
- Holiday booking system
- Audit logging
- Event-driven notifications (emails)
- Production-grade validation and monitoring

---

## 🏗 Architecture Summary

ForgeBlade follows a layered structure:

- **Domain**: Entities, value objects, domain events
- **Application**: CQRS handlers, interfaces, business logic orchestration
- **Infrastructure**: persistence, external services, repositories
- **API**: controllers, authentication, HTTP concerns

This ensures the project is maintainable, testable, and scalable.

---

## 🚀 Deployment Summary

ForgeBlade is deployed using a fully automated CI/CD workflow.

On each successful commit to `main`:

1. Unit tests run
2. Application is built
3. Docker image is created
4. Image is pushed to Azure Container Registry (ACR)
5. Azure Container Apps pulls and deploys the latest image automatically

---

## 📌 Wiki Navigation

- [Architecture](Architecture)
- [Domain Model](Domain-Model)
- [CQRS & MediatR](CQRS-and-MediatR)
- [Authentication & Authorisation](Authentication-and-Authorisation)
- [CI/CD Pipeline](CI-CD-Pipeline)
- [Docker & Containerisation](Docker-and-Containerisation)
- [Deployment (Azure)](Deployment-Azure)
- [Testing Strategy](Testing-Strategy)
- [Roadmap](Roadmap)

---

## 🔗 Links

- **GitHub Repository**: *https://github.com/olehcollins/ForgeBlade*
- **Live API URL**: *(add link here)*
- **Swagger UI**: *(add link here)*

---

## 📣 Author

This project is maintained by **Oleh Collins** as part of my professional backend development growth journey.
