# 前端设计工作台（Frontend Design Hub）

这里整合了 **Google 官方 11 套设计技能/规范/提示词指南** 与 **6 大厂官方设计体系（Apple / Google / Microsoft / IBM / Atlassian / Ant Design）** 的完整本地文档、Skill 源码与即用提示词模板。以后需要设计网页、产品页、后台或建立项目设计规范时，直接来这个目录即可。

---

## 一、目录结构

```text
frontend-design/
├── README.md                              # 本文件：总索引与使用流程
├── prompts/                               # 复制即用的 AI 提示词与生图/视频公式
│   ├── 01-project-design-setup.md         # 新项目初始化：生成 DESIGN.md + Tokens + 项目专属 Skill
│   ├── 02-build-high-taste-page.md        # 单页快做：模糊想法扩写 / 扒参考站 / 玻璃质感模板
│   └── 03-media-prompts-guide.md          # Nano Banana 生图 + Veo 3.1 视频 + Google AI 视觉语言公式
├── skills/                                # 5 个官方标准 Agent Skill（均含 SKILL.md，可直接安装）
│   ├── gemini-frontend-design/            # 谷歌官方前端设计核心 Skill
│   ├── extract-design-md/                 # 从参考网站一键提取完整 DESIGN.md 的 Skill
│   ├── enhance-prompt/                    # 模糊想法自动扩写为专业设计提示词
│   ├── modern-web-guidance/               # GoogleChrome 现代 CSS/动效/视图过渡/视觉设计指南
│   └── a11y-debugging/                    # ChromeDevTools 无障碍检查 Skill
├── design-md/                             # Google Labs DESIGN.md 官方规范与 3 套完整示例
│   ├── PHILOSOPHY.md                      # 设计理念
│   ├── docs/spec.md                       # DESIGN.md 官方完整格式规范
│   └── examples/
│       ├── atmospheric-glass/             # 大气玻璃质感官方模板（含 DESIGN.md / tokens / tailwind）
│       ├── paws-and-paths/                # 完整示例 2
│       └── totality-festival/             # 完整示例 3
└── design-systems/                        # 6 大厂官方设计规范速查 + 现代响应式准则
    ├── 00-selection-matrix.md             # 场景选型矩阵 + 参数对照表 + web.dev 响应式核心准则
    ├── 01-apple-hig.md                    # Apple HIG（留白、层级、安全区）
    ├── 02-material-design-3.md            # Google Material Design 3（5 级断点、3 类标准布局）
    ├── 03-fluent-2.md                     # Microsoft Fluent 2（4px 间距、12 列栅格、办公高密度）
    ├── 04-ibm-carbon.md                   # IBM Carbon（2x 16 列网格、13 级间距 Token）
    ├── 05-atlassian-design.md             # Atlassian（8px 语义 Token、Box/Stack/Inline 原语）
    └── 06-ant-design.md                   # Ant Design（24 列栅格、中后台骨架）
```

---

## 二、以后要做页面，怎么快速上手？（3 步 SOP）

### 第 1 步：选规范（切忌全混）
打开 [`design-systems/00-selection-matrix.md`](./design-systems/00-selection-matrix.md)，按项目类型选 **1 主 1 辅**：
- **个人官网 / C 端精品页 / 移动端**：Apple HIG + Material Design 3
- **SaaS / 管理后台 / 数据看板**：IBM Carbon + Ant Design
- **办公软件 / 知识库 / 团队协作工具**：Microsoft Fluent 2 + Atlassian
- **AI 科技感 / 深色玻璃质感页面**：直接参考 [`design-md/examples/atmospheric-glass/DESIGN.md`](./design-md/examples/atmospheric-glass/DESIGN.md)

### 第 2 步：拿提示词直接开干
- **做长期项目（多页面防风格漂移）**：复制 [`prompts/01-project-design-setup.md`](./prompts/01-project-design-setup.md)，先让 Agent 建好 `DESIGN.md` + Design Tokens + 项目专属 Skill。
- **快速出单页 / 落地页 / 复刻参考站**：复制 [`prompts/02-build-high-taste-page.md`](./prompts/02-build-high-taste-page.md) 里对应场景的提示词。
- **配 Hero 大图或产品演示视频**：按 [`prompts/03-media-prompts-guide.md`](./prompts/03-media-prompts-guide.md) 的 Nano Banana / Veo 3.1 公式写提示词。

