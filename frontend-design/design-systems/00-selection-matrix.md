# 6 大厂官方设计体系选型矩阵 + 现代响应式核心准则

> 核心原则：**不要把 6 套规范混在一起用**，根据项目定位选 1 主 1 辅即可。

## 一、按项目场景快速选型

| 项目类型 | 推荐组合 | 核心理由 | 对应文档 |
| :--- | :--- | :--- | :--- |
| **个人官网 / 作品集 / 移动端应用 / C 端精品页** | **Apple HIG** + **Material Design 3** | 强留白、克制的视觉层级、安全区意识 + 完善的手机/平板/桌面多窗格自适应断点 | [01-apple-hig.md](./01-apple-hig.md)、[02-material-design-3.md](./02-material-design-3.md) |
| **SaaS / 管理后台 / 数据看板 / 企业级中台** | **IBM Carbon** + **Ant Design** | Carbon 的高密度 2x 16 列网格与完整间距 Token + Ant Design 的 24 列栅格与中后台布局范式 | [04-ibm-carbon.md](./04-ibm-carbon.md)、[06-ant-design.md](./06-ant-design.md) |
| **办公软件 / 知识库 / 团队协作工具** | **Microsoft Fluent 2** + **Atlassian** | 4px 精细节奏与高密度信息分组 + 复杂多页面产品的统一间距与布局原语（`Box`/`Stack`/`Inline`） | [03-fluent-2.md](./03-fluent-2.md)、[05-atlassian-design.md](./05-atlassian-design.md) |
| **AI 产品 / 未来感交互 / 玻璃拟态展示页** | **Google Atmospheric Glass** + **Apple HIG** | 现成 `DESIGN.md` 玻璃质感规范 + 能量感渐变与清晰层级 | `../design-md/examples/atmospheric-glass/DESIGN.md` |

---

## 二、6 大设计体系核心参数横向对照

| 设计体系 | 基础间距单位 | 网格系统 | 关键断点体系 | 最擅长的维度 |
| :--- | :--- | :--- | :--- | :--- |
| **Apple HIG** | 8pt（细微 4pt） | 自适应流式网格 | 紧凑 / 常规尺寸类（Size Classes） | 留白呼吸感、阅读层级、安全区（Safe Area） |
| **Material Design 3** | 8dp（细微 4dp） | 1–3 Pane 脚手架（Bars/Rails/Panes） | `<600` / `600–839` / `840–1199` / `1200–1599` / `1600+` | 跨手机/平板/桌面三类标准布局（Feed / List-Detail / Supporting Pane） |
| **Microsoft Fluent 2** | **4px** 递增 | 12 列网格 + 固定/弹性 Margin | 多端响应 + 触摸热区 44/48px | 信息分组、视觉秩序、高密度生产力工具 |
| **IBM Carbon** | **8px** Mini Unit（2/4/8px Token `$spacing-01`~`13`） | 2x Grid（4 / 8 / 16 列） | `320` / `672` / `1056` / `1312` / `1584` px | 信息密集型企业应用、严谨排版与表格看板 |
| **Atlassian** | **8px**（`space.100` = 8px，支持 0.25x~10x） | `Box` / `Stack` / `Inline` 布局原语 | 语义化 Token 驱动 | 复杂多页面产品一致性、拒绝硬编码像素 |
| **Ant Design** | **8px** 模数（$8n$） | **24 列** Flexbox 栅格（`Row`/`Col`） | `xs(<576)` / `sm(576)` / `md(768)` / `lg(992)` / `xl(1200)` / `xxl(1600)` / `xxxl(1920)` | 管理后台、表单/表格/侧边栏经典布局 |

---

## 三、web.dev Learn Responsive Design 现代响应式核心准则

参考来源：https://web.dev/learn/design

在实现上述任意一套规范时，优先采用现代 CSS 能力，避免写满屏幕碎裂的硬编码断点：

1. **宏布局用 Media Queries（现代区间语法）**：
   - 使用 `@media (width >= 768px)`、`@media (width <= 1200px)` 替代冗长旧语法。
   - 尊重用户系统偏好：`prefers-color-scheme`（深浅色）、`prefers-reduced-motion`（减少动效）、`forced-colors`（高对比度）。
2. **微布局（组件级）用 Container Queries**：
   - 在父容器声明 `container-type: inline-size;`，子组件用 `@container (min-width: 400px)` 响应父容器宽度，让同一张卡片放在侧边栏或主内容区都能自动适配。
3. **无断点自适应 CSS Grid**：
   - 列表/卡片区优先使用 `grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));`，不写死列数。
4. **流式响应式排版**：
   - 标题与字号用 `clamp(min, preferred, max)`（如 `font-size: clamp(1.25rem, 2vw + 0.75rem, 2.5rem);`），组件内排版可结合容器查询单位 `cqw`。
5. **移动端安全区与触控热区**：
   - 顶部/底部固定栏预留 `env(safe-area-inset-top)` / `env(safe-area-inset-bottom)`；交互元素触控面积不小于 `44×44px`。
