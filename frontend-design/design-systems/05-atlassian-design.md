# 05 · Atlassian Design System（8px 语义 Token 与布局原语精华）

- **官方原址**：https://atlassian.design/foundations/spacing
- **适用场景**：功能复杂、页面数量众多的多模块产品（类 Jira / Confluence / 项目管理 / 协作平台）。

---

## 一、8px 基准的语义化间距 Token

核心基准 `space.100 = 8px`（100% 基础单位），其余按倍率命名，彻底禁止在业务代码里写死原始像素：

| Token 名称 | 倍率 | px | rem | 典型用途 |
| :--- | :--- | :--- | :--- | :--- |
| `space.0` | `0×` | `0px` | `0rem` | 无间距 |
| `space.025` | `0.25×` | `2px` | `0.125rem` | 极细徽章/图标微调 |
| `space.050` | `0.5×` | `4px` | `0.25rem` | 紧凑组件内部间隙 |
| `space.075` | `0.75×` | `6px` | `0.375rem` | 细微排版/标签内距 |
| **`space.100`** | **`1×`** | **`8px`** | **`0.5rem`** | **基础单元：默认控件间距** |
| `space.150` | `1.5×` | `12px` | `0.75rem` | 列表项、表单行间距 |
| `space.200` | `2×` | `16px` | `1rem` | 标准卡片/容器内边距 |
| `space.250` | `2.5×` | `20px` | `1.25rem` | 中等区块间距 |
| `space.300` | `3×` | `24px` | `1.5rem` | 模块之间间距、页头间距 |
| `space.400` ~ `space.1000` | `4×`~`10×` | `32px`~`80px` | `2rem`~`5rem` | 宏观页面骨架与大区块分隔 |

---

## 二、三大布局原语（Layout Primitives）

在多页面协作产品中，避免到处手写散乱的 `margin-top`/`margin-left`，统一用 3 个基础布局原语约束间距：

1. **`Box`**：通用容器，只通过 Token 控制 `padding`、背景面与圆角。
2. **`Stack`**：纵向堆叠容器（Flex Column），统一通过 `gap` Token 管理子项垂直间距。
3. **`Inline`**：横向排列容器（Flex Row / Wrap），统一通过 `gap` Token 管理按钮组、标签组、工具条水平间距。

---

## 三、多页面一致性原则

- 所有子页面共享同一套顶栏高度、侧边导航宽度、页面标题区（Page Header）结构与面包屑位置。
- 业务组件只消费语义化 Token（Spacing / Color / Radius / Elevation），确保改一次 Token 全站同步生效。
