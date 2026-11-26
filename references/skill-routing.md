# 专业 Skill 路由

风格说明决定画面长什么样、怎么动。分镜列出需要的素材和动作。再按当前要交付的东西查工具：一张插画、一条运镜提示词、一段专项动画，或一条带声音和字幕的成片。

## 怎么选与怎么交接

1. 用户指定某个项目、框架或 Skill 时优先用它。有现成工程时从它的工作目录查依赖、已有脚本和本地技能。读与当前版本匹配的资料。
2. 新项目先看分镜，找出当前需要的能力。读取对应的上游入口及它引用的画法或合成规则。同一片可以组合多个工作流，关键参数仍留在本片的分镜里。
3. 本地没装时可以直接阅读上游入口和对应依赖文档。现有工具能复现效果时照样完成。只有要执行特定工具才设置必要依赖，按任务范围处理安装、账号、额度和上传。
4. 交接要包含观看目标、固定风格规则、该镜初态/动作/落幅、画幅、来源、字幕或关键时刻。要回收的是关键帧、提示词、合成源码或成片，明确指定其中一种。

## 素材与专项镜头

| 需要解决的事 | 读取哪个入口 | 交给它什么 / 带回什么 |
| --- | --- | --- |
| 为手绘、蜡笔、水墨、皮影、纸雕或像素画面准备静态插画 | [hand-drawn-styles](https://github.com/threerocks/hand-drawn-styles/blob/main/SKILL.md) | 输入画风、原创主体、参考图与画幅。得到图像提示词或带参考图的调用包，再由图像工具出素材 |
| 为生成视频写动作和运镜 | [Video Prompt Reverse](https://github.com/luozhilzh/video-prompt-reverse/blob/main/SKILL.md) | 输入参考时间码、新主题、动作和光线要求。得到分镜提示词与连续性锚点，再交给视频生成工具 |
| 让笔迹随着字幕逐步出现 | [SRT 白板动画 Skill](https://github.com/geeklee/srt-whiteboard-animation/blob/main/SKILL.md) | 输入带时间码的 SRT 字幕、分幕和线稿方案，通过分区标注与笔迹渲染得到白板视频 |
| 可操作网页、相机控制和慢动作复拍 | [仿真录制 Skill](https://github.com/songofhawk/science-video-from-simulation/blob/main/SKILL.md) | 传动作目标、初态、机位、触发帧与速度。带回复拍方法、可操作工程及镜头素材 |

纯白板片可以直接用专项流程交付 MP4。混合片可以先生成白板段，再与实录或其他动效一起合成。

## 合成与渲染

把素材、程序动画、声音与字幕放进同一时间轴并导出。有现成剪辑工程就沿用。需要用代码合成时，HyperFrames 和 Remotion 是同一环节的两种框架，都能实现不同画风。按现有代码和组件需求选择。

| 现有工程或实现需求 | 读取哪个入口 | 主要交付 |
| --- | --- | --- |
| HTML/CSS/GSAP 的网页式合成、叠层与字幕 | [HyperFrames Skill](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/SKILL.md) | 合成工程、预览与渲染文件 |
| React 组件复用、程序化动效或数据驱动画面 | [Remotion 官方 Skills](https://github.com/remotion-dev/skills/blob/main/skills/remotion-best-practices/SKILL.md) | React 合成、预览与渲染文件 |

## 找参考

需要观察色彩、运镜、转场或节奏时，从案例库找参考片并记录时间码。把观察写回本片的风格说明和镜头表。 [Awesome AI Motion](https://github.com/guanmo-ai/awesome-ai-motion) · [Awesome Opus Videos](https://github.com/yihui-dev/awesome-opus5-5-videos)

## 组合示例

- **博物绘本。** 用 hand-drawn 给原创角色和标本做插画锚点，用现有 HTML 或 React 工程做独立的视差、标签和转场。
- **实录证据 + 逐笔讲解。** 先剪实拍，旁白提及看不见的结构时切到 SRT 白板，画完回到同一个证据动作。
- **产品演示 + 电影化片头。** 产品操作用实录，开场可用 Video Prompt Reverse 筹划一段有明确机位和动作的插镜。录屏、图注和字幕由 HyperFrames 或 Remotion 合成。
- **等距流程。** 有现成 SVG/Canvas 或三维工程时直接用其相机和动画入口。若主要难点是 3D 结构，优先选能控制模型与镜头的工具，最终导出接回时间轴。

上游 Skill 负责其工具的细节。本片保留风格说明与镜头决策，避免把一种工具的默认审美和默认交付模式带到所有视频里。
