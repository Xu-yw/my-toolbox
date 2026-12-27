# 02 · Google Material Design 3（布局与自适应体系精华）

- **官方原址**：https://m3.material.io/foundations/layout/canonical-examples/overview
- **适用场景**：同时兼顾手机、平板与桌面端的跨端 Web 应用、信息流/阅读器、邮件/聊天类双栏应用。

---

## 一、5 级标准断点（Window Size Classes）

| 断点等级 | 宽度区间 | 典型设备 | 推荐窗格数（Panes） |
| :--- | :--- | :--- | :--- |
| **Compact** | `< 600px` | 竖屏手机 | 1 窗格（底部导航栏） |
| **Medium** | `600px – 839px` | 竖屏平板、折叠屏展开 | 1 窗格（或紧凑 2 窗格，左侧 Navigation Rail） |
| **Expanded** | `840px – 1199px` | 横屏平板、中小桌面窗口 | 2 窗格并排 |
| **Large** | `1200px – 1599px` | 笔记本、常见桌面显示器 | 2–3 窗格（展开侧边栏 + 主区 + 辅助面板） |
| **Extra-large** | `>= 1600px` | 宽屏显示器 | 2–3 窗格 + 居中限宽或更大留白 |

---

## 二、脚手架三大区域（Layout Scaffold）

- **Bars（栏）**：顶部应用栏（Top App Bar）、移动端底部导航栏（Navigation Bar）。
- **Rails（轨）**：中大屏下位于左侧的持久化导航轨（Navigation Rail）、悬浮操作按钮（FAB）或常驻工具条。
- **Panes（窗格）**：承载核心内容的容器模块，随断点在 1~3 个窗格间平滑重构。

---

## 三、三类经典标准布局（Canonical Layouts）

1. **Feed（信息流网格）**：卡片集合流，Compact 单列 -> Medium 2 列 -> Expanded/Large 多列自适应网格。
2. **List-Detail（列表-详情）**：如收件箱、聊天、文档列表。
   - `< 600px`：单窗格切换（列表页 <-> 详情页）。
   - `>= 840px`：左右双窗格同时展示，避免反复跳页。
3. **Supporting Pane（主区 + 辅助面板）**：如编辑器 + 评论/属性检查器。
   - 窄屏：辅助区折叠为底部抽屉/弹层；宽屏：固定在右侧作为第二窗格。

---

## 四、间距体系

- 以 **8dp（8px）** 为主步进，细微内部间距用 **4px**；窗格之间（Pane Gap）通常为 `16px` 或 `24px`，边缘留白随断点从 `16px` 渐增至 `24px+`。
- 移动端触控目标建议 `48 × 48px`。
