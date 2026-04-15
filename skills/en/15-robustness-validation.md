---
description: "Defensive programming and input schema validation."
globs: "*.{py,java,ts,tsx}"
---
<context>
Applies to processing external data or user inputs. Covers all scenarios receiving user input, external API responses, or configuration parsing.
</context>
<rules>
1. All external payloads and JSON inputs MUST be schema-validated (e.g., Zod, Pydantic, JSON Schema). Validation failures MUST return clear error messages.
2. NEVER access deeply nested dictionary/object properties directly via index/keys without prior structural validation or null checks.
3. **Layered validation**: Controller layer validates request parameter format and required fields (type, length, presence); Service layer validates business rules (e.g., amount > 0, valid state transitions, data existence); External API responses MUST be parsed defensively—use safe defaults or throw explicit exceptions on missing fields.
4. **Safe nested access**: Frontend MUST use optional chaining (`data?.user?.name`); Backend MUST use safe getter methods or intermediate variables for step-by-step access. NEVER chain deep property access in a single expression.
</rules>
<anti-pattern>
❌ Direct deep access: `data["user"]["address"]["city"]` — crashes if any level is null
❌ Using external data without validation: `price = response["data"]["price"] * quantity`
❌ Mixing Controller and Service validation: checking business state validity in Controller
</anti-pattern>
<examples>
✅ Frontend safe access: `const city = data?.user?.address?.city ?? 'N/A'`
✅ Backend step-by-step access:
```python
user = data.get("user", {})
address = user.get("address", {})
city = address.get("city", "unknown")
```
✅ Layered validation: Controller uses `@Valid` for format → Service validates `amount > 0 && status in VALID_STATES`
</examples>
