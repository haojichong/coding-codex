---
description: "Rules for DTO, DO, and VO separation."
globs: "*.{py,java,go}"
---
<context>
Rules for object mapping and preventing DB entity leakage. Applies to all backend projects with multi-layer data transfer.
</context>
<rules>
1. Data Objects (DO), Data Transfer Objects (DTO), and View Objects (VO) MUST be strictly separated. Never merge them into a single model.
2. NEVER return database entities (DO) directly to the frontend, even if fields are identical—always convert first.
3. Use Mapper utilities (e.g., MapStruct in Java, Pydantic/Marshmallow in Python) for DTO↔DO conversions. NEVER use manual getter/setter field-by-field assignments.
4. **Model boundaries**: DO is restricted to Repository layer for DB interaction; DTO is used for Service-layer transfer and API request/response; VO is only for frontend display scenarios requiring special formatting (simple cases can use DTO directly).
5. **Conversion direction**: Request chain: Controller input → DTO → Service → DO → Repository; Response chain: Repository → DO → Service → DTO/VO → Controller response. NEVER pass models in reverse (e.g., VO into Service).
</rules>
<anti-pattern>
❌ Returning DO directly: `return userRepository.findById(id)` — exposes DB schema
❌ Manual field-by-field copy: `dto.setName(do.getName()); dto.setAge(do.getAge()); ...` — error-prone
❌ DO used across all layers: Controller receives DO, Service processes DO, returns DO directly
❌ Passing VO as a Service method parameter
</anti-pattern>
<examples>
✅ Correct model conversion flow:
```
// Request direction
CreateOrderRequest(DTO) → OrderService.create(dto) → OrderDO → orderRepo.save(do)

// Response direction
orderRepo.findById(id) → OrderDO → OrderDTO/OrderVO → Controller response
```
✅ Using Mapper: `OrderDTO dto = OrderMapper.INSTANCE.toDTO(orderDO)`
</examples>
