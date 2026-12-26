# 问题定义与方法

## Problem Formulation（第 2 页，II）

按“已知数据及索引 → 训练与部署时的信息边界 → 学习目标”组织一段。先定义域、类别和样本的区别，再写目标。不要把目标域无标签、目标域不可见和目标域少样本混用。

> Let $D_k$ denote the labeled recordings from machine $k$, where $k=1,\ldots,K$. Given these source domains, the objective is to learn a classifier that identifies faults on a previously unseen machine. No recordings from the test machine are used for training or model selection.

最后一句只适用于两阶段都没有访问目标数据的实验。

## Framework（第 2–3 页，III-A）

先用 `Fig. 1 illustrates how <input> is transformed into <output>.` 建立全图视角。原文按数据处理、模型学习、部署展开。每一阶段先说明目的，再按数据流写操作，用前一步的输出作下一句的主语。若训练与推理路径不同，明确哪些分支在部署时移除。

> During training, the encoder maps each signal window to a feature vector. The resulting vectors are passed to both the fault classifier and an auxiliary projection head. At inference time, only the encoder and the classifier are retained.

## 模块首段与公式（第 3 页，III-B.1，式 (1)）

截图第一段的关键是让读者在看公式前知道它解决什么、如何起作用，读完符号后知道它改变了什么。

| 句中位置 | 可复用句架 | 使用条件 |
|---|---|---|
| 段首，困难与手段 | `To mitigate <problem>, <module> is employed to <operation>.` | mitigate 接问题，operation 写具体动作。新提出的模块可用 we introduce。 |
| 第二句，范围与机制 | `Regardless of <factor>, <rule> ensures <property> by <doing>.` | 仅在性质对该因素确实恒成立时用。经验趋势可写 Across the tested ...。 |
| 公式前，指明定义对象 | `The weight assigned to <object> is defined as follows.` 或 `We compute <quantity> as shown below.` | 紧接公式时也可用 is given by。避免让 as defined below 指向多个量。 |
| 公式后，解释集合 | `where <symbol> denotes the number of samples belonging to <class>.` | where 承接同一句的公式。另起句用 Here, ...。 |
| 段尾，机制的直接结果 | `Consequently, <quantity> depends on <A> but is independent of <B>.` | 仅陈述可由定义推出的性质。 |

完整示例。设共有 $C$ 个非空类别，按样本独立、有放回地抽取。此处特意区分未归一化权重与抽样概率。

> To mitigate class imbalance, a weighted sampler is employed to construct training batches. The sampler compensates for differences in class size by weighting each example inversely to its class frequency. Specifically, the probability of drawing example $i$ is given by
>
> $$p_i=\frac{1}{C n_{y_i}},$$
>
> where $n_{y_i}$ denotes the number of examples belonging to the same class as example $i$. Regardless of class size, the probabilities within each class sum to $1/C$. Thus, each class has the same expected count in a batch, although the realized counts may differ.

若用户给的是 $w_i=1/n_{y_i}$，保留原式并称为 weight。只有采样规则支持时才写归一化概率。若实现固定每类配额，才可说每批等量。

## 假设、图示与推论（第 3–4 页，III-B.2，Fig. 2）

按“目的 → 模型 → 成对定义 → 图例 → 条件推论 → 实现”展开。图示复杂时把实现另起一段。

- 引图用 `To obtain <representation>, we model <process> using <model>, as shown in Fig. 2.` 若图只画出模型，可写 `the model shown in Fig. 2`。
- 定义用 `<A> is assumed to capture <property>, whereas <B> represents <other property>.` 截图的 is assumed as 可按含义改成 is modeled as 或 is assumed to be。前者是建模选择，后者是前提。
- 补充属性用 `<factor>, whose distribution varies across <domains>, ...` 或 `<features>, which represent <property>, ...`。whose 后接所属的名词，which 后的动词与先行词一致。
- 对照关系用 `Solid arrows in Fig. 2 indicate <relation>, while dashed arrows denote <other relation>.` 并列差异用 whereas 或 in contrast。关系确实反向时才用 Conversely。
- 推论用 `Given <assumption>, <consequence>, which means that <interpretation>.` 长推论另起一句 `This implies that ...`。若用了 tends to，说明是经验倾向。仅凭相关性或两个变量独立不能推出干预不变性。
- 转入实现时，把 In the application of ... 具体化为 `To implement <operation> in the frequency domain, we apply <transform> to <signal>.`

示例（假想信号模型）：

> To separate sensor drift from short transients, we adopt the additive model shown in Fig. 2. The observed signal is modeled as the sum of a transient component and a baseline, whose amplitude is assumed to remain constant within each window. Solid lines in Fig. 2 indicate measured signals, while dashed lines represent estimated baselines. Given a constant baseline, first differencing cancels the offset within the window. We therefore compute differences between adjacent samples before extracting transient features.

## 损失、优化与部署（第 4–6 页，III-C）

单个损失先说约束谁，再解释惩罚什么。合并时说明系数、优化变量和推理路径。理论分析另列前提与结论，区分上界中的一项变小和实际测试误差下降。

> The classification loss penalizes incorrect predictions on labeled source windows. To discourage inconsistent predictions across paired views, we add a consistency penalty. The overall objective is $L=L_{\mathrm{cls}}+\lambda L_{\mathrm{con}}$, where $\lambda$ controls the contribution of the consistency term. We minimize this objective with respect to the encoder and classifier parameters. At inference time, the classifier processes a single view of each window.
