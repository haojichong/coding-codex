---
description: "核心业务的防重与幂等性控制设计"
globs: "*.{py,java,go}"
---
<context>
适用于支付、状态流转、订单创建等涉及状态变更的接口。
</context>
<rules>
1. 所有涉及状态变更的核心接口，必须在设计之初就包含防重/幂等性控制方案。
2. 必须使用分布式锁（如 Redis Lock）或唯一请求 ID（Request ID）机制来防止并发重复处理。
</rules>
