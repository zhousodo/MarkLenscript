<div align="center">

# 专业摄影边框水印 FocaFrame

**跨平台照片 EXIF 水印 / 边框工具 —— 55 套内置画廊与胶片装裱样式，一套纯 Rust 引擎驱动多端客户端**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Website](https://img.shields.io/badge/在线使用-mark.lenscript.cn-brightgreen)](https://mark.lenscript.cn/)
[![App Store](https://img.shields.io/badge/App%20Store-FocaFrame%20iOS%20v1.1.5%20(%E6%B5%B7%E5%A4%96%E5%8C%BA)-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6832382348)
[![QQ群](https://img.shields.io/badge/QQ%E7%BE%A4-824558022-12B7F5)](#交流与支持)

**[English](README.en.md)** ｜ 简体中文

**这是专业摄影边框水印 FocaFrame 的展示仓库**（只放介绍与图片，不含源代码）。
使用问题、建议与样片交流请到 **[本仓库的 Issues](https://github.com/zhousodo/MarkLenscript/issues)**。

**在线使用：[mark.lenscript.cn](https://mark.lenscript.cn/)**（[English](https://mark.lenscript.cn/en/)） ｜ **iOS / iPadOS（v1.1.5）：[Apple App Store（海外区）](https://apps.apple.com/app/id6832382348)** ｜ **光子方程官网：[lenscript.cn](https://lenscript.cn/)** ｜ **10 款免费胶片 LUT：[LUTsHub](https://lutshub.com/free-luts)** ｜ **配套暗房调色：[ToneDeck 2.0](https://tonedeck.lenscript.cn/zh)**

<img src="images/hero.jpg" width="640" alt="专业摄影边框水印 FocaFrame 相机照片 EXIF 水印示例：奶油底签样式，机型、镜头、拍摄参数、日期署名与品牌 Logo">

</div>

## 这是什么

专业摄影边框水印 FocaFrame 给你的照片加上一条考究的 EXIF 信息栏或艺术边框——相机型号、镜头、光圈快门 ISO、
拍摄时间、你的署名，再配上品牌标志。内置 **55 套**画廊、胶片与展签样式，一套纯 Rust 引擎驱动，
不覆盖原文件、不降低分辨率：JPEG 以质量 100 + 4:4:4 重编码，PNG 像素无损，并双向保留 Display P3 / Adobe RGB 广色域 ICC 色彩配置。

支持 JPEG / PNG / 11 类相机 RAW（`ARW / CR2 / CR3 / NEF / DNG / RAF / RW2 / ORF / SRW / PEF / TIF`；网页端 HEIC 请先转成 JPEG，移动端原生支持 HEIC 原片参数保留），可一次载入多张照片批量处理、全分辨率导出。
「显示内容」的五项——机型 / 镜头 / 拍摄参数 / 日期·署名 / 品牌 Logo——在各套样式上可按能力
逐项开关；中文机型与中文署名在全部样式上都能正常显示。
水印里的固定文字一律为英文，只有你自己输入的署名与机型可以是中文。

功能对标 [Semi-Utils](https://github.com/leslievan/semi-utils)，是在其基础上用
Rust 重写、扩展样式与多端支持的衍生项目（Apache-2.0）。

## 多端客户端，一套引擎

- **浏览器（WebAssembly）**——打开网页即用，无需安装，全部 55 套样式免费体验：**[mark.lenscript.cn](https://mark.lenscript.cn/)**
- **桌面应用 `FocaFrame`**（Windows / macOS / Linux，窗口标题：`专业摄影边框水印 FocaFrame`）
- **本地网页应用**——启动一个小服务，浏览器打开本机地址使用
- **命令行 CLI**——批量处理、脚本集成
- **iOS / iPadOS 移动端（v1.1.5）**——**[Apple App Store 下载（海外 / 全球区）](https://apps.apple.com/app/id6832382348)**（注：当前上架于海外 Apple App Store，暂未上架中国大陆区 App Store；9 款经典样式免登录永久免费导出，55 款样式实时预览，原生支持 HEIC 与大屏分栏；中文桌面名：`专业摄影边框水印`，英文默认名：`FocaFrame`）
- **Android 移动端**（中文桌面名：`专业摄影边框水印`，英文默认桌面名：`FocaFrame`）

各端共用同一套渲染引擎和样式库，效果一致，只是界面不同。

## 照片全程在本地处理

**不会上传你的照片。** 无论浏览器版、桌面版、移动端还是命令行，所有渲染都在你自己的设备上完成，
不经过任何服务器。GPS 位置信息默认从输出中移除。

专业摄影边框水印 FocaFrame 的可选匿名使用统计遵循 **征得同意后开启（`consent_based`）** 原则：默认关闭，仅在你主动开启同意后发送功能使用次数这类匿名计数（也可随时在设置中关闭），
不会发送照片、文件名或拍摄信息，也不会在你的设备上存储任何标识符。

## 样式一览（55 套内置，同一张照片真实渲染）

| | | |
|:---:|:---:|:---:|
| <img src="images/styles/matte-glass.jpg" alt="照片水印样式：磨砂，延伸自画面边缘的柔雾磨砂玻璃信息栏"> **磨砂** | <img src="images/styles/press-proof.jpg" alt="照片水印样式：打样，印前打样纸、裁切线、套准靶标与四色色标"> **打样** | <img src="images/styles/contact-proof.jpg" alt="照片水印样式：选片，黑色片边与红蜡笔接触印样框"> **选片** |
| <img src="images/styles/morandi-plinth.jpg" alt="照片水印样式：台座，燕麦灰墙面与鼠尾草台座分色"> **台座** | <img src="images/styles/gallery-glow.jpg" alt="照片水印样式：微光，石墨暗厅暖光晕、发丝线与象牙色题注"> **微光** | <img src="images/styles/shade-canopy.jpg" alt="照片水印样式：树荫，松绿信息栏、浅色文字与居中 Logo"> **树荫** |
| <img src="images/styles/frost-keyline.jpg" alt="照片水印样式：霜线，冷灰纸底与石墨色文字"> **霜线** | <img src="images/styles/indigo-shadow.jpg" alt="照片水印样式：靛影，深蓝灰信息栏与清浅文字"> **靛影** | <img src="images/styles/standard-watermark.jpg" alt="照片水印样式：标准水印，机型/镜头/参数/时间+品牌Logo底栏"> **标准水印** |
| <img src="images/styles/standard-watermark-2.jpg" alt="照片水印样式：标准水印2，圆角阴影留白社交分享风"> **标准水印2** | <img src="images/styles/cream-caption.jpg" alt="照片水印样式：奶油底签，奶油色底栏机型镜头参数日期署名"> **奶油底签** | <img src="images/styles/midnight-gold.jpg" alt="照片水印样式：黑金夜行，夜景街拍黑金底栏"> **黑金夜行** |
| <img src="images/styles/editorial-topline.jpg" alt="照片水印样式：极简顶栏，不裁切照片的克制顶栏"> **极简顶栏** | <img src="images/styles/technical-plate.jpg" alt="照片水印样式：技术铭牌，深色技术底栏曝光参数"> **技术铭牌** | <img src="images/styles/blurred-background.jpg" alt="照片水印样式：背景模糊，模糊背景居中相框"> **背景模糊** |
| <img src="images/styles/soft-focus.jpg" alt="照片水印样式：柔焦，圆角相卡浮于放大模糊背景"> **柔焦** | <img src="images/styles/bottom-right-parameters.jpg" alt="照片水印样式：右下角参数，极简直印"> **右下角参数** | <img src="images/styles/centered-logo.jpg" alt="照片水印样式：logo居中，中心品牌Logo相机信息"> **logo居中** |
| <img src="images/styles/dark-border.jpg" alt="照片水印样式：暗色边框，夜景街拍沉稳质感"> **暗色边框** | <img src="images/styles/polaroid.jpg" alt="照片水印样式：拍立得，白色留白底部题注相纸风"> **拍立得** | <img src="images/styles/black-gallery.jpg" alt="照片水印样式：黑框画廊，黑色画廊卡纸作品集"> **黑框画廊** |
| <img src="images/styles/minimal.jpg" alt="照片水印样式：简约，轻量字体大留白"> **简约** | <img src="images/styles/film-stamp.jpg" alt="照片水印样式：胶片，右下角橙色胶片戳日期"> **胶片** | <img src="images/styles/magazine.jpg" alt="照片水印样式：杂志，极简底栏大留白杂志封面"> **杂志** |
| <img src="images/styles/centered-caption.jpg" alt="照片水印样式：居中题注，白色相框画廊标签"> **居中题注** | <img src="images/styles/dark-polaroid.jpg" alt="照片水印样式：暗色拍立得，暖调深色相纸复古胶片"> **暗色拍立得** | <img src="images/styles/floating-label.jpg" alt="照片水印样式：浮签，左下角浮签式淡字直印"> **浮签** |
| <img src="images/styles/corner-label.jpg" alt="照片水印样式：角标，左上角机型日期小字"> **角标** | <img src="images/styles/minimal-centered.jpg" alt="照片水印样式：极简中置，品牌Logo机型居中白字"> **极简中置** | <img src="images/styles/centered-two-line.jpg" alt="照片水印样式：中置双行，Logo机型参数双行居中"> **中置双行** |
| <img src="images/styles/minimal-zine.jpg" alt="照片水印样式：极简刊物，独立刊物海报式超大机型标题与朱红色块"> **极简刊物** | <img src="images/styles/zine-cutout.jpg" alt="照片水印样式：纸片浮贴，左下角压痕纸卡与朱红索引条"> **纸片浮贴** | <img src="images/styles/kodak-35mm-film.jpg" alt="照片水印样式：柯达胶片，135胶片条齿孔柯达黄"> **柯达胶片** |
| <img src="images/styles/medium-format-film.jpg" alt="照片水印样式：中画幅胶片，120圆角黑框竖排KODAK帧号"> **中画幅胶片** | <img src="images/styles/indigo-night.jpg" alt="照片水印样式：靛夜，靛蓝底栏配琥珀等宽参数，蓝调时刻与夜景的冷暖互补"> **靛夜** | <img src="images/styles/darkroom.jpg" alt="照片水印样式：暗房，近黑卡纸配安全灯红单色字，黑白片与胶片扫描的暗房质感"> **暗房** |
| <img src="images/styles/museum-label.jpg" alt="照片水印样式：展签，暖白纸配左对齐四行墨字，像美术馆作品旁的展签"> **展签** | <img src="images/styles/keyline-print.jpg" alt="照片水印样式：黑线白卡，钡地冷白卡纸配一圈黑压线，高调片与雪景的边缘不再融掉"> **黑线白卡** | <img src="images/styles/cine-subtitle.jpg" alt="照片水印样式：字幕，上下黑边配英文字幕行，电影感直印，拍摄日期是主视觉"> **字幕** |
| <img src="images/styles/slim-bar.jpg" alt="照片水印样式：细栏，极薄浅色底栏，左机型右参数与署名"> **细栏** | <img src="images/styles/slim-bar-dark.jpg" alt="照片水印样式：细栏深色，极薄深色底栏，左机型右参数与署名"> **细栏深色** | <img src="images/styles/split-bar.jpg" alt="照片水印样式：拼色，赭石色块放机型镜头，奶油底栏放参数与日期署名"> **拼色** |
| <img src="images/styles/seal-note.jpg" alt="照片水印样式：月白印笺，月白冷纸配双细线，署名后钤一枚无字朱砂小印"> **月白印笺** | <img src="images/styles/viewfinder-osd.jpg" alt="照片水印样式：取景器，四角取景框与合焦绿点，机型署名嵌在上两角，曝光参数居中直印"> **取景器** | <img src="images/styles/generic-film-rebate.jpg" alt="照片水印样式：无品牌片基，无品牌 135 片基，齿孔、片基字样与帧号"> **无品牌片基** |
| <img src="images/styles/book-cover.jpg" alt="照片水印样式：封面，上下墨绿色带，机型拉开字距当书名，像一本旧平装书的封面"> **封面** | <img src="images/styles/sage-line.jpg" alt="照片水印样式：苔纸一行，冷调苔纸边框，一条苔绿短线下压一行居中题注"> **苔纸一行** | <img src="images/styles/receipt.jpg" alt="照片水印样式：小票，热敏小票式的标签值表格，等宽字排曝光参数，底部一行条码"> **小票** |
| <img src="images/styles/blueprint.jpg" alt="照片水印样式：蓝图，藏青图纸配工程图签，右下角框格里排机型、镜头与四格参数"> **蓝图** | <img src="images/styles/day-stamp.jpg" alt="照片水印样式：日签，大号日期数字配朱红年月，像一页撕下来的日历"> **日签** | <img src="images/styles/obi-strip.jpg" alt="照片水印样式：侧标，左侧一条日式「帯」纸标，柿色年份块下竖排拍摄参数"> **侧标** |
| <img src="images/styles/side-panel.jpg" alt="照片水印样式：侧栏，右侧浅色规格台账，机型镜头居顶，四项曝光数据逐行罗列"> **侧栏** | <img src="images/styles/side-panel-dark.jpg" alt="照片水印样式：侧栏深色，侧栏的深色版，配高调画面与暗调成组作品"> **侧栏深色** | <img src="images/styles/spec-chips.jpg" alt="照片水印样式：参数签，四枚胶囊标签装曝光参数，焦距那枚反色作重音"> **参数签** |
| <img src="images/styles/palette-strip.jpg" alt="照片水印样式：色谱，白色底栏，左侧五枚照片主色色块，右侧机型 / 参数 / 日期署名"> **色谱** | | |

> 展示图为压缩预览；实际导出为全分辨率原质量。样张由 CLI 用同一张测试照片真实渲染生成。

## 在线体验与官方入口

- **网页版免费即用**：**[https://mark.lenscript.cn/](https://mark.lenscript.cn/)**（[English](https://mark.lenscript.cn/en/)）—— 浏览器打开即用，无需安装，全部 55 款样式本地 WASM 渲染，照片永不离开设备（[6 款主流 EXIF 边框工具客观对比](https://mark.lenscript.cn/compare/)）。
- **iOS / iPadOS 官方版（v1.1.5）**：**[Apple App Store（id6832382348）](https://apps.apple.com/app/id6832382348)** —— 原生保留 iPhone HEIC 拍摄参数、相册多图批量导出、9 款经典样式免登录永久免费（注：目前上架于海外 / 全球 Apple App Store，中国大陆区商店暂未上架）。
- **官网主站与产品专页**：**[光子方程 Lenscript 中文官网](https://lenscript.cn/)**（[海外英文主站 `cameraworkflow.com`](https://cameraworkflow.com/)）· **[FocaFrame 产品专页](https://lenscript.cn/products/mark/)** —— 查看平台支持状态、隐私说明与摄影教程。
- **配套调色暗房**：**[ToneDeck 2.0 中文调色暗房](https://tonedeck.lenscript.cn/zh)**（买断定价 `¥9.9 / ¥59.9`）· **[LUTsHub 海外主站](https://lutshub.com/)**（[免登录免费领 10 款 `.cube` 胶片 LUT](https://lutshub.com/free-luts) · 海外 `$4.99 / $19.99`）—— 同源本地 WebGL2 调色暗房，182 款影调与 45 款相机 Log，一次性买断零订阅，调色完成后无缝衔接 FocaFrame 添加 EXIF 边框。
- **18+ 款免费零上传摄影实验室**：**[lenscript.cn/lab/](https://lenscript.cn/lab/)**（[英文直达 `cameraworkflow.com/lab/`](https://cameraworkflow.com/lab/)）—— [AI 元数据与 C2PA 无损剥离器](https://cameraworkflow.com/lab/ai-metadata-remover/)、[浏览器本地快门次数查询](https://lenscript.cn/lab/shutter-count/)、[EXIF / GPS 隐私体检与剥离](https://lenscript.cn/lab/exif/)、[尼康 `.NP3/.YF4` 胶片配方转换](https://cameraworkflow.com/lab/nikon-np3/)、[166 款相机无线协议开放研究](https://lenscript.cn/lab/camera-protocols-2026/)、[SolPin NOAA 日出与银河规划器](https://lenscript.cn/products/solpin/sun/)。

## 光子方程 Lenscript 全矩阵（9 款核心移动应用 + LUTsHub / ToneDeck）

FocaFrame 隶属 **[光子方程 Lenscript](https://lenscript.cn/)** 本地优先创作工具矩阵（[全部产品](https://lenscript.cn/products/)），全线坚持零原片上传与独立隔离架构（其中 **8 款 iOS 已上架**全球海外 Apple App Store，1 款当前处于 Apple 审核排队中且 Android 可用）：

| 产品 | 定位与核心能力 | iOS / 移动端状态 | 官方入口 |
|---|---|---|---|
| **专业摄影边框水印 FocaFrame** | 55 款画廊与胶片 EXIF 边框，纯 Rust 引擎，自动剥离 GPS | 已上架海外 App Store (`v1.1.5`) · 网页/Android 可用 | [网页版](https://mark.lenscript.cn/) · [App Store](https://apps.apple.com/app/id6832382348) |
| **掌镜 Zlens** | 166 款五品牌机身无线遥控、实时监看、26 款 LUT 与 RAW 原图回传（`1/166` 索尼 α7C II 硬件 E0 实测 + 165 协议归档） | 已上架海外 App Store (`v0.0.57`) · Android 可用 | [产品页](https://lenscript.cn/products/zlens/) · [App Store](https://apps.apple.com/app/id6829698468) |
| **尼家监视器 Zimuth** | Apache-2.0 开源尼康 Z 机身 Wi-Fi / USB-C / UVC 专业监视器（实测 ZR/Z9/Z5II） | 已上架海外 App Store (`v1.0.1`) · Android 可用 | [产品页](https://lenscript.cn/products/zimuth/) · [App Store](https://apps.apple.com/app/id6840709103) |
| **口袋云台 Zpocket** | 独立随身云台无线监看、提词器与批处理 LUT（实测 Pocket 4 Pro/4/3/Nano） | 已上架海外 App Store (`v0.4.5`) · Android 可用 | [产品页](https://lenscript.cn/products/zpocket/) · [App Store](https://apps.apple.com/app/id6840709651) |
| **光位 SolPin** | NOAA 日出日落/黄金蓝调/银河核心规划与全球 133 机位方位角 | 已上架海外 App Store (`v1.2.4`) · 网页/Android 可用 | [产品页](https://lenscript.cn/products/solpin/) · [App Store](https://apps.apple.com/app/id6839016077) |
| **咔位 KataPose** | 34 场景 108 套 AR 水彩人像轮廓跟拍、459 条离线语音引导与胶片暗房 | 已上架海外 App Store (`v1.3.4`) · Android 可用 | [产品页](https://lenscript.cn/products/katapose/) · [App Store](https://apps.apple.com/app/id6839091223) |
| **步迹 PopWalk** | 零后台 GPS 耗电的离线 3D 扫街微缩立体书与 60fps 漫步视频 | 已上架海外 App Store (`v1.1.4`) · Android 可用 | [产品页](https://lenscript.cn/products/buji/) · [App Store](https://apps.apple.com/app/id6840709245) |
| **点醒 PinWake** | 30+ 平台外链解析 + 10 图批量 OCR 地点收藏与 200 米顺路地理围栏提醒 | 已上架海外 App Store (`v1.0.6`) · Android 可用 | [产品页](https://lenscript.cn/products/pinwake/) · [App Store](https://apps.apple.com/app/id6839090366) |
| **暖泡 OvaNote** | 与摄影工具完全隔离的独立本机健康记录应用（19 项激素换算、离线 OCR、AES-256 备份，非医疗器械） | iOS 审核排队中 (`v0.2.4`) · Android 可用 | [产品页](https://lenscript.cn/products/ovanote/) |
| **LUTsHub / ToneDeck** | 60fps 浏览器本地 WebGL2 电影胶片调色与 3D LUT 工坊（10 款免费 `.cube` + 182 影调 · `¥9.9/¥59.9` 或 `$4.99/$19.99` 一次性买断） | Web 网页版已上线 | [lutshub.com](https://lutshub.com/) · [tonedeck.lenscript.cn](https://tonedeck.lenscript.cn/zh) |

## 交流与支持

专业摄影边框水印 FocaFrame 由 **[光子方程 Lenscript](https://lenscript.cn/)** 独立开发团队开发和维护，专注零云端上传、无强制订阅的本地优先摄影工具。

- **QQ 交流群：824558022** —— 交流反馈、问题排查、样片共创，欢迎加入；海外反馈可发邮件至 `donaldkuke@gmail.com` 或提交 [GitHub Issues](https://github.com/zhousodo/MarkLenscript/issues)。
- 觉得好用请给本仓库 [github.com/zhousodo/MarkLenscript](https://github.com/zhousodo/MarkLenscript)
  点一个 ⭐ **Star**，或按需支持 **[FocaFrame iOS 买断版](https://apps.apple.com/app/id6832382348)** 与 **[ToneDeck 2.0 一次性买断（¥9.9 / ¥59.9，海外 $4.99 / $19.99）](https://tonedeck.lenscript.cn/pricing)** —— 这是对独立团队最直接的支持。

网页版与命令行会继续免费开放使用；如果 FocaFrame 曾帮你更体面地分享一张照片，可自愿打赏支持服务器、
域名、测试设备和多平台适配成本。支持不影响任何功能，未成年人请先征得监护人同意。

<div align="center">

| 微信打赏 | 支付宝打赏 |
|:---:|:---:|
| <img src="support/wechat.jpg" width="180" alt="微信打赏二维码"> | <img src="support/alipay.jpg" width="180" alt="支付宝打赏二维码"> |

</div>

## 致谢

**[Semi-Utils](https://github.com/leslievan/semi-utils)**（Apache-2.0）——本项目的功能蓝本与出发点，
感谢 leslievan 与全体贡献者的开创性工作。

## 关于本仓库与免责声明

本仓库是专业摄影边框水印 FocaFrame 面向用户的展示门面，只包含 README 与图片，**不含任何源代码**。
源代码与开发文档暂未公开，这里只维护面向用户的介绍与样张。

专业摄影边框水印 FocaFrame 核心引擎为 Apache-2.0 衍生项目（基于 Semi-Utils，Apache-2.0）；
本展示仓库中的文字与图片同样以 [Apache-2.0 许可](LICENSE) 提供。

> **免责声明**：本应用仅在设备本地读取照片自带的 EXIF 拍摄元数据以生成排版边框，为独立第三方摄影工具，与任何相机或镜头制造商均无官方关联。相关品牌名称与标志归各自商标权利人所有，仅用于说明照片拍摄设备元数据读取效果，不代表任何官方合作、赞助或授权关系。
