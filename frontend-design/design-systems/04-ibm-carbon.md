# 04 · IBM Carbon Design System（2x Grid 与企业级间距精华）

- **官方原址**：https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview
- **适用场景**：信息密集型企业级应用、监控/数据看板、B 端 SaaS、复杂表格与控制台。

---

## 一、13 级官方间距 Token（Mini Unit = 8px）

Carbon 以 `8×8px` 为基本 Mini Unit，向外延伸出 13 级完整标尺：

| Token | rem | px | 典型用途 |
| :--- | :--- | :--- | :--- |
| `--spacing-01` | `0.125rem` | `2px` | 极细微对齐、微调缝隙 |
| `--spacing-02` | `0.25rem` | `4px` | 紧凑组件内部间距 |
| `--spacing-03` | `0.5rem` | `8px` | 1 Mini Unit：小间距、标签组间隔 |
| `--spacing-04` | `0.75rem` | `12px` | 紧凑布局间距、表格单元格水平微调 |
| `--spacing-05` | `1rem` | `16px` | **标准容器内边距（2 Mini Units）** |
| `--spacing-06` | `1.5rem` | `24px` | 卡片间/组件块间距 |
| `--spacing-07` | `2rem` | `32px` | 大块分隔、常规栅格总 Gutter |
| `--spacing-08` | `2.5rem` | `40px` | 区块级视觉分组 |
| `--spacing-09` | `3rem` | `48px` | 宽松垂直间距 |
| `--spacing-10` | `4rem` | `64px` | 宏观区域分隔 |
| `--spacing-11` | `5rem` | `80px` | 主区块间隔 |
| `--spacing-12` | `6rem` | `96px` | 页面级大留白 |
| `--spacing-13` | `10rem` | `160px` | Hero / 顶级视觉留白 |

---

## 二、2x Grid（16 列响应式网格）与断点

| 断点 | 最小宽度 | 列数 | 外边距（Margin） | 容器内边距 |
| :--- | :--- | :--- | :--- | :--- |
| **`sm`** | `320px` (`20rem`) | 4 列 | `0` | `16px` |
| **`md`** | `672px` (`42rem`) | 8 列 | `16px` | `16px` |
| **`lg`** | `1056px` (`66rem`) | **16 列** | `16px` | `16px` |
| **`xlg`** | `1312px` (`82rem`) | **16 列** | `16px+` | `16px` |
| **`max`** | `1584px` (`99rem`) | **16 列** | 居中流式 | `16px` |

---

## 三、高信息密度页面设计要点

- **严谨网格对齐**：数字、表格列、筛选栏、KPI 卡片严格贴合 16 列网格线，数据列右对齐并开启等宽数字（`font-variant-numeric: tabular-nums;`）。
- **去装饰化**：克制圆角与大阴影，依靠清晰排版层级、1px 精细分割线与克制语义色（正常/警告/异常）降低视觉噪音。
