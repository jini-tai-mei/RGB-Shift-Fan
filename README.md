![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Domain: PC Cooling](https://img.shields.io/badge/Domain-PC%20Cooling-blue)
![Status: Hardware Concept](https://img.shields.io/badge/Status-Hardware%20Concept-orange)

**[🇬🇧 English](README_EN.md) | [🇨🇳 简体中文](README.md)**

# RGB-Shift-Fan
正叶风扇“平移”发光技术开源 | Shifting RGB to the rear frame for 100% airflow.

**💡 设计原则 (Core Principle)**
> **“既然正叶风扇翻装后无法透光，那就将光源直接移至背面外框。”**
> *(Since a standard pull-fan hides the RGB when flipped, shift the light to the rear frame.)*


## 📖 项目背景 (The Problem)

在 PC DIY 领域，玩家为了机箱底部或侧面的进风，经常面临两难选择：

1. **购买反叶风扇**：为了保证玩家能看到 RGB，反叶风扇在流体力学上做了大量妥协，导致风压和风量远低于同价位正叶风扇，且价格昂贵（反叶税）。
2. **正叶风扇翻装**：虽然保住了满血性能，但背面是丑陋的电机十字支架，不仅看不到灯光，还极其破坏机箱美感。
   *(注：市面上少量的“双面发光风扇”虽然能解决，但价格极其高昂。)*

## 🛠️ 核心方案：平移技术 (The Solution)

本设计利用极简的**“平移”**思维，不改变任何气动结构与电机支架：

* **空间平移**：将原本在正面的灯带/导光条，直接平移嵌入至外框的背面端面（出风侧）。
* **技术平移**：100% 复用现有的 FPC 走线、乳白均光板、贴片灯珠等成熟供应链技术，只需在现有正叶模具上微调开槽，成本极低。

## 🚀 工程优势 (Engineering Advantages)

* 🌪️ **零气动干涉**：灯带隐藏在外框死角，不阻挡任何气流，风压风量 100% 满血。
* 🛡️ **绝对结构安全**：完美避开电机支架的高震动受力区，杜绝共振形变与断轴风险。
* 💰 **潜在成本优势**：100% 复用成熟供应链、不改动核心模具，若未来落地，成本有望控制在较低水平。


## 🌐 关于发布平台与个人官网 (About the Author & Platform)

*   💻 **作者个人主页 / Author's Website**：[https://jini-tai-mei.com](https://jini-tai-mei.com)
*   🌪️ **本项目独立演示站 / Live Demo**：[https://rgb-shift-fan.jini-tai-mei.com](https://rgb-shift-fan.jini-tai-mei.com)
*   📖 **CSDN 技术解析**：[【开源硬件】正叶风扇“平移”发光技术](https://blog.csdn.net/2501_93233255/article/details/171556214)
*   📱 **酷安首发动态**：*用户名：一些小想法*，[官方原帖（App 扫码查看）](https://www.coolapk.com/feed/74918696) · [网页直接阅读（备用镜像）](https://coolapk-desktop-latest.onrender.com/feed/74918696?scrollTo=top)
*   🎥 **B站概念演示视频**：[既然正叶翻过来看不到光，那就把光移到背面去【开源硬件】](https://www.bilibili.com/video/BV1bWCozKENB/)

*(注：个人官网及演示站均为纯原生 HTML+CSS 手搓，无 JavaScript，极速加载且安全。)*


## 🎨 概念演示与设计手稿 (Media & Design Draft)

> 🎥 **概念视频设想 (Hand-drawn Concept Animation)**
> 
> *(由于本人不具备 3D 动画制作能力，此演示采用 Windows 画图软件手工录屏。机位锁死，仅有光源平移，直观展示物理逻辑。)*

**“空间平移”物理侧视图：**
<img width="1253" height="577" alt="Recording 2026-12-12 at 09 51 08" src="https://github.com/user-attachments/assets/ad7a3144-9113-44de-b21d-caea7f68ca88" />


**初版手绘原稿：**
<img width="1800" height="4000" alt="IMG_20261107_220312" src="https://github.com/user-attachments/assets/c8a01d0f-62ea-4b03-b979-e6412c9bee3a" />

**2.0版 核心结构图解：**
<img width="1800" height="4000" alt="IMG_20261113_204413" src="https://github.com/user-attachments/assets/ffce614c-ba70-4c6d-8eec-9dab0c8283fd" />

*⚠️ **免责声明 (Disclaimer)**：此 3D 渲染图/手绘图仅供直观展示“平移”理论的结构逻辑，未经任何流体力学测试与物理打样验证。本人并非专业建模师，强烈不建议任何人直接基于此图进行实物开模，若您执意尝试导致硬件损坏，本人概不负责。*


## 🛠️ V2.0 进度说明与合作招募 (V2.0 Progress & Collaboration)

坦白讲，目前推进受限：本人暂无剪辑/建模基础，加上设备只有一台压榨到极限的 N100（12GB 内存），Fusion 360 渲染和视频导出都慢得物理级离谱。

但我正在筹备 V2.0，需要时间。如果有在 **3D 建模、渲染、剪辑、特效** 等相关领域精通的大佬，愿意合作，非常欢迎。

先声明：本项目纯为爱发电，**没有钱财酬劳**。我不是全能的人，但总有人对某个领域精通。

**合作方式**：
- 在 GitHub 提交 [Issue](https://github.com/jini-tai-mei/RGB-Shift-Fan/issues)
- 发送 B 站私信 [基泥苔煤小老鼠](https://space.bilibili.com/2106449418)
- 在 B 站视频评论区留言 [既然正叶翻过来看不到光，那就把光移到背面去【开源硬件】](https://www.bilibili.com/video/BV1bWCozKENB)

所有参与贡献的人，我都会永远写在 GitHub 的 `README.md` 里。

> 探索 → 理解 → 创新，开源不设门槛，但求志同道合。

## 📝 项目声明 (Notes)

1. **关于语言与表达 (About Language)**：
   本项目主理人母语为中文。英文 README 由翻译工具辅助生成，如有术语不准确或表述不清之处，敬请谅解，欢迎提交 PR 指正。

2. **关于开源授权 (License)**：
   本项目的文字与设计手稿以 MIT 协议开放，欢迎传阅、学习、修改及商用衍生，请务必保留原作者署名。
   注意：当前公开的是纯概念与手绘原稿，不含可直接用于 3D 打印或开模的工程文件；任何实物化都需由实施者自行完成结构设计与验证。
   
3. **关于其他平台 (Other Platforms)**：
   首发手稿及动态在酷安与 CSDN，完整链接见文末或评论区。全网同名/同人，欢迎查证防伪。

⚠️ **注意：本项目目前处于纯概念构思阶段（Concept Only），不包含现成的 3D 打印或开模文件。欢迎有大神能根据概念图把它做出来。**
> *Note: This project is a pure concept (Concept Only). No ready-to-3D-print or tooling files are included. Big respect to anyone who can build it from the concept sketches.*   
