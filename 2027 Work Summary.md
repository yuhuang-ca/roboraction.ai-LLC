# 2027 · Work Report

[首页 / Home](README.md) · [2024](2024%20Work%20Summary.md) · [2025](2025%20Work%20Summary.md) · [2026](2026%20Work%20Summary.md) · [2027](2027%20Work%20Summary.md)

> 10 项工作 · [机器人仿真与边端推理](#milestone-1) · [机器人数据流与可审计试验](#milestone-2)

## Visual overview · 图像概览

### [Milestone 1 · 仿真与边端推理](#milestone-1)

<table>
<tr>
<td width="33%" align="center"><a href="#work-1-1"><img src="assets/reports/visuals/2027-1.1-scene.jpg" width="250" alt="机器人用多台相机重建飞机模型" /><br/><b>1.1 · 3DGS 虚实重建</b></a></td>
<td width="33%" align="center"><a href="#work-1-2"><img src="assets/reports/visuals/2027-1.2-scene.jpg" width="250" alt="机器人对照茶壶的实体与碰撞网格" /><br/><b>1.2 · Nexus + GS 仿真</b></a></td>
<td width="33%" align="center"><a href="#work-1-3"><img src="assets/reports/visuals/2027-1.3-scene.jpg" width="250" alt="夹爪将金属销对准插孔" /><br/><b>1.3 · 长时程操作沙箱</b></a></td>
</tr>
</table>

<table>
<tr>
<td width="50%" align="center"><a href="#work-1-4"><img src="assets/reports/visuals/2027-1.4-scene.jpg" width="250" alt="智能眼镜与手机匹配同一画面" /><br/><b>1.4 · 边端 AI 推理</b></a></td>
<td width="50%" align="center"><a href="#work-1-5"><img src="assets/reports/visuals/2027-1.5-scene.jpg" width="250" alt="两台机器人传递数据并拦截重复指令" /><br/><b>1.5 · 星闪 AIEP</b></a></td>
</tr>
</table>

### [Milestone 2 · 机器人数据流、智能体运行时与可审计试验（暂定）](#milestone-2)

<table>
<tr>
<td width="33%" align="center"><a href="#work-2-1"><img src="assets/reports/visuals/2027-2.1-scene.jpg" width="250" alt="数据从传感器流向处理器和夹爪" /><br/><b>2.1 · DORA 1.x 数据流</b></a></td>
<td width="33%" align="center"><a href="#work-2-2"><img src="assets/reports/visuals/2027-2.2-scene.jpg" width="250" alt="小车沿弯曲路线绕过路锥" /><br/><b>2.2 · DORA-NAV 导航</b></a></td>
<td width="33%" align="center"><a href="#work-2-3"><img src="assets/reports/visuals/2027-2.3-scene.jpg" width="250" alt="摄像机记录机械臂堆叠积木的过程" /><br/><b>2.3 · DoRobot Studio</b></a></td>
</tr>
</table>

<table>
<tr>
<td width="50%" align="center"><a href="#work-2-4"><img src="assets/reports/visuals/2027-2.4-scene.jpg" width="250" alt="机械章鱼将有序的记忆块放入有限的槽位" /><br/><b>2.4 · Octos 智能体运行时</b></a></td>
<td width="50%" align="center"><a href="#work-2-5"><img src="assets/reports/visuals/2027-2.5-scene.jpg" width="250" alt="研究员发出指令，摄像机记录机器人放置杯子的过程" /><br/><b>2.5 · AISLE Studio</b></a></td>
</tr>
</table>

<sub>AI 生成的概念插画 / AI-generated illustrations · 点击插画查看对应工作。</sub>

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
| [2.4 · Octos](#work-2-4) | 上下文容量有限时，哪些执行记录需要按顺序保留？ |
| [2.5 · AISLE Studio](#work-2-5) | 如何从试验记录追溯语言指令和机器人实际执行的动作？ |

---

<a id="milestone-1"></a>

## Milestone 1 · Robotic Simulation, Long-Horizon Manipulation and Edge AI Standards

**机器人仿真、长时程操作与边端 AI 标准**

**Milestone Summary:** When can a robot act on an observation? The 3DGS survey separates visual realism from evidence of accurate contact dynamics and policy transfer. The Nexus + GS proposal links rendered frames to physical states and actions. The sandbox paper uses precision insertion to illustrate how a robot can verify progress before moving on. Two standards studies extend this question across devices. They propose tests for matching inference results to observations, rejecting stale results and preventing duplicate actions when a command is retried.

**里程碑概述**：机器人何时可以依据一次观测采取行动？3DGS 综述区分了视觉逼真度、接触动力学精度和策略迁移效果。Nexus + GS 提案将渲染图像与物理状态、动作逐帧对齐。仿真沙箱论文以精密插装为例，说明如何结合物理条件与视觉证据确认任务进度。短距无线调研和星闪 AIEP 专题分析进一步讨论跨设备推理，提出测试方法，验证结果能否匹配原始观测、过期结果能否被识别，以及重发指令会不会导致重复执行。

<a id="work-1-1"></a>

### 1.1 · 🔍 Survey. 3D Gaussian Splatting for Robotic Real-to-Sim: Methods, Evaluation, and Challenges

📄 [English PDF](2027doc/3DGS_Real2Sim_English_Survey_Enhanced.pdf) · [中文 PDF](2027doc/3DGS_Real2Sim_中文_综述质量提升稿.pdf)

<p align="center"><a href="2027doc/3DGS_Real2Sim_English_Survey_Enhanced.pdf"><img src="assets/reports/visuals/2027-1.1-scene.jpg" width="620" alt="机器人用多台相机重建飞机模型" /></a></p>

[Paper · EngrXiv ](https://engrxiv.org/preprint/view/9111/version/11652)

The survey compares how 3DGS methods represent appearance, contact geometry and dynamics, and asks what evidence each evaluation supports.

- 知乎文章：["面向机器人 Real-to-Sim 的 3D Gaussian Splatting：方法、评测与挑战"](https://zhuanlan.zhihu.com/p/2122421329823651499)

综述梳理高斯外观、接触几何与动力学的耦合方式，区分重建质量、动作预测与策略迁移各自需要的评测证据。

<a id="work-1-2"></a>

### 1.2 · 🛠️ Work Proposal. Building the Engineering Foundation: Nexus + GS (Gaussian Splatting)

<p align="center"><a href="2027doc/Building_the_Engineering_Foundation_Nexus_plus_GS_EN.pdf"><img src="assets/reports/visuals/2027-1.2-scene.jpg" width="620" alt="机器人对照茶壶的实体与碰撞网格" /></a></p>

Nexus computes motion, meshes provide collision geometry, and Gaussian splats reproduce appearance. Shared identifiers link each frame to its simulation state and asset version.

方案由 Nexus 计算运动，网格提供碰撞几何，高斯泼溅还原场景外观。统一标识让每帧图像都能追溯到对应的物理状态与资产版本。

📄 [English PDF](2027doc/Building_the_Engineering_Foundation_Nexus_plus_GS_EN.pdf) · [中文 PDF](2027doc/构建工程底座_Nexus_plus_GS_修订版.pdf)

<a id="work-1-3"></a>

### 1.3 · 🤖 Research Paper. A Robotic Simulation Sandbox for Long-Horizon Manipulation: Gated Memory, Skill Evolution, and a Multiphysics Data Loop

📄 [English PDF](2027doc/Robotic_Simulation_Sandbox_Academic_Revision_EN%20revised.pdf) · [中文 PDF](2027doc/机器人仿真沙箱_学术修订版_CH-%20revised.pdf)

<p align="center"><a href="2027doc/Robotic_Simulation_Sandbox_Academic_Revision_EN%20revised.pdf"><img src="assets/reports/visuals/2027-1.3-scene.jpg" width="620" alt="夹爪将金属销对准插孔" /></a></p>

[Paper · Research Square](https://www.researchsquare.com/article/rs-12112703/v1)

The proposed sandbox separates three decisions: when execution ends, when to record progress and when to release a revised skill.

- 知乎文章：["面向长时程操作的机器人仿真沙箱：门控记忆、技能演化与多物理场数据闭环"](https://zhuanlan.zhihu.com/p/2122425000468681414)

论文提出数据与技能两条闭环，通过门控记忆区分动作结束与进度验收，并用独立确认集评估候选技能。

<a id="work-1-4"></a>

### 1.4 · 📶 短距无线与边端AI推理标准调研报告

<p align="center"><a href="2027doc/短距无线与边端AI推理标准调研报告.pdf"><img src="assets/reports/visuals/2027-1.4-scene.jpg" width="620" alt="智能眼镜与手机匹配同一画面" /></a></p>

**Short-Range Wireless and Edge AI Inference Standards** · The survey uses smart glasses that send a question over Bluetooth and an image over Wi-Fi to show how a phone can pair the question with the wrong frame. It proposes tests for out-of-order messages, expired results and retries.

智能眼镜通过蓝牙发送问题、通过 Wi-Fi 上传图像，手机可能误用上一帧作答。报告建议用任务标识关联问题、观测与推理结果，并通过乱序、过期和重发测试验证不同实现的处理是否一致。

📄 [中文 PDF](2027doc/短距无线与边端AI推理标准调研报告.pdf)

<a id="work-1-5"></a>

### 1.5 · 📡 星闪AIEP标准专题分析

<p align="center"><a href="2027doc/星闪AIEP标准专题分析.pdf"><img src="assets/reports/visuals/2027-1.5-scene.jpg" width="620" alt="两台机器人传递数据并拦截重复指令" /></a></p>

**NearLink AIEP Standards Analysis** · The report proposes interoperability tests between two independent implementations. Can compact messages preserve task identifiers, can the receiver align multiple observations, and can it recognize a retried command after a lost acknowledgment?

报告建议对照 AIEP 草案，用两套独立实现开展互操作测试，检查小数据包能否保留任务标识、多路观测能否按采集时刻对齐，以及回执丢失后接收端能否避免重复执行。报告尚未确认标准的最终文本及报批结果。

📄 [中文 PDF](2027doc/星闪AIEP标准专题分析.pdf)

---

<a id="milestone-2"></a>

## Milestone 2 · Robot Dataflow, Agent Runtimes and Auditable Trials (Provisional)

**机器人数据流、智能体运行时与可审计试验（暂定）**

**Milestone Summary**

How can a researcher trace a robot’s actions back to the instruction it received? DORA 1.x describes the contracts between dataflow nodes. DORA-NAV examines how a vehicle follows a path under steering limits and pose noise. DoRobot Studio connects the timing of observations and actions to the integrity of a recorded episode. Octos examines what an agent can retain within a limited context budget, while AISLE Studio follows a language instruction through to a robot trial that others can audit.

**里程碑概述**

给机器人一句指令，事后如何查清它看到了什么、做了什么？DORA 1.x 从数据流节点之间的契约入手，DORA-NAV 则以车辆前进和倒车为例，研究转向限制与定位误差对路径跟踪的影响。DoRobot Studio 讨论怎样记录观测和动作的时序、执行边界与完整回合。Octos 关注上下文容量有限时如何保留有序的执行记录，AISLE Studio 进一步把语言指令与机器人试验记录关联起来，方便事后核查。

<a id="work-2-1"></a>

### 2.1 · Research Paper. “DORA 1.x: Contract-Bounded Dataflow Middleware for Embodied AI：Architecture, Formal Semantics, and Source-Verified Evolution from v0.1 to v1.2”

[English PDF](2027doc/DORA_1x_EN_v7.pdf) · [中文 PDF](2027doc/DORA_1x_ZH_v7.pdf)

<p align="center"><a href="2027doc/DORA_1x_Architecture_Formal_Semantics_EN_v6_final.pdf"><img src="assets/reports/visuals/2027-2.1-scene.jpg" width="620" alt="数据从传感器流向处理器和夹爪" /></a></p>

[Paper · preprint.org](https://www.preprints.org/manuscript/202612.2805)

The paper traces DORA’s source code from v0.1 to v1.2 and formalizes the contracts that govern data exchange between nodes.

- 知乎文章：["DORA 1.x：面向具身智能的契约约束数据流中间件"](https://zhuanlan.zhihu.com/p/2118314709459924979)

论文从 v0.1 到 v1.2 的源代码演进出发，分析 DORA 1.x 数据流架构及节点间契约的形式语义。

<a id="work-2-2"></a>

### 2.2 · Research Paper. “Mapping, Localization and Short-Segment Tracking in DORA-NAV：Bidirectional Ackermann Navigation on a Dataflow Runtime Under Steering Limits and Pose Noise”

[English PDF](2027doc/DORA_NAV_EN_v4.pdf) · [中文 PDF](2027doc/DORA_NAV_ZH_v4.pdf)

<p align="center"><a href="2027doc/DORA_NAV_EN_v4.pdf"><img src="assets/reports/visuals/2027-2.2-scene.jpg" width="620" alt="小车沿弯曲路线绕过路锥" /></a></p>

[Paper · preprint.org](https://www.preprints.org/manuscript/202612.2500)

The study examines mapping, localization and short forward and reverse maneuvers for an Ackermann-steered vehicle under steering limits and pose noise.

- 知乎文章：["DORA-NAV 中的建图、定位与短路径段跟踪"](https://zhuanlan.zhihu.com/p/2118320083395146277)

论文研究阿克曼转向车辆的建图、定位与双向短段跟踪，关注转向限制和位姿噪声对导航的影响。

<a id="work-2-3"></a>

### 2.3 · Research Paper. “DoRobot Studio：Formalizing Temporal Semantics, Actuation Envelopes, and Episode Integrity in a Dataflow Robot-Learning Workbench”

[English PDF](2027doc/DoRobot_Studio_EN_v6.pdf) · [中文 PDF](2027doc/DoRobot_Studio_ZH_v6.pdf)

<p align="center"><a href="2027doc/DoRobot_Studio_EN_v6.pdf"><img src="assets/reports/visuals/2027-2.3-scene.jpg" width="620" alt="摄像机记录机械臂堆叠积木的过程" /></a></p>

[Paper · engrXiv](https://engrxiv.org/preprint/view/9160)

The workbench links observations to actions in time, defines actuation limits and checks whether a recorded learning episode is complete.

- 知乎文章：["DoRobot Studio"](https://zhuanlan.zhihu.com/p/2118325793604621705)

论文将时序、动作执行边界和回合完整性纳入同一机器人学习工作台，讨论如何记录可供训练使用的观测与动作。

<a id="work-2-4"></a>

### 2.4 · Research Paper. “Octos as an Agent Runtime: Ordered Traces, Context Budgets, and Conditional Guarantees”

[English PDF](2027doc/Octos_Revision_EN.pdf) · [中文 PDF](2027doc/Octos_Revision_ZH.pdf)

<p align="center"><a href="2027doc/Octos_Revision_EN.pdf"><img src="assets/reports/visuals/2027-2.4-scene.jpg" width="620" alt="机械章鱼将有序的记忆块放入有限的槽位" /></a></p>

[Paper · Research Square](https://www.researchsquare.com/article/rs-12197830/v1)

Octos examines how an agent runtime orders events, manages a finite context budget and states the conditions under which its guarantees hold.

- 知乎文章：["Octos 智能体运行时"](https://zhuanlan.zhihu.com/p/2118461039125729295)

论文讨论 Octos 如何按顺序记录智能体运行事件、分配有限的上下文空间，并说明运行时提供的各项保证在什么条件下成立。

<a id="work-2-5"></a>

### 2.5 · Research Paper. “AISLE Studio From Language Instructions to Auditable Robot Trials”

[English PDF](2027doc/AISLE_Studio_EN_v2.pdf) · [中文 PDF](2027doc/AISLE_Studio_ZH_v2.pdf)

<p align="center"><a href="2027doc/AISLE_Studio_EN_v2.pdf"><img src="assets/reports/visuals/2027-2.5-scene.jpg" width="620" alt="研究员发出指令，摄像机记录机器人放置杯子的过程" /></a></p>

[Paper · Research Square](https://www.researchsquare.com/article/rs-12228726/v1)

AISLE Studio connects a language instruction to the resulting robot trial so reviewers can compare the requested task with the recorded actions.

- 知乎文章：["AISLE Studio"](https://zhuanlan.zhihu.com/p/2118994032491763305)

论文研究如何将自然语言指令与机器人试验记录关联起来，让复核者能够对照任务要求，检查机器人实际执行的动作。

## Milestone 3 · Provisional

### 3.1· Robot-Use Agents in Physical Environments： A review of action interfaces, embodied harnesses, and recursive self-improvement

[English PDF](2027doc/RUA_Review_EN_final.pdf) · [中文 PDF](2027doc/RUA_Review_ZH_final.pdf)

[Paper · preprint.org](https://www.preprints.org/manuscript/202612.3244)

- 知乎文章：["机器人-使用智能体（RUA）研究综述:从语言规划到实时控制与递归自我改进"](https://zhuanlan.zhihu.com/p/2122442796183376271)

......

## Milestone 4 · To be continued ...

## Milestone 5 · To be continued ...

## Milestone 6 · To be continued ...

[↑ Back to top](#2027--work-report) · [首页 / Home](README.md) · [2024](2024%20Work%20Summary.md) · [2025](2025%20Work%20Summary.md) · [2026](2026%20Work%20Summary.md) · [2027](2027%20Work%20Summary.md)
