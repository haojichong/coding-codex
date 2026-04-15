---
description: "前端UI风格一致性与状态管理规范"
globs: "*.{ts,tsx,vue,js,jsx,css,scss}"
---
<context>
适用于 React/Vue 前端组件的 UI 开发与状态维护。
</context>
<rules>
1. 所有颜色、字体大小、间距、圆角必须通过 CSS 变量 / Design Token 引用（如 `var(--color-primary)`、`var(--spacing-md)`），禁止组件内硬编码色值（如 `#FF5722`）或固定像素字体（如 `font-size: 14px`）。
2. 全局主题至少定义：主色（primary）、辅色（secondary）、中性色（neutral）、字体比例（font-size-sm/md/lg）、间距系统（spacing-xs/sm/md/lg/xl）、圆角（radius-sm/md/lg）。
3. 跨组件共享状态必须使用单一数据源（Redux / Pinia / Zustand），禁止 prop drilling 超过 2 层；仅组件内部 UI 状态（如 open/close）可使用局部 state。
4. 表单校验必须 Schema 驱动（Zod + React Hook Form / VeeValidate + Yup），禁止在提交回调中手写 if-else 校验逻辑。
5. UI 渲染异常必须被 ErrorBoundary（React）或 onErrorCaptured（Vue）捕获并展示降级 UI，禁止白屏崩溃。
6. 间距必须基于 4px/8px 倍数系统，禁止随意数值（如 13px、22px）。响应式断点采用 Mobile First，与选定 UI 框架保持一致（如 Tailwind: 640/768/1024/1280，Bootstrap: 576/768/992/1200）。
7. 微交互动效 100-300ms，页面过渡 300-600ms，特殊场景（Modal/Drawer）可达 800ms；禁止 bounce/elastic easing；必须尊重 `prefers-reduced-motion` 媒体查询。
8. Focus 状态必须清晰可见（禁止移除 outline）；Loading 优先使用 skeleton 而非 spinner；禁用按钮/输入框必须提示禁用原因。
9. 使用软阴影（shadow-sm/shadow-md）区分层级，避免硬边框分隔内容区域；卡片圆角建议 8px+（rounded-lg 以上）。
</rules>
<anti-pattern>
❌ 硬编码颜色与随意间距：
```css
.btn { color: #FF5722; font-size: 14px; padding: 13px 22px; }
```
❌ 提交回调中手写校验：
```ts
const onSubmit = (v) => {
  if (!v.email) return setError("邮箱不能为空");
};
```
❌ 移除 focus outline / 超时 bounce 动画：
```css
*:focus { outline: none; }
.modal { animation: bounceIn 800ms ease; }
```
</anti-pattern>
<examples>
✅ Design Token + 8px 倍数间距 + 软阴影：
```css
.card {
  color: var(--color-primary);
  padding: var(--spacing-md);       /* 16px = 8×2 */
  border-radius: var(--radius-lg);  /* 12px */
  box-shadow: var(--shadow-md);
}
```
✅ Schema 驱动表单校验：
```ts
const schema = z.object({
  email: z.string().email("邮箱格式错误"),
  name: z.string().min(2, "至少2个字符"),
});
const { register, handleSubmit } = useForm({ resolver: zodResolver(schema) });
```
✅ 尊重 prefers-reduced-motion：
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```
</examples>
