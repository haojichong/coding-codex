---
description: "Cyclomatic complexity and code cleanliness limits."
globs: "*.{py,java,go,ts}"
---
<context>
Applies to function design in backend and complex frontend logic.
</context>
<rules>
1. Function length MUST NOT exceed 50 lines. Extract logic into sub-functions if it does.
2. Cyclomatic complexity MUST NOT exceed 10.
3. Require Chinese comments for complex logic.
4. Enforce strict enum constraints and standardized date processing.
</rules>
