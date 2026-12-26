# 从工程问题到贡献

## Abstract 与 Index Terms（第 1 页）

一段内依次交代任务、已有办法的盲点、使盲点变得重要的现实条件、核心方案、关键机制和验证范围。原文先写域不变性与类别可分性的落差，再引入不平衡与分布变化的叠加。仿写时抓住自己论文中最具体的矛盾。

- 定义目标用 `<Task> aims to <action> under <constraint>.`
- 承认已有进展后限定缺口用 `Although <approach> reduces <error>, it can obscure <signal> when <condition>.`
- 引出方案用 `To address this limitation, we introduce <method>, which <operation>.` 第二个模块若依赖第一个，改用 `The resulting <output> is then used to <purpose>.`
- 收尾用 `Across <scope>, <method> improved <metric> from <a> to <b> relative to <baseline>.` 没有结果时标明摘要仍缺验证，避免用 extensive experiments 代替数据。

示例（假设数据）：

> Early fault detection requires distinguishing short transients from changes in shaft speed. Although temporal averaging suppresses noise, it can also attenuate brief fault impulses. We introduce a two-branch detector that estimates the background level over long windows and scores impulses over short windows. On three held-out machines, the detector achieved a mean recall of 86%, compared with 81% for a single-window detector at the same false alarm rate.

关键词选能检索到工作的任务名、核心机制和应用对象。此例可选 fault detection, transient analysis, rotating machinery。

## Introduction 与 Related Work（第 1–2 页，I）

原文将综述嵌入引言。沿用这一布局时，每组文献段都要留下一个具体问题。若用户有独立 Related Work，在引言保留关键分歧，把方法分类、代表作和假设比较移到综述。

| 段落职责 | 句架与衔接 |
|---|---|
| 从场景缩到任务 | `In <setting>, <decision> depends on <measurement>.` 接 `In practice, however, <constraint>.` 指出哪个部署条件改变了问题。 |
| 按解决机制组织前人工作 | `Existing approaches address <problem> through <A> or <B>.` 接 `For instance, <authors> used <operation> to <purpose>.` 每条路线配可核实引用。 |
| 从共同前提转向不足 | `These approaches assume that <premise>. This assumption may fail when <condition>, leading to <failure>.` 只概括所引工作。 |
| 把缺口变成设计要求 | `Even when <A> is controlled, <B> can still <consequence>.` 接 `A detector must therefore <goal 1> while retaining <property 2>.` 两项目标应能在实验里分别检查。 |
| 提出方法并预告验证 | `To meet both requirements, we develop <method>. Specifically, <module> ... . We evaluate <claim> by <comparison>.` |

示例，展示如何从前提走到下一段的模块设计（正式稿需给已有方法补对应文献）：

> A fixed threshold can separate fault impulses from background vibration when the noise level remains stable. In practice, however, the background amplitude varies with shaft speed. A threshold calibrated at low speed may therefore trigger frequent false alarms at higher speeds. Simply raising the threshold can suppress weak fault impulses as well.
>
> To accommodate changes in background amplitude while retaining short impulses, we estimate the local noise level over a longer interval than the one used for detection. The resulting estimate sets the threshold for each detection window.

贡献项沿用原文“整体方案、关键机制、验证范围”的分工，避免三次重复提出模型。可分别写 `We formulate <task> under <constraint>.`、`We design <operation> that links <input> to <output>.`、`We quantify <effect> by comparing <variants> under <protocol>.` 若问题定义是常规设定，就直接从方法贡献开始。只有文献覆盖充分时才主张 first。

## Conclusion（第 12 页，V）

回到引言承诺的任务，用过去时概括做了什么，挑最能回应问题的发现，再给适用边界和可检验的下一步。原文在主实验后回扣扩展场景。只有确实做过扩展验证才加这句。

> We developed a two-branch detector for short fault impulses under varying shaft speeds. At a matched false alarm rate, the detector improved mean recall by 5 percentage points on three held-out machines. All tests used a fixed sensor position. Future work will examine whether the same thresholding rule transfers across mounting positions.

若用户没有指定后续计划，可用 `Whether <finding> extends to <untested setting> remains open.` 避免替作者承诺未来工作。
