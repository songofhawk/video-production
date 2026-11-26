# 专业 Skill 路由

把本 Skill 用作制作入口：它提供风格、分镜和验收。遇到专业画法或引擎时，打开对应项目的入口，实际阅读该 Skill 及它引用的配方或合成规则，再把本片的风格说明、镜头与素材交给它。

## 怎么选与怎么交接

1. 用户指定某个项目、框架或 Skill 时优先用它。有现成工程时从它的工作目录查依赖、已有脚本和本地技能。读与当前版本匹配的资料。
2. 新项目先确定缺的能力：静态风格、运动分析、动画引擎、素材剪辑或全片合成。按下表只加载需要的入口。可以组合两个以上的能力，同一镜头参数仍留在本片的分镜里。
3. 本地没装时可以直接阅读上游入口和对应依赖文档。现有工具能复现效果时照样完成。只有要执行特定工具才设置必要依赖，按任务范围处理安装、账号、额度和上传。
4. 交接要包含观看目标、固定风格规则、该镜初态/动作/落幅、画幅、来源、字幕或关键时刻。要回收的是关键帧、提示词、合成源码或成片，明确指定其中一种。

| 需要解决的事 | 读取哪个入口 | 交给它什么 / 带回什么 |
| --- | --- | --- |
| 手绘、蜡笔、水墨、皮影、纸雕、像素等关键帧 | [hand-drawn-styles 的 Skill](https://github.com/threerocks/hand-drawn-styles/blob/main/SKILL.md) | 传风格名或配方、原创新主体、锚点与画幅。带回提示词或带参考图的调用包。后续由图像工具生成素材，再交给动画层 |
| SRT 驱动的逐笔白板视频 | [SRT 白板动画 Skill](https://github.com/geeklee/srt-whiteboard-animation/blob/main/SKILL.md) | 传 SRT、分幕和统一的线稿方向。按它的区域标注、遮罩与笔迹方式出样片，先看画笔顺序与字幕 |
| 从参考片提炼运镜，或为生成式插镜写提示词 | [Video Prompt Reverse](https://github.com/luozhilzh/video-prompt-reverse/blob/main/SKILL.md) | 传参考及时间码、新主题、需要保留的动作与光线。带回分镜级提示词和跨镜头一致性锚点，交给选定的生成工具 |
| 当前工程是 HyperFrames，或计划以 HTML/CSS/GSAP 做合成、叠层与字幕 | [HyperFrames Skill](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/SKILL.md) | 传素材、镜头时间轴和画幅。读项目对应版本的合成、预览与 CLI 说明。带回可寻址的合成和实际渲染文件 |
| 当前工程是 Remotion，或需要 React 组件复用、可预览的数据动效 | [Remotion 官方 Skills](https://github.com/remotion-dev/skills/blob/main/skills/remotion-best-practices/SKILL.md) | 传合成尺寸、帧率、样式规则和媒体时间。按当前工作读取 markup、captions、render 或 maps 等引用，交付组件与目标导出 |
| 可操作网页、相机控制和慢动作复拍 | [仿真录制 Skill](https://github.com/songofhawk/science-video-from-simulation/blob/main/SKILL.md) | 传动作目标、初态、机位、触发帧与速度。带回复拍方法、可操作工程及镜头素材 |
| 找成熟作品的色彩、动作、转场或节奏 | [Awesome AI Motion](https://github.com/guanmo-ai/awesome-ai-motion)、[Awesome Opus Videos](https://github.com/yihui-dev/awesome-opus5-5-videos) | 看片并记时间码、动作特征和它适合承担的任务。案例库给灵感与观察依据，制作仍回到本片的素材、风格规则和引擎 |

## 组合示例

- **博物绘本。** 用 hand-drawn 给原创角色和标本做插画锚点，用现有 HTML 或 React 工程做独立的视差、标签和转场。
- **实录证据 + 逐笔讲解。** 先剪实拍，旁白提及看不见的结构时切到 SRT 白板，画完回到同一个证据动作。
- **产品演示 + 电影化片头。** 产品操作用实录，开场可用 Video Prompt Reverse 筹划一段有明确机位和动作的插镜。录屏、图注和字幕由 HyperFrames 或 Remotion 合成。
- **等距流程。** 有现成 SVG/Canvas 或三维工程时直接用其相机和动画入口。若主要难点是 3D 结构，优先选能控制模型与镜头的工具，最终导出接回时间轴。

上游 Skill 负责其工具的细节。本片保留风格说明与镜头决策，避免把一种工具的默认审美和默认交付模式带到所有视频里。
