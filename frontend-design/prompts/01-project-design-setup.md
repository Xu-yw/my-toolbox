# 提示词 01 · 新项目初始化：建立 `DESIGN.md` + Design Tokens + 专属 Skill

当你开始一个新前端项目，想先定死审美、配色、字体、网格和间距，彻底杜绝后续页面风格漂移时，把下面这段提示词发给 Agent（把 `[...]` 替换为你的项目信息）：

---

```markdown
请先阅读 `frontend-design/` 目录下的设计规范与官方 Skill：
1. `design-md/docs/spec.md`（DESIGN.md 官方格式规范）
2. `design-systems/00-selection-matrix.md`（6 大厂设计体系选型矩阵）以及对应的大厂规范文档
3. `skills/gemini-frontend-design/SKILL.md`

我的当前项目信息如下：
- 项目名称与用途：[例如：个人 AI 工具作品集 / 数据监控 SaaS 后台 / 团队协作知识库]
- 目标用户与核心设备：[例如：桌面端为主，兼顾手机端]
- 技术栈：[例如：Next.js + Tailwind CSS / React + Vite / 原生 HTML+CSS]
- 期望视觉气质：[例如：克制极简 / 大气玻璃质感 / 专业高密度企业控制台]
- 参考网站（可选）：[如果有喜欢的网站 URL，可调用 skills/extract-design-md 提取]

请你完成以下落地动作（不要只输出建议，直接创建好真实文件）：
1. 根据项目定位，从 6 大厂规范中选出 1 主 1 辅（切忌全部混用），说明选型理由。
2. 严格按照 `DESIGN.md` 规范，在当前项目根目录创建 `DESIGN.md`，写死网格、断点、间距、字号层级、配色语义、圆角、阴影、动效与无障碍底线。
3. 在项目中建立统一的 Design Tokens 文件（如 CSS Variables / Tailwind `@theme` 配置），确保所有页面的圆角、字体、间距和组件尺寸保持一致。
4. 在当前项目 `.agents/skills/project-design-system/SKILL.md` 中整理成可重复调用的项目专属设计 Skill，要求今后每次新建或修改页面前先读取 `DESIGN.md` 与 Tokens，修改完成后实际在浏览器渲染并检查桌面端与移动端显示效果，发现问题直接修复。
```
