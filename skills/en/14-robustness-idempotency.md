---
description: "Idempotency design for state-mutating operations."
globs: "*.{py,java,go}"
---
<context>
Applies to critical operations like payments, order creation, or state transitions.
</context>
<rules>
1. Operations altering state MUST include idempotency controls by design.
2. Implement distributed locks (e.g., Redis) or unique Request IDs to prevent double-processing.
</rules>
