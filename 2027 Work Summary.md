# 2027 · Work Report

[首页 / Home](README.md) · [2024](2024%20Work%20Summary.md) · [2025](2025%20Work%20Summary.md) · [2026](2026%20Work%20Summary.md) · [2027](2027%20Work%20Summary.md)

> Robotic Real-to-Sim · Hybrid simulation · Long-horizon manipulation · Edge inference · NearLink AIEP · DORA · Robot navigation and learning

## Visual overview · 图像概览

### [Milestone 1 · 仿真与边端推理](#milestone-1)

<table>
<tr>
<td width="33%" align="center"><a href="#work-1-1"><img src="assets/reports/visuals/2027-1.1-icon.svg" width="250" alt="相机采集与三维高斯重建" /><br/><b>1.1 · 3DGS 虚实重建</b></a></td>
<td width="33%" align="center"><a href="#work-1-2"><img src="assets/reports/visuals/2027-1.2-icon.svg" width="250" alt="碰撞网格与渲染外观对齐" /><br/><b>1.2 · Nexus + GS 仿真</b></a></td>
<td width="33%" align="center"><a href="#work-1-3"><img src="assets/reports/visuals/2027-1.3-icon.svg" width="250" alt="机械臂执行插装并验证进度" /><br/><b>1.3 · 长时程操作沙箱</b></a></td>
</tr>
</table>

<table>
<tr>
<td width="50%" align="center"><a href="#work-1-4"><img src="assets/reports/visuals/2027-1.4-icon.svg" width="250" alt="智能眼镜与手机无线协作" /><br/><b>1.4 · 边端 AI 推理</b></a></td>
<td width="50%" align="center"><a href="#work-1-5"><img src="assets/reports/visuals/2027-1.5-icon.svg" width="250" alt="跨设备指令重试与执行确认" /><br/><b>1.5 · 星闪 AIEP</b></a></td>
</tr>
</table>

### [Milestone 2 · 数据流、导航与机器人学习（暂定）](#milestone-2)

<table>
<tr>
<td width="33%" align="center"><a href="#work-2-1"><img src="assets/reports/visuals/2027-2.1-icon.svg" width="250" alt="数据流节点之间的契约检查" /><br/><b>2.1 · DORA 1.x 数据流</b></a></td>
<td width="33%" align="center"><a href="#work-2-2"><img src="assets/reports/visuals/2027-2.2-icon.svg" width="250" alt="车辆沿地图路径行驶" /><br/><b>2.2 · DORA-NAV 导航</b></a></td>
<td width="33%" align="center"><a href="#work-2-3"><img src="assets/reports/visuals/2027-2.3-icon.svg" width="250" alt="机器人学习工作台与回合记录" /><br/><b>2.3 · DoRobot Studio</b></a></td>
</tr>
</table>

<sub>主题图标 / Topic icons · 点击图标查看对应工作。</sub>

## At a glance · 工作概览

