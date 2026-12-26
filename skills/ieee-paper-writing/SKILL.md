---
name: ieee-paper-writing
description: Draft, translate, or revise IEEE-style engineering research prose from notes, LaTeX, equations, or result tables. Use for IEEE 英文论文写作、中译英、润色、章节组织、句式拆解与实验分析，尤其适用于工业诊断、跨域学习与机器学习论文。纯排版、参考文献格式转换或代码实现不触发。
---

# IEEE 工程论文写作

以 [Semantics-Consistent Representation Learning for Industrial Fault Diagnosis in Unseen Domains](https://doi.org/10.1109/JIOT.2025.3610143)（IEEE Internet of Things Journal，作者录用稿）为风格样本。借鉴其从工程约束引出方法、用实验逐项回应问题的写法。页码对应录用稿。以下结构可按稿件和目标刊物调整，示例均为教学改写或虚构场景，不代表原文结果或 IEEE 硬性规范。

## 从材料到段落

1. 确定用户要成稿、润色还是句式教学。先找出本段要回答的问题及可用证据。整篇写作时，逐项对应“引言中的困难 → 方法中的操作 → 实验中的对照 → 结论允许的范围”。缺少某一环就收窄主张。
2. 按需读对应指南。[摘要、引言、相关工作与结论](references/narrative.md) 处理动机和贡献，[问题定义与方法](references/method.md) 处理模块、假设、公式和图示，[实验与讨论](references/experiments.md) 处理设置、比较、消融和外推。跨节任务同时检查术语和数字。
3. 先选句子的功能，再选英文表达。段首承接上一段留下的问题，句中写清动作和对象，段尾落在下一步需要的输入、约束或证据上。用主动语态突出作者的选择，用被动语态保持当前技术对象为主语。不要把每段都写成连续的 To ... 和 is employed。
4. 保留用户的符号、引文键、交叉引用、指标单位和论断强度。只用给定或已核实的事实，不移植范文的算法、结论或引用编号。缺少非关键细节时省略或单列待补项。若同一数据有冲突或训练时可见的信息不明确且影响结论，先询问关键问题。

## 交付与复核

默认直接给出可放入稿件的英文，沿用原有 LaTeX 或纯文本格式。只润色一句时不扩写整节。用户要学习句式时，用中文指出段内位置、可替换句架、适用前提和一例英文改写。用户只要成稿时不附教学说明。指南中的尖括号是替换槽，成稿不保留。

交付前反查每个强断言。设计目的写 aims to，建模前提写 is assumed to，实测变化写 increased from ... to ...，有限证据的解释写 may reflect。确认每个 which 有唯一先行词，每个 by 后面确实是实现手段，每个 compared with 比较同一协议下的同类量。
