# 实验与讨论

## 从方法到实验，从结果到讨论

方法末尾明确设计预期，实验开头把预期转成可检验的问题。主结果留下待解释的现象，再由消融或讨论承接。

- 方法收尾用 `<Component> is designed to preserve <property> under <condition>.`
- 实验开篇用 `To assess whether <property> is preserved under <condition>, <metric> is measured across <settings>.`
- 主结果转消融用 `The overall comparison leaves the contribution of <component> unclear.` 接 `To isolate this contribution, <component> is removed while <controls> are held fixed.`
- 结果转讨论用 `The largest discrepancy is observed under <condition>.` 接 `One possible explanation for this discrepancy is <hypothesis>.`

## Experimental Settings

实验目的 → 任务构造 → 对照条件 → 评价指标

- `To evaluate <capability> under <condition>, we conduct experiments on <datasets>.`
- `To simulate <scenario>, we reserve <subset> for testing and use the remaining <data> for <purpose>.`
- `For each split, <parameter> is selected based on <criterion> on the validation set.`
- `All methods use the same <setting> to ensure a fair comparison.`
- `Since <consideration>, we report <metric> as a measure of <property>.`
- `The reported values are averaged over <n> independent runs.`

### 划分、复现与指标选择

- 轮流留出用 `Each <unit> is held out in turn, with the remaining <units> used for training.`
- 区分复用和调整用 `We retain the original <settings> for each baseline but standardize <controls> across methods.`
- 解释指标优先级用 `Because <error A> is more costly than <error B> in <setting>, we give greater weight to <metric> when interpreting the results.`
- 说明等权汇总用 `By assigning equal weight to each <group> regardless of its size, <metric> reflects <property>.`

## Main Results

定位图表 → 总体趋势 → 定量对比 → 局部例外 → 限定结论

| 作用 | 英文句架 |
|---|---|
| 引出表格 | `Table <n> summarizes the performance of <methods> on <tasks>.` |
| 概括趋势 | `As shown in Fig. <n>, <metric> increases with <factor> across <settings>.` |
| 对比均值 | `On average, <method> outperforms <baseline> by <difference> in terms of <metric>.` |
| 报告起止值 | `Compared with <baseline>, <method> reduces <metric> from <a> to <b>.` |
| 突出最大变化 | `The largest gain is observed on <task>, where <metric> increases by <amount>.` |
| 按序列举 | `On <task A> and <task B>, <method> achieves <metric> values of <a> and <b>, respectively.` |
| 比较任务难度下的表现 | `The methods perform similarly on <task A> but differ substantially on <task B>, where <condition>.` |
| 区分逐项与平均 | `Relative to the strongest baseline on each task, <method> achieves an average gain of <amount> in <metric>.` |
| 交代例外 | `Although <method> achieves the highest average <metric>, it ranks second on <task>.` |
| 收束发现 | `These results suggest that <method> is particularly effective when <condition>.` |

百分数的绝对差用 by <d> percentage points，相对变化用 by <r>%。只有逐项成立时才用 consistently 或 across all tasks。

逐任务最优基线可能不同。用 the strongest baseline on each task 时先在每项任务上选出最优基线再计算差值。若固定同一对手，直接写方法名。

## Ablation Study 与 Variant Analysis

研究问题 → 变体差异 → 性能变化 → 解释范围

- `To assess the contribution of <component>, we compare the full model with a variant that omits <component>.`
- `To examine the effect of <design choice>, we replace <A> with <B> while keeping <controls> fixed.`
- `Removing <component> leads to a decrease of <amount> in <metric>.`
- `The decrease is more pronounced under <condition A> than under <condition B>.`
- `This observation suggests that <component> contributes to <property> under <conditions>.`

逐步加入模块时，明确本次增益相对于哪一版。

- `Adding <B> to the model that already includes <A> yields a further gain of <amount> in <metric>.`
- `The combination of <A> and <B> achieves the highest <metric> among the configurations tested.`

## Sensitivity Analysis

改变参数 → 指出稳定区间 → 描述转折 → 解释选择

- `To investigate the sensitivity of <method> to <parameter>, we vary <parameter> from <a> to <b> in increments of <step>.`
- `As <parameter> increases, <metric> initially <trend> and then <trend>.`
- `<Metric> remains relatively stable over <range> but declines sharply beyond <value>.`
- `Based on the validation results, we set <parameter> to <value> for the remaining experiments.`

### 样本规模与训练动态

- 控制采样用 `To examine the effect of training set size, we use stratified sampling to retain <fraction> of the examples in each <group>.`
- 比较趋势用 `Both methods improve as the training set grows, but the gap between them is widest at <size>.`
- 描述平台期用 `Beyond <value>, further increases in <parameter> have little effect on <metric>.`
- 描述权重变化用 `Over the course of training, the weight assigned to <term A> increases, whereas that assigned to <term B> decreases.`

## Visualization 与 Efficiency

- 图例说明用 `In Fig. <n>, <markers> and <colors> indicate <A> and <B>, respectively.`
- 局部观察用 `A closer inspection of Fig. <n> reveals that <observation>.`
- 跨图对照用 `This pattern is consistent with <finding> reported in Table <n>.`
- 计时条件用 `We measure <quantity> on <hardware> using a batch size of <size>.`
- 性能代价用 `The gain in <metric> comes at the cost of <additional resource use>.`

## Discussion

关键现象 → 可能原因 → 替代解释 → 适用边界

- `One possible explanation for <observation> is that <hypothesis>.`
- `This interpretation is supported by <independent evidence>.`
- `However, <alternative factor> may also have contributed to <outcome>.`
- `The present comparison does not isolate the effect of <factor>.`
- `Further experiments are needed to determine whether <finding> holds under <new condition>.`
