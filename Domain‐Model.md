# Domain Model

ForgeBlade is built using **Domain-Driven Design (DDD)** principles.

The goal of the domain model is to represent the real business system accurately using:

- entities
- aggregates
- value objects
- domain events
- business rules

---

## 🧠 Ubiquitous Language

ForgeBlade uses business terminology consistently.

Examples:
- Employee
- Manager
- Shift
- Holiday Request
- Job Role
- Approval
- Operational Scheduling

This prevents confusion and improves maintainability.

---

## 🧱 Planned Aggregates

### Employee Aggregate
The Employee is a core domain entity.

Represents:
- identity
- role
- status (active/inactive)
- personal details

Likely responsibilities:
- ensure valid role assignment
- ensure employee cannot be assigned invalid shifts

---

### Shift Aggregate
Represents scheduled work.

Includes:
- start date/time
- end date/time
- assigned employee
- approval status

Business rules may include:
- no overlapping shifts
- shifts must be within business hours
- managers can override

---

### HolidayRequest Aggregate
Represents an employee leave request.

Includes:
- request date range
- status (pending/approved/rejected)
- approver details

Business rules may include:
- employee cannot exceed holiday allowance
- overlapping holiday requests prevented

---

### JobRole Aggregate
Represents a job type or organisational role.

Examples:
- Software Engineer
- HR
- Customer Support
- Operations Manager

---

## 💎 Value Objects (Planned)

ForgeBlade will use value objects to represent concepts such as:

- EmailAddress
- FullName
- ShiftTimeRange
- HolidayDateRange

These enforce validation at the domain level.

---

## 📬 Domain Events (Planned)

Domain events allow the system to react to meaningful business actions.

Examples:
- EmployeeCreatedEvent
- HolidayRequestedEvent
- HolidayApprovedEvent
- ShiftAssignedEvent

These can later trigger notifications (email, auditing, integrations).

---

## 🛡 Domain Rules

ForgeBlade aims to enforce business rules inside the domain rather than inside controllers.

Examples:
- An employee cannot book holiday beyond allowance
- A shift cannot overlap another shift
- A disabled employee cannot be assigned a shift

---

## 🏁 Conclusion

The domain model is the heart of ForgeBlade.

Instead of being a database-driven CRUD system, ForgeBlade aims to be a behaviour-driven business system where rules are enforced consistently and safely.