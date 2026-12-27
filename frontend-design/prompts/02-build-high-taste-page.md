# 提示词 02 · 快速设计单个高质感页面（含参考站扒取与验收）

当你不需要搭一整套庞大设计系统，只是想快速做一个**高级感单页 / 落地页 / 仪表盘 / 原型页**时，按需选用以下三种快捷提示词：

---

## 场景 A：想法还比较模糊，先扩写再出图/写页面

```markdown
请先读取以下本地技能文件：
- `frontend-design/skills/enhance-prompt/SKILL.md`
- `frontend-design/skills/gemini-frontend-design/SKILL.md`
- `frontend-design/skills/modern-web-guidance/SKILL.md`

我的初步想法是：[用一两句话描述你想做什么页面，例如：做一个暗色玻璃质感的 AI 对话产品官网]

请先按 `enhance-prompt` 把我的想法扩写成完整的设计方案（含视觉风格、配色、字体、核心模块与微交互），确认无歧义后直接写出生产级前端页面；并在完成后核对响应式布局（桌面 + 手机）与无障碍对比度/焦点状态。
```

---

## 场景 B：看到喜欢的参考网站，先扒 `DESIGN.md` 再复刻气质

```markdown
请读取 `frontend-design/skills/extract-design-md/SKILL.md`，分析参考网站 `[填入目标 URL]` 的设计语言，提炼出一份完整的 `DESIGN.md`（包含配色、字体、留白节奏、圆角与层次感）。

然后严格遵循这份 `DESIGN.md` 和 `frontend-design/skills/gemini-frontend-design/SKILL.md`，为我设计并实现 `[填入你的页面需求]`。
```

---

## 场景 C：直接套用谷歌 Atmospheric Glass 玻璃质感模板

```markdown
请读取以下本地文件并严格遵循其视觉规范：
- `frontend-design/design-md/examples/atmospheric-glass/DESIGN.md`
- `frontend-design/skills/gemini-frontend-design/SKILL.md`
- `frontend-design/prompts/03-media-prompts-guide.md`（参考 Google AI 视觉语言）

请为我设计并实现 `[填入你的页面需求]`：
- 保证桌面端（1440px）与移动端（390px）均无溢出与断层；
- 使用现代 CSS 动效与过渡（遵循 `prefers-reduced-motion`）；
- 完成后自查色彩对比度、键盘焦点与触控热区（参考 `skills/a11y-debugging/SKILL.md`）。
```
