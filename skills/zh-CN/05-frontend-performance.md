---
description: "前端性能基准与虚拟滚动要求"
globs: "*.{ts,tsx,vue,js,jsx}"
---
<context>
防止前端出现卡顿和资源超载的性能规范。
</context>
<rules>
1. 单个页面加载的静态资源（不含图片）总大小绝对不得超过 2MB。
2. 任何长列表展示（例如超过 100 条数据），必须强制使用虚拟滚动（Virtual List/Scroll）技术实现。
</rules>
