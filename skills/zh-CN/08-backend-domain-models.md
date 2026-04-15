---
description: "DTO/DO/VO 模型分离与转换规范"
globs: "*.{py,java,go}"
---
<context>
防止数据库实体直接暴露给前端的对象转换规范。适用于所有涉及多层数据传递的后端项目。
</context>
<rules>
1. DO（数据对象）、DTO（传输对象）、VO（视图对象）必须严格分离，禁止混用或合并为单一模型。
2. 绝对禁止将数据库实体（DO）直接序列化后返回给前端，即使字段完全一致也必须经过转换。
3. DTO 与 DO 之间的转换必须使用 Mapper 工具（如 Java 的 MapStruct，Python 的 Pydantic）。禁止使用易遗漏字段的手动 set/get 赋值。
4. **模型使用边界**：DO 仅限 Repository 层与数据库交互；DTO 用于 Service 层间传递和 API 请求/响应；VO 仅用于需要特殊格式化的前端展示场景（简单场景可直接用 DTO 响应）。
5. **转换方向**：请求链路 Controller 入参 → DTO → Service → DO → Repository；响应链路 Repository → DO → Service → DTO/VO → Controller 响应。禁止反向传递（如将 VO 传入 Service）。
</rules>
<anti-pattern>
❌ 直接返回 DO 给前端：`return userRepository.findById(id)` — 暴露数据库字段结构
❌ 手动逐字段赋值：`dto.setName(do.getName()); dto.setAge(do.getAge()); ...` — 易遗漏字段
❌ DO 贯穿所有层：Controller 接收 DO、Service 处理 DO、直接返回 DO
❌ 将 VO 作为 Service 方法的入参传递
</anti-pattern>
<examples>
✅ 正确的模型转换流向：
```
// 请求方向
CreateOrderRequest(DTO) → OrderService.create(dto) → OrderDO → orderRepo.save(do)

// 响应方向
orderRepo.findById(id) → OrderDO → OrderDTO/OrderVO → Controller 返回
```
✅ 使用 Mapper 转换：`OrderDTO dto = OrderMapper.INSTANCE.toDTO(orderDO)`
</examples>
