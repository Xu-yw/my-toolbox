# 官方生图 / 视频提示词公式 & Google AI 视觉语言速查

用于在设计前端页面时配套生成高质量 Hero 配图、产品展示图、动效背景视频，以及制定 AI 时代品牌视觉语言。

---

## 一、Nano Banana 官方图像提示词公式

- **官方原址**：https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana

### 1. 五段式结构公式（按顺序写，别堆关键词）
1. **Subject（主体）**：明确核心对象是谁/是什么，材质、形态、细节特征。
2. **Action & Setting（动作与场景）**：主体在做什么，身处什么环境（如极简摄影棚、晨光桌面）。
3. **Composition & Framing（构图与画幅）**：机位角度、景别（微距/广角/俯拍）、明确画幅比例（`16:9`、`1:1`、`9:16`）。
4. **Lighting & Style（光影与媒介风格）**：商业摄影 / 3D 渲染 / 扁平矢量插画；主光源方向与氛围（柔光、逆光边缘光）。
5. **Constraints & Identity Locks（约束与锁定）**：明确禁忌与留白要求（如“右侧留出干净暗色文案区”、“无水印”、“保持品牌几何形状不变”）。

### 2. 图像迭代编辑四条铁律
- **写清 Keep 子句**：改图结尾务必显式声明不变项（`keep the product shape, logo, and primary lighting unchanged`）。
- **精准指代区域**：用位置和明确对象名描述修改目标，避免模型误改背景。
- **基于主图分支微调**：先定一张满意的母图，再用短指令增量迭代，不要每次从头重写。
- **最后再放大（Upscale Last）**：构图和细节定稿后再做 2K/4K 放大与精细文字渲染。

---

## 二、Veo 3.1 官方视频提示词公式

- **官方原址**：https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1

### 1. 五要素导演级公式（告别盲抽）
1. **Cinematography（镜头语言）**：运镜与构图（如 `slow push-in`、`180-degree arc shot`、微距跟拍、固定机位）。
2. **Subject（主体）**：具体清晰的视觉主体描述。
3. **Action（单一主动作）**：**每次只安排一个核心动作**，避免画面崩坏或节奏混乱。
4. **Context（环境背景）**：场景细节、空间深度与环境元素。
5. **Style & Ambiance（风格与氛围）**：布光、色彩分级、胶片/科技质感与情绪基调。

### 2. 进阶玩法
- **原生音画同步**：可直接在提示词中写明环境音、音效或人物对白，让视频与声音同步生成。
- **图生视频 / 首尾帧控制**：先用 Nano Banana 生成高质量首帧（或首尾帧）界面/产品视觉图，再交给 Veo 3.1 驱动运镜，可控度远高于纯文生视频。

---

## 三、Google AI 时代视觉识别语言（设计美学参考）

- **官方原址**：https://design.google/library/google-ai-era-visual-identity

在做 AI 产品或现代科技感界面时，可直接借鉴以下 4 个核心思路：
1. **“能量感（Energy）”隐喻**：AI 界面不是静态等待指令的工具，而是正在倾听、推理和生成的有机体——用**柔和发光渐变、半透明层次、细腻微动效脉冲**传达活跃状态（可搭配 `../design-md/examples/atmospheric-glass/DESIGN.md`）。
2. **克制用色（单主色优先）**：避免在拥挤界面里到处铺满多色撞色；核心入口/品牌时刻使用多色光晕，具体功能模块用**单一主色调**提升识别速度。
3. **手工调和渐变色**：不要机械调亮/调暗做渐变，让邻近色相自然过渡（如红向洋红/粉过渡、蓝向电光青过渡），渐变会显得通透高级而非发灰发脏。
4. **现代无衬线字体与细节打磨**：优先选用字重与字宽可变、几何与人文兼顾的现代无衬线字体（如 Google Sans Flex / Inter / Plus Jakarta Sans + 清晰中文字体栈）。
