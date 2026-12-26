# 实验与讨论

## Experimental Settings（第 6–8 页，IV-A）

原文先把数据集变成具体任务，再交代实现和指标。复用时按读者复现实验所需的信息分段。

1. 数据与任务。用 `To simulate <deployment condition>, we designate <unit> as <role> and use the remaining <units> for <purpose>.` 写清留出的是机器、品牌、工况还是样本。若先分组再切窗，明确顺序。
2. 实现与公平性。用 `For each split, <parameter> was selected using <validation data>.` 接 `All methods shared <controls>, whereas <difference> varied across methods.` 只列实际统一的设置，区分重复运行次数与域的数量。
3. 指标与汇总。用 `Since <risk>, we report <metric> to quantify <property>.` 说明正类、阈值来源、平均顺序和误差条含义。逐类 F1 的均值和宏平均精确率、召回率的调和平均值需按实际实现区分。

> To simulate deployment on an unseen machine, we held out one machine at a time and split the remaining recordings into training and validation sets before windowing. The detection threshold was selected on the validation set for each split. Since missed faults and false alarms have different operational costs, we report both recall and the false alarm rate.

## Benchmark Study（第 8–9 页，IV-B.1）

用表号定位证据，先概括总体趋势，再挑最能解释趋势的任务和反例。原文报告压缩机任务时特意保留 H2 的次名。不要把平均领先扩展成逐项领先。

假设 Table III 报告召回率（%），各任务等权，误报率相同。以下数字仅供练习。

| Method | A | B | C | Mean |
|---|---:|---:|---:|---:|
| Baseline | 80 | 82 | 81 | 81 |
| Proposed | 89 | 89 | 80 | 86 |

> Table III compares the two detectors at a matched false alarm rate. Across the three machines, the proposed detector achieved a mean recall of 86%, exceeding that of the baseline by 5 percentage points. The largest gain was observed on machine A, where recall increased from 80% to 89%. On machine C, however, recall fell by 1 percentage point. The average gain was therefore driven by machines A and B.

换用其他指标时，`Compared with <baseline>, <method> reduced <error> from <a> to <b>.` 适合越低越好的量。81% 到 86% 的绝对差为 5 个百分点，相对增幅约为 6.17%。若 AUROC 以 0–1 报告，0.81 到 0.86 可直接写 an absolute increase of 0.05。没有统计检验依据时给出差值和可用的离散程度，避免 statistically significant。

## Ablation Study 与 Variant Analysis（第 9 页，IV-B.2）

先声明研究问题，再定义变体和不变项，最后比较指标。删除模块检验有无该模块的差别，替换模块检验具体设计。若重新调参，说明搜索范围和选择依据。

> To assess the contribution of the auxiliary loss, we set its weight to zero while keeping the training schedule fixed. Removing the loss reduced mean recall from 86% to 83%. To examine whether this gain depended on the choice of penalty, we replaced the squared error with an absolute error. The resulting model achieved 85% recall.

第一组对照支持该配置下启用损失与 3 个百分点的差异相关。第二组比较的是两种惩罚。若要写协同作用，需要检查两模块都不用、只用各自和同时使用四种配置的交互效应，不能仅凭完整模型最高就下结论。

## 诊断性分析（第 9–11 页，IV-B.3–7）

| 问题 | 段落顺序与英文句架 |
|---|---|
| 可视化看到了什么 | 说明投影对象和图例，再描述局部重叠。`In Fig. 5, <A> overlaps with <B> near <region>. This pattern is consistent with <error pattern>.` 后一句需要混淆矩阵等独立证据。 |
| 参数改变是否敏感 | 写扫描点、固定项、稳定范围和失效点。`As <parameter> increased from <a> to <b>, <metric> remained within <range> but fell to <value> at <c>.` 不推断未采样区间。 |
| 置信度是否可信 | 先定义分数，再比较正确与错误样本。`Incorrect predictions received <scores> despite <condition>.` 高置信度本身不能证明校准良好。 |
| 类别比例改变会怎样 | 指出改变训练集还是测试集。`With the test set held fixed, we varied the training fault ratio from <a> to <b>.` 随后比较极端条件下各方法的下降幅度。 |
| 部署成本如何 | 先给硬件、批量和计时范围，再分开写训练与推理。`Although <module> increased training time by <amount>, inference required <time> per window.` 若无延迟预算，不声称满足实时要求。 |

## Further Investigation 与 Discussion（第 11–12 页，IV-C）

改变一个原设定，解释为何值得测，再报告协议变化和结论边界。原文将类别平衡和单源场景单独讨论。独立 Discussion 可接着解释反例，明确区分已观察现象与待验证原因。

> To examine whether the gain persisted with a single source machine, we repeated the comparison using only machine A for training. The recall gap narrowed from 5 to 2 percentage points on the same test set. Reduced source diversity may partly explain this change, although the smaller training set could also have contributed.

若只有主结果表，保留观察，省去原因猜测。可以用 `The present comparison does not isolate the effect of <factor>.` 直接指出尚不能回答的问题。
