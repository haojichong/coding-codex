---
description: "前端性能基准与虚拟滚动要求"
globs: "*.{ts,tsx,vue,js,jsx}"
---
<context>
防止前端出现卡顿和资源超载的性能规范，适用于所有前端项目。
</context>

<rules>
1. 单个页面首屏加载的静态资源（不含图片）不得超过 1.5MB，整体路由懒加载后的总资源不得超过 3MB。超标时必须通过构建工具分析产物并优化（Webpack Bundle Analyzer / Vite 的 rollup-plugin-visualizer）。
2. 任何长列表展示（超过 100 条数据），必须强制使用虚拟滚动（Virtual List/Scroll）技术实现。
3. 路由级页面必须使用懒加载（React: `React.lazy` + `Suspense` / Vue: `defineAsyncComponent`），禁止在主入口 bundle 中打包所有页面组件。
4. 第三方库禁止全量导入，必须按需引入。优先选用轻量替代方案：
   - `import debounce from 'lodash/debounce'`（非 `import _ from 'lodash'`）
   - `dayjs` 替代 `moment.js`
   - `date-fns` 替代 `moment.js`
</rules>

<anti-pattern>
❌ `import _ from 'lodash'` — 全量导入 lodash（约 70KB gzipped）
❌ `import moment from 'moment'` — 全量导入 moment（含所有 locale 约 230KB）
❌ 路由配置中直接 `import HomePage from './pages/Home'` 而非懒加载
❌ 100+ 条数据列表使用普通 `map` 渲染，未使用虚拟滚动
</anti-pattern>

<examples>
✅ 按需导入：
```ts
import debounce from 'lodash/debounce';
import dayjs from 'dayjs';
```

✅ 路由懒加载（React）：
```tsx
const HomePage = React.lazy(() => import('./pages/Home'));
```

✅ 路由懒加载（Vue）：
```ts
const HomePage = defineAsyncComponent(() => import('./pages/Home.vue'));
```
</examples>
