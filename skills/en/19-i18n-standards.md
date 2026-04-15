---
description: "Internationalization (i18n) standards for frontend and backend."
globs: "*.{ts,vue,jsx,py,java,json}"
---
<context>
Rules for maintaining multi-language support.
</context>
<rules>
1. Frontend text (labels, dropdowns) MUST use i18n keys, never hardcoded strings.
2. Backend response messages and exceptions MUST be internationalized before presenting to the user.
3. Ensure multi-language storage structures in DB for dynamic configuration parameters.
4. Design i18n architectures to be highly extensible for adding new languages seamlessly.
</rules>
