---
description: "Restrictions on modifying large files to prevent context loss"
globs: "*"
---
<context>
Applies before modifying any file exceeding 500 lines, to prevent destructive rewrites due to lack of context.
</context>

<rules>
1. Before modifying a large file, list its core structure including:
   - Class/module names
   - All public method signatures (with parameters and return types)
   - Key import dependencies
   - Total line count
2. NEVER rewrite or blindly replace a file over 500 lines without fully understanding the context.
3. When modifying large files, use precise targeted edits (modify only the target function/block). NEVER regenerate the entire file content.
</rules>

<anti-pattern>
❌ Rewriting an entire 500+ line file without reading its structure first
❌ Regenerating the whole file just to modify a single function
❌ Only listing "contains some classes and functions" without specific method signatures
</anti-pattern>

<examples>
✅ Correct structure analysis output:
```
File: src/services/order.ts (680 lines)
- class OrderService
  - createOrder(dto: CreateOrderDto): Promise<Order>
  - cancelOrder(id: string): Promise<void>
  - getOrderList(query: OrderQuery): Promise<PageResult<Order>>
- Key deps: PaymentService, InventoryService, OrderRepository
```

✅ Precise edit: replace only the cancelOrder method body (lines 120-145), leaving all other code untouched.
</examples>
