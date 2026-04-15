---
description: "Frontend performance baselines and limits."
globs: "*.{ts,tsx,vue,js,jsx}"
---
<context>
Rules to prevent bloated payloads and UI freezes.
</context>
<rules>
1. Static resource payload (excluding images) for a single page load MUST NOT exceed 2MB.
2. Any long list rendering (e.g., >100 items) MUST implement Virtual Scrolling (Virtual List).
</rules>