| 工作 / Work | 核心问题 / Research question |
| :--- | :--- |
| [1.1 · Survey](#work-1-1) | 如何分别验证视觉重建、接触动力学与真机迁移？ |
| [1.2 · Work proposal](#work-1-2) | 如何让每帧图像与物理状态、动作严格对应？ |
| [1.3 · Research paper](#work-1-3) | 何时可以确认任务进度，何时可以复用新技能？ |
| [1.4 · Standards survey](#work-1-4) | 如何确认推理结果对应哪次观测、到达时是否仍然有效？ |
| [1.5 · NearLink AIEP](#work-1-5) | 如何验证跨设备观测对齐，并防止指令重发导致重复执行？ |
| [2.1 · DORA 1.x](#work-2-1) | 如何用数据契约约束节点之间的交互？ |
| [2.2 · DORA-NAV](#work-2-2) | 转向受限、位姿有噪声时，车辆如何双向跟踪短路径？ |
| [2.3 · DoRobot Studio](#work-2-3) | 如何对齐观测与动作，并验证学习回合的完整性？ |

---

<a id="milestone-1"></a>

## Milestone 1 · Robotic Simulation, Long-Horizon Manipulation and Edge AI Standards

**机器人仿真、长时程操作与边端 AI 标准**

**Milestone Summary:** When can a robot act on an observation? The 3DGS survey separates visual realism from evidence of accurate contact dynamics and policy transfer. The Nexus + GS proposal links rendered frames to physical states and actions. The sandbox paper uses precision insertion to illustrate how a robot can verify progress before moving on. Two standards studies extend this question across devices. They propose tests for matching inference results to observations, rejecting stale results and preventing duplicate actions when a command is retried.

**里程碑概述**：机器人何时可以依据一次观测采取行动？3DGS 综述区分了视觉逼真度、接触动力学精度和策略迁移效果。Nexus + GS 提案将渲染图像与物理状态、动作逐帧对齐。仿真沙箱论文以精密插装为例，说明如何结合物理条件与视觉证据确认任务进度。短距无线调研和星闪 AIEP 专题分析进一步讨论跨设备推理，提出测试方法，验证结果能否匹配原始观测、过期结果能否被识别，以及重发指令会不会导致重复执行。

<a id="work-1-1"></a>

### 1.1 · 🔍 Survey. 3D Gaussian Splatting for Robotic Real-to-Sim: Methods, Evaluation, and Challenges

<p align="center"><a href="assets/reports/visuals/2027-1.1.png"><img src="assets/reports/visuals/2027-1.1-icon.svg" width="320" alt="相机采集与三维高斯重建" /></a></p>

[查看原示意图 / View diagram](assets/reports/visuals/2027-1.1.png)

[Paper · EngrXiv ](https://engrxiv.org/preprint/view/9111/version/11652)

The survey compares how 3DGS methods represent appearance, contact geometry and dynamics, and asks what evidence each evaluation supports.

综述梳理高斯外观、接触几何与动力学的耦合方式，区分重建质量、动作预测与策略迁移各自需要的评测证据。

📄 [English PDF](2027doc/3DGS_Real2Sim_English_Survey_Enhanced.pdf) · [中文 PDF](2027doc/3DGS_Real2Sim_中文_综述质量提升稿.pdf)

<a id="work-1-2"></a>

### 1.2 · 🛠️ Work Proposal. Building the Engineering Foundation: Nexus + GS (Gaussian Splatting)

<p align="center"><a href="assets/reports/visuals/2027-1.2.svg"><img src="assets/reports/visuals/2027-1.2-icon.svg" width="320" alt="碰撞网格与渲染外观对齐" /></a></p>

[查看原示意图 / View diagram](assets/reports/visuals/2027-1.2.svg)

Nexus computes motion, meshes provide collision geometry, and Gaussian splats reproduce appearance. Shared identifiers link each frame to its simulation state and asset version.

方案由 Nexus 计算运动，网格提供碰撞几何，高斯泼溅还原场景外观。统一标识让每帧图像都能追溯到对应的物理状态与资产版本。

📄 [English PDF](2027doc/Building_the_Engineering_Foundation_Nexus_plus_GS_EN.pdf) · [中文 PDF](2027doc/构建工程底座_Nexus_plus_GS_修订版.pdf)

<a id="work-1-3"></a>

### 1.3 · 🤖 Research Paper. A Robotic Simulation Sandbox for Long-Horizon Manipulation: Gated Memory, Skill Evolution, and a Multiphysics Data Loop

<p align="center"><a href="assets/reports/visuals/2027-1.3.svg"><img src="assets/reports/visuals/2027-1.3-icon.svg" width="320" alt="机械臂执行插装并验证进度" /></a></p>

[查看原示意图 / View diagram](assets/reports/visuals/2027-1.3.svg)

[Paper · Research Square](https://www.researchsquare.com/article/rs-12112703/v1)

The proposed sandbox separates three decisions: when execution ends, when to record progress and when to release a revised skill.

论文提出数据与技能两条闭环，通过门控记忆区分动作结束与进度验收，并用独立确认集评估候选技能。

📄 [English PDF](2027doc/Robotic_Simulation_Sandbox_Academic_Revision_EN%20revised.pdf) · [中文 PDF](2027doc/机器人仿真沙箱_学术修订版_CH-%20revised.pdf)

<a id="work-1-4"></a>

### 1.4 · 📶 短距无线与边端AI推理标准调研报告

<p align="center"><a href="assets/reports/visuals/2027-1.4.png"><img src="assets/reports/visuals/2027-1.4-icon.svg" width="320" alt="智能眼镜与手机无线协作" /></a></p>

[查看原示意图 / View diagram](assets/reports/visuals/2027-1.4.png)

**Short-Range Wireless and Edge AI Inference Standards** · The survey uses smart glasses that send a question over Bluetooth and an image over Wi-Fi to show how a phone can pair the question with the wrong frame. It proposes tests for out-of-order messages, expired results and retries.

智能眼镜通过蓝牙发送问题、通过 Wi-Fi 上传图像，手机可能误用上一帧作答。报告建议用任务标识关联问题、观测与推理结果，并通过乱序、过期和重发测试验证不同实现的处理是否一致。

📄 [中文 PDF](2027doc/短距无线与边端AI推理标准调研报告.pdf)

<a id="work-1-5"></a>

### 1.5 · 📡 星闪AIEP标准专题分析

<p align="center"><a href="assets/reports/visuals/2027-1.5.png"><img src="assets/reports/visuals/2027-1.5-icon.svg" width="320" alt="跨设备指令重试与执行确认" /></a></p>

[查看原示意图 / View diagram](assets/reports/visuals/2027-1.5.png)

**NearLink AIEP Standards Analysis** · The report proposes interoperability tests between two independent implementations. Can compact messages preserve task identifiers, can the receiver align multiple observations, and can it recognize a retried command after a lost acknowledgment?

报告建议对照 AIEP 草案，用两套独立实现开展互操作测试，检查小数据包能否保留任务标识、多路观测能否按采集时刻对齐，以及回执丢失后接收端能否避免重复执行。报告尚未确认标准的最终文本及报批结果。

📄 [中文 PDF](2027doc/星闪AIEP标准专题分析.pdf)

---

<a id="milestone-2"></a>

## Milestone 2 · DORA, Robot Navigation and Learning (Provisional)

**Milestone Summary**

The three papers examine how robots use data as it moves through a system. DORA 1.x defines contracts between dataflow nodes. DORA-NAV studies how steering limits and pose noise affect short forward and reverse maneuvers. DoRobot Studio asks how to preserve timing, actuation limits and complete episode records for robot learning.

**里程碑概述**

三篇论文分别研究数据如何传递、如何用于车辆控制，以及如何记录为训练样本。DORA 1.x 从节点间的数据契约出发，梳理中间件的架构与版本演进。DORA-NAV 研究转向限制和位姿噪声如何影响车辆前进与倒车时的短段跟踪。DoRobot Studio 则讨论如何对齐观测与动作的时间、限定执行范围，并保留完整的学习回合。

<a id="work-2-1"></a>

### 2.1 · Research Paper. “DORA 1.x: Contract-Bounded Dataflow Middleware for Embodied AI：Architecture, Formal Semantics, and Source-Verified Evolution from v0.1 to v1.2”

<p align="center"><a href="2027doc/DORA_1x_Architecture_Formal_Semantics_EN_v6_final.pdf"><img src="assets/reports/visuals/2027-2.1-icon.svg" width="320" alt="数据流节点之间的契约检查" /></a></p>

论文从 v0.1 到 v1.2 的源代码演进出发，分析 DORA 1.x 数据流架构及节点间契约的形式语义。

[English PDF](2027doc/DORA_1x_Architecture_Formal_Semantics_EN_v6_final.pdf) · [中文 PDF](2027doc/DORA_1x_Architecture_Formal_Semantics_ZH_v6_final.pdf)

<a id="work-2-2"></a>

### 2.2 · Research Paper. “Mapping, Localization and Short-Segment Tracking in DORA-NAV：Bidirectional Ackermann Navigation on a Dataflow Runtime Under Steering Limits and Pose Noise”

<p align="center"><a href="2027doc/DORA_NAV_EN_v4.pdf"><img src="assets/reports/visuals/2027-2.2-icon.svg" width="320" alt="车辆沿地图路径行驶" /></a></p>

论文研究阿克曼转向车辆的建图、定位与双向短段跟踪，关注转向限制和位姿噪声对导航的影响。

[English PDF](2027doc/DORA_NAV_EN_v4.pdf) · [中文 PDF](2027doc/DORA_NAV_ZH_v4.pdf)

<a id="work-2-3"></a>

### 2.3 · Research Paper. “DoRobot Studio：Formalizing Temporal Semantics, Actuation Envelopes, and Episode Integrity in a Dataflow Robot-Learning Workbench”

<p align="center"><a href="2027doc/DoRobot_Studio_EN_v5.pdf"><img src="assets/reports/visuals/2027-2.3-icon.svg" width="320" alt="机器人学习工作台与回合记录" /></a></p>

论文将时序、动作执行边界和回合完整性纳入同一机器人学习工作台，讨论如何记录可供训练使用的观测与动作。

[English PDF](2027doc/DoRobot_Studio_EN_v6.pdf) · [中文 PDF](2027doc/DoRobot_Studio_ZH_v6.pdf)

### 2.4 · Research Paper. “Octos as an Agent Runtime: Ordered Traces, Context Budgets, and Conditional Guarantees”

[English PDF](2027doc/Octos_Revision_EN.pdf) · [中文 PDF](2027doc/Octos_Revision_ZH.pdf)

### 2.5 · Research Paper. “AISLE Studio From Language Instructions to Auditable Robot Trials”

[English PDF](2027doc/AISLE_Studio_EN_v2.pdf) · [中文 PDF](2027doc/AISLE_Studio_ZH_v2.pdf)

## Milestone 3 · To be continued ...

## Milestone 4 · To be continued ...

## Milestone 5 · To be continued ...

## Milestone 6 · To be continued ...

[↑ Back to top](#2027--work-report) · [首页 / Home](README.md) · [2024](2024%20Work%20Summary.md) · [2025](2025%20Work%20Summary.md) · [2026](2026%20Work%20Summary.md) · [2027](2027%20Work%20Summary.md)
