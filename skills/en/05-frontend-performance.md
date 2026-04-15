---
description: "Frontend performance baselines and limits"
globs: "*.{ts,tsx,vue,js,jsx}"
---
<context>
Performance rules to prevent bloated payloads and UI freezes, applicable to all frontend projects.
</context>

<rules>
1. Static resource payload (excluding images) for a single page's first screen load MUST NOT exceed 1.5MB; total resources after route-level lazy loading MUST NOT exceed 3MB. Use build analysis tools (Webpack Bundle Analyzer / Vite's rollup-plugin-visualizer) to measure and optimize when exceeded.
2. Any long list rendering (>100 items) MUST implement Virtual Scrolling (Virtual List).
3. Route-level pages MUST use lazy loading (React: `React.lazy` + `Suspense` / Vue: `defineAsyncComponent`). NEVER bundle all page components in the main entry bundle.
4. Third-party libraries MUST be imported on-demand, NEVER import the entire library. Prefer lightweight alternatives:
   - `import debounce from 'lodash/debounce'` (NOT `import _ from 'lodash'`)
   - `dayjs` over `moment.js`
   - `date-fns` over `moment.js`
</rules>

<anti-pattern>
❌ `import _ from 'lodash'` — full lodash import (~70KB gzipped)
❌ `import moment from 'moment'` — full moment import (all locales ~230KB)
❌ Direct `import HomePage from './pages/Home'` in route config instead of lazy loading
❌ Rendering 100+ item lists with plain `map` without virtual scrolling
</anti-pattern>

<examples>
✅ On-demand imports:
```ts
import debounce from 'lodash/debounce';
import dayjs from 'dayjs';
```

✅ Route lazy loading (React):
```tsx
const HomePage = React.lazy(() => import('./pages/Home'));
```

✅ Route lazy loading (Vue):
```ts
const HomePage = defineAsyncComponent(() => import('./pages/Home.vue'));
```
</examples>
