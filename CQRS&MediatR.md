# CQRS and MediatR

ForgeBlade uses **CQRS (Command Query Responsibility Segregation)** implemented via **MediatR**.

This allows a clean separation between:

- Commands (writes)
- Queries (reads)

---

## 🧠 Why CQRS?

CQRS helps prevent the system from becoming messy as it grows.

Instead of bloated services like:

- EmployeeService.GetEmployees()
- EmployeeService.UpdateEmployee()
- EmployeeService.AssignShift()

We get clear responsibilities:

- CreateEmployeeCommand
- UpdateEmployeeCommand
- AssignShiftCommand
- GetEmployeesQuery
- GetEmployeeByIdQuery

---

## 🧱 Commands

Commands represent actions that change state.

Examples:
- CreateEmployeeCommand
- DisableEmployeeCommand
- AssignShiftCommand
- ApproveHolidayCommand

Commands return either:
- a result object
- a new resource identifier
- or a success/failure response

---

## 🔍 Queries

Queries represent read operations.

Examples:
- GetEmployeeByIdQuery
- GetAllEmployeesQuery
- GetEmployeeShiftsQuery

Queries must not modify state.

---

## 🔁 MediatR Pipeline

Controllers send requests to MediatR:

```csharp
var result = await _mediator.Send(command);