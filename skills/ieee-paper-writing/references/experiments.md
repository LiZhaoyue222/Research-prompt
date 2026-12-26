# 实验与讨论

## Experimental Settings

实验目的 → 任务构造 → 对照条件 → 评价指标

- `To evaluate <capability> under <condition>, we conduct experiments on <datasets>.`
- `To simulate <scenario>, we reserve <subset> for testing and use the remaining <data> for <purpose>.`
- `For each split, <parameter> is selected based on <criterion> on the validation set.`
- `All methods use the same <setting> to ensure a fair comparison.`
- `Since <consideration>, we report <metric> as a measure of <property>.`
- `The reported values are averaged over <n> independent runs.`

## Main Results

定位图表 → 总体趋势 → 定量对比 → 局部例外 → 限定结论

| 作用 | 英文句架 |
|---|---|
| 引出表格 | `Table <n> summarizes the performance of <methods> on <tasks>.` |
| 概括趋势 | `As shown in Fig. <n>, <metric> increases with <factor> across <settings>.` |
| 对比均值 | `On average, <method> outperforms <baseline> by <difference> in terms of <metric>.` |
| 报告起止值 | `Compared with <baseline>, <method> reduces <metric> from <a> to <b>.` |
| 突出最大变化 | `The largest gain is observed on <task>, where <metric> increases by <amount>.` |
| 交代例外 | `Although <method> achieves the highest average <metric>, it ranks second on <task>.` |
| 收束发现 | `These results suggest that <method> is particularly effective when <condition>.` |

百分数的绝对差用 by <d> percentage points，相对变化用 by <r>%。只有逐项成立时才用 consistently 或 across all tasks。

## Ablation Study 与 Variant Analysis

研究问题 → 变体差异 → 性能变化 → 解释范围

- `To assess the contribution of <component>, we compare the full model with a variant that omits <component>.`
- `To examine the effect of <design choice>, we replace <A> with <B> while keeping <controls> fixed.`
- `Removing <component> leads to a decrease of <amount> in <metric>.`
- `The decrease is more pronounced under <condition A> than under <condition B>.`
- `This observation suggests that <component> contributes to <property> under <conditions>.`

## Sensitivity Analysis

改变参数 → 指出稳定区间 → 描述转折 → 解释选择

- `To investigate the sensitivity of <method> to <parameter>, we vary <parameter> from <a> to <b> in increments of <step>.`
- `As <parameter> increases, <metric> initially <trend> and then <trend>.`
- `<Metric> remains relatively stable over <range> but declines sharply beyond <value>.`
- `Based on the validation results, we set <parameter> to <value> for the remaining experiments.`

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
