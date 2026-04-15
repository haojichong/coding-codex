---
description: "Frontend UI consistency, styling, and state management rules."
globs: "*.{ts,tsx,vue,js,jsx,css,scss}"
---
<context>
Rules for UI component consistency and state management in React/Vue.
</context>
<rules>
1. All colors, font sizes, spacing, and border-radius MUST be referenced via CSS variables / Design Tokens (e.g., `var(--color-primary)`, `var(--spacing-md)`). Hardcoding color values (e.g., `#FF5722`) or fixed pixel fonts (e.g., `font-size: 14px`) inside components is forbidden.
2. The global theme MUST define at minimum: primary / secondary / neutral colors, font scale (font-size-sm/md/lg), spacing system (spacing-xs/sm/md/lg/xl), and border-radius (radius-sm/md/lg).
3. Cross-component shared state MUST use a single source of truth (Redux / Pinia / Zustand). Prop drilling beyond 2 levels is forbidden. Only component-internal UI state (e.g., open/close) may use local state.
4. Form validation MUST be schema-driven (Zod + React Hook Form / VeeValidate + Yup). Hand-written if-else validation inside submit callbacks is forbidden.
5. UI rendering errors MUST be caught by ErrorBoundary (React) or onErrorCaptured (Vue) and display a fallback UI. Blank white-screen crashes are forbidden.
6. Spacing MUST follow a 4px/8px multiple system; arbitrary values (e.g., 13px, 22px) are forbidden. Responsive breakpoints MUST use Mobile First, consistent with the chosen UI framework (e.g., Tailwind: 640/768/1024/1280, Bootstrap: 576/768/992/1200).
7. Micro-interaction duration: 100-300ms; page transitions: 300-600ms; special scenarios (Modal/Drawer) may reach 800ms. Bounce/elastic easing is forbidden. `prefers-reduced-motion` media query MUST be respected.
8. Focus states MUST be clearly visible (removing outline is forbidden). Loading states SHOULD prefer skeleton over spinner. Disabled buttons/inputs MUST indicate the reason for being disabled.
9. Use soft shadows (shadow-sm/shadow-md) to separate elevation layers; avoid hard borders to divide content areas. Card border-radius SHOULD be 8px+ (rounded-lg or above).
</rules>
<anti-pattern>
❌ Hardcoded colors and arbitrary spacing:
```css
.btn { color: #FF5722; font-size: 14px; padding: 13px 22px; }
```
❌ Hand-written validation in submit callback:
```ts
const onSubmit = (v) => {
  if (!v.email) return setError("Email is required");
};
```
❌ Removing focus outline / overtime bounce animation:
```css
*:focus { outline: none; }
.modal { animation: bounceIn 800ms ease; }
```
</anti-pattern>
<examples>
✅ Design Tokens + 8px multiple spacing + soft shadow:
```css
.card {
  color: var(--color-primary);
  padding: var(--spacing-md);       /* 16px = 8×2 */
  border-radius: var(--radius-lg);  /* 12px */
  box-shadow: var(--shadow-md);
}
```
✅ Schema-driven form validation:
```ts
const schema = z.object({
  email: z.string().email("Invalid email format"),
  name: z.string().min(2, "At least 2 characters"),
});
const { register, handleSubmit } = useForm({ resolver: zodResolver(schema) });
```
✅ Respect prefers-reduced-motion:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```
</examples>
