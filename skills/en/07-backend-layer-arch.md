---
description: "Strict separation of concerns for backend layers (Controller/Service/Repo)."
globs: "*.{py,java,go}"
---
<context>
Rules for maintaining Layered Architecture integrity. Applies to all backend projects using Controller/Service/Repository layers.
</context>
<rules>
1. **Controller**: Only handles param validation, Service invocation, and response formatting. NO business logic, transaction control, or SQL here. Controller methods MUST NOT exceed 20 lines (excluding validation annotations).
2. **Service**: Core business logic, transaction management, and auth checks. Each Service method must be an atomic reusable unit, not exceeding 50 lines.
3. **Repository**: Only DB CRUD and query encapsulation. Complex queries must be wrapped in semantic methods (e.g., `findActiveUsersByRole`). Service layer MUST NOT concatenate SQL or build query conditions directly.
4. **Cross-layer calls**: No cross-layer calls allowed—Controllers CANNOT call Repositories, Services CANNOT call Controllers. Call direction: Controller → Service → Repository only.
5. **Same-layer reuse**: When more than 2 Services depend on the same business logic, extract it into a dedicated DomainService. NEVER copy-paste the same logic across multiple Services.
</rules>
<anti-pattern>
❌ Direct DB query in Controller: `db.query(User).filter(id=user_id)`
❌ Transaction control in Controller: `@Transactional` annotation on Controller method
❌ SQL string concatenation in Service: `sql = "SELECT * FROM users WHERE " + condition`
❌ Multiple Services copy-pasting the same price calculation logic instead of extracting a DomainService
</anti-pattern>
<examples>
✅ Correct three-layer call chain:
```
Controller.createOrder(req)
  → OrderService.create(dto)        // business logic, transaction
    → OrderRepository.save(entity)   // data persistence
    → InventoryRepository.deduct()   // inventory deduction
```
✅ Same-layer reuse: PriceCalculationService shared by OrderService and QuoteService
</examples>
