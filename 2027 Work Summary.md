# 2027 · Work Report

[首页 / Home](README.md) · [2024](2024%20Work%20Summary.md) · [2025](2025%20Work%20Summary.md) · [2026](2026%20Work%20Summary.md) · [2027](2027%20Work%20Summary.md)

> Robotic Real-to-Sim · Hybrid simulation · Long-horizon manipulation

## Visual overview · 图像概览

<table>
<tr>
<td width="33%" align="center"><a href="#work-1-1"><img src="assets/reports/visuals/2027-1.1.png" width="250" alt="多视角图像、3DGS 与场景几何" /></a><br/><a href="#work-1-1"><b>1.1 · 🔍 3DGS Robot Real-2-Sim 综述</b></a></td>
<td width="33%" align="center"><a href="#work-1-2"><img src="assets/reports/visuals/2027-1.2.svg" width="250" alt="Nexus 物理状态驱动网格与高斯渲染" /></a><br/><a href="#work-1-2"><b>1.2 · 🛠️ Nexus + GS 提案</b></a></td>
<td width="33%" align="center"><a href="#work-1-3"><img src="assets/reports/visuals/2027-1.3.svg" width="250" alt="执行、验收、提交与技能复用" /></a><br/><a href="#work-1-3"><b>1.3 · 🤖 仿真沙箱论文</b></a></td>
</tr>
</table>

<sub>概念示意图 / Concept diagrams · 点击图示查看对应工作。</sub>

## At a glance · 工作概览

| 工作 / Work | 核心问题 / Research question |
| :--- | :--- |
| [1.1 · Survey](#work-1-1) | 如何分别验证视觉重建、接触动力学与真机迁移？ |
| [1.2 · Work proposal](#work-1-2) | 如何让每帧图像与物理状态、动作严格对应？ |
| [1.3 · Research paper](#work-1-3) | 何时可以确认任务进度，何时可以复用新技能？ |

---

<a id="milestone-1"></a>

## Milestone 1 · From Real-to-Sim to Long-Horizon Manipulation

**从真实场景重建到机器人长时程操作**

**Milestone Summary:** How can a robot tell whether it has completed a step and can safely move on? The 3DGS survey distinguishes visual reconstruction quality from evidence of accurate contact dynamics and policy transfer. The Nexus + GS proposal ties each rendered observation to the physical state and action that produced it. The sandbox paper uses precision insertion to illustrate how physical and visual checks can govern progress, while independent tests determine whether an updated skill is ready for reuse.

**里程碑概述**：机器人如何判断一步操作已经完成，可以继续下一步？3DGS 综述指出，画面逼真并不能证明接触动力学准确，也不能说明策略能迁移到真机。Nexus + GS 工程提案设计了状态、动作与图像逐帧对齐的数据生成方案。仿真沙箱论文以精密插装为例，提出结合物理条件与视觉证据验收任务进度，再通过独立测试判断更新后的技能能否发布复用。

<a id="work-1-1"></a>

### 1.1 · 🔍 Survey. 3D Gaussian Splatting for Robotic Real-to-Sim: Methods, Evaluation, and Challenges

The survey compares how 3DGS methods represent appearance, contact geometry and dynamics, and asks what evidence each evaluation supports.

综述梳理高斯外观、接触几何与动力学的耦合方式，区分重建质量、动作预测与策略迁移各自需要的评测证据。

📄 [English PDF](2027doc/3DGS_Real2Sim_English_Survey_Enhanced.pdf) · [中文 PDF](2027doc/3DGS_Real2Sim_中文_综述质量提升稿.pdf)

<a id="work-1-2"></a>

### 1.2 · 🛠️ Work Proposal. Building the Engineering Foundation: Nexus + GS (Gaussian Splatting)

Nexus computes motion, meshes provide collision geometry, and Gaussian splats reproduce appearance. Shared identifiers link each frame to its simulation state and asset version.

方案由 Nexus 计算运动，网格提供碰撞几何，高斯泼溅还原场景外观。统一标识让每帧图像都能追溯到对应的物理状态与资产版本。

📄 [English PDF](2027doc/Building_the_Engineering_Foundation_Nexus_plus_GS_EN.pdf) · [中文 PDF](2027doc/构建工程底座_Nexus_plus_GS_修订版.pdf)

<a id="work-1-3"></a>

### 1.3 · 🤖 Research Paper. A Robotic Simulation Sandbox for Long-Horizon Manipulation: Gated Memory, Skill Evolution, and a Multiphysics Data Loop

The proposed sandbox separates three decisions: when execution ends, when to record progress and when to release a revised skill.

论文提出数据与技能两条闭环，通过门控记忆区分动作结束与进度验收，并用独立确认集评估候选技能。

📄 [English PDF](2027doc/Robotic_Simulation_Sandbox_Academic_Revision_EN%20revised.pdf) · [中文 PDF](2027doc/机器人仿真沙箱_学术修订版_CH-%20revised.pdf)

### 1.4 · 短距无线与边端AI推理标准调研报告

[PDF](2027doc/短距无线与边端AI推理标准调研报告.pdf)

### 1.5 · 星闪AIEP标准专题分析

[PDF](2027doc/星闪AIEP标准专题分析.pdf)



---

## Milestone 2 · To be continued ...

## Milestone 3 · To be continued ...

## Milestone 4 · To be continued ...

## Milestone 5 · To be continued ...

## Milestone 6 · To be continued ...

[↑ Back to top](#2027--work-report) · [首页 / Home](README.md) · [2024](2024%20Work%20Summary.md) · [2025](2025%20Work%20Summary.md) · [2026](2026%20Work%20Summary.md) · [2027](2027%20Work%20Summary.md)
