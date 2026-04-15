---
description: "修改大文件时的上下文读取与防重写限制"
globs: "*"
---
<context>
适用于修改超过 500 行的代码文件，防止因缺乏上下文导致破坏性重写。
</context>

<rules>
1. 修改大文件前，必须先列出文件核心结构，具体包含：
   - 类/模块名称
   - 所有公共方法签名（含参数和返回类型）
   - 关键导入依赖
   - 文件总行数
2. 绝对禁止在未完全了解上下文的情况下，全量重写或盲目替换超过 500 行的文件。
3. 修改大文件时必须采用精准定位修改（仅修改目标函数/区块），禁止重新生成整个文件内容。
</rules>

<anti-pattern>
❌ 未读取文件结构，直接重写整个 500+ 行文件
❌ 为了修改一个函数，重新生成整个文件内容
❌ 仅列出"包含若干类和函数"，未给出具体方法签名
</anti-pattern>

<examples>
✅ 正确的结构分析输出：
```
文件：src/services/order.ts（共 680 行）
- class OrderService
  - createOrder(dto: CreateOrderDto): Promise<Order>
  - cancelOrder(id: string): Promise<void>
  - getOrderList(query: OrderQuery): Promise<PageResult<Order>>
- 关键依赖：PaymentService, InventoryService, OrderRepository
```

✅ 精准修改：仅替换 cancelOrder 方法体（第 120-145 行），不触碰其余代码。
</examples>