### 第 3 步：上线前必做验收
让 Agent 实际渲染页面并核对 3 件事：
1. **多尺寸检查**：桌面端（`1440px`）与移动端（`390px`）无横向溢出、断行错位或留白塌陷。
2. **现代动效与偏好**：尊重 `prefers-reduced-motion` 与深浅色模式（参考 [`skills/modern-web-guidance/SKILL.md`](./skills/modern-web-guidance/SKILL.md)）。
3. **无障碍底线**：色彩对比度、键盘 Tab 焦点环、触控热区 `>= 44×44px`（参考 [`skills/a11y-debugging/SKILL.md`](./skills/a11y-debugging/SKILL.md)）。

---

## 三、如何把 `skills/` 装成自动生效的 Agent Skill？

`skills/` 下的 5 个子目录均已是标准 Skill 格式（内含 `SKILL.md`）：
- **仅在某个项目启用**：将需要的文件夹复制到该项目的 `.agents/skills/` 下即可。
- **全局生效（所有项目可用）**：复制到 `~/.agents/skills/` 下即可（注：如果已安装 `chrome-devtools-plugin`，其内置了 `a11y-debugging`，无需重复安装）。

---

## 四、全部 17 项官方资源速查表

| 类别 | 名称 | 本地路径 | 官方原址 |
| :--- | :--- | :--- | :--- |
| Google Skill | gemini-frontend-design | [`skills/gemini-frontend-design/SKILL.md`](./skills/gemini-frontend-design/SKILL.md) | https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design |
| Google Skill | extract-design-md | [`skills/extract-design-md/SKILL.md`](./skills/extract-design-md/SKILL.md) | https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-design/skills/extract-design-md |
| Google Skill | enhance-prompt | [`skills/enhance-prompt/SKILL.md`](./skills/enhance-prompt/SKILL.md) | https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-utilities/skills/enhance-prompt |
| Google Skill | modern-web-guidance | [`skills/modern-web-guidance/SKILL.md`](./skills/modern-web-guidance/SKILL.md) | https://github.com/GoogleChrome/modern-web-guidance |
| Google Skill | a11y-debugging | [`skills/a11y-debugging/SKILL.md`](./skills/a11y-debugging/SKILL.md) | https://github.com/ChromeDevTools/chrome-devtools-mcp/tree/main/skills/a11y-debugging |
| DESIGN.md | 官方规范 Spec | [`design-md/docs/spec.md`](./design-md/docs/spec.md) | https://github.com/google-labs-code/design.md/blob/main/docs/spec.md |
| DESIGN.md | Atmospheric Glass 模板 | [`design-md/examples/atmospheric-glass/DESIGN.md`](./design-md/examples/atmospheric-glass/DESIGN.md) | https://github.com/google-labs-code/design.md/blob/main/examples/atmospheric-glass/DESIGN.md |
| 响应式指南 | web.dev Learn Responsive Design | [`design-systems/00-selection-matrix.md`](./design-systems/00-selection-matrix.md) | https://web.dev/learn/design |
| 媒体与视觉 | Nano Banana 图像提示词指南 | [`prompts/03-media-prompts-guide.md`](./prompts/03-media-prompts-guide.md) | https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana |
| 媒体与视觉 | Veo 3.1 视频提示词指南 | [`prompts/03-media-prompts-guide.md`](./prompts/03-media-prompts-guide.md) | https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1 |
| 媒体与视觉 | Google AI 视觉识别语言 | [`prompts/03-media-prompts-guide.md`](./prompts/03-media-prompts-guide.md) | https://design.google/library/google-ai-era-visual-identity |
| 大厂规范 | Apple HIG (Layout) | [`design-systems/01-apple-hig.md`](./design-systems/01-apple-hig.md) | https://developer.apple.com/design/human-interface-guidelines/layout |
| 大厂规范 | Google Material Design 3 | [`design-systems/02-material-design-3.md`](./design-systems/02-material-design-3.md) | https://m3.material.io/foundations/layout/canonical-examples/overview |
| 大厂规范 | Microsoft Fluent 2 | [`design-systems/03-fluent-2.md`](./design-systems/03-fluent-2.md) | https://fluent2.microsoft.design/layout |
| 大厂规范 | IBM Carbon Design System | [`design-systems/04-ibm-carbon.md`](./design-systems/04-ibm-carbon.md) | https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview |
| 大厂规范 | Atlassian Design System | [`design-systems/05-atlassian-design.md`](./design-systems/05-atlassian-design.md) | https://atlassian.design/foundations/spacing |
| 大厂规范 | Ant Design (Layout) | [`design-systems/06-ant-design.md`](./design-systems/06-ant-design.md) | https://ant.design/docs/spec/layout/ |
