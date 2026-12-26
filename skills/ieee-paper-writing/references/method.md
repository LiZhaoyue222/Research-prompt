# 问题定义与方法

## Problem Formulation

定义对象 → 给定条件 → 优化目标

- `Let <symbol> denote <quantity>, where <index> indexes <set>.`
- `Given <inputs>, the objective is to <action> subject to <constraint>.`
- `Throughout this work, we assume that <assumption>.`
- `Under this assumption, <task> can be formulated as <problem>.`

从一般定义缩小到本文设定时，先说哪些信息可用，再说哪些信息在何时不可用。

- `In the special case of <setting>, only <subset> is available for <stage>, i.e., <formal restriction>.`
- `Information about <quantity> remains unavailable throughout <stage>.`

## Overall Framework

引图 → 拆分阶段 → 交代输入输出

- `Fig. <n> illustrates the overall architecture of <method>.`
- `The proposed framework consists of <components>, each of which <shared function>.`
- `In the first stage, <input> is processed by <module> to obtain <output>.`
- `The resulting <output> is then fed into <module> for <purpose>.`
- `During inference, only <components> are retained to <action>.`

### 数据准备与表征

处理顺序 → 参数作用 → 输出含义

- `To prepare <input> for <task>, we first <step A>, then <step B>, and finally <step C>.`
- `By varying <parameter>, <method> captures <property A> at <scale A> and <property B> at <scale B>.`
- `The resulting matrix has one row per <entity> and one column per <attribute>.`
- `Each <item> is assigned <label> according to <criterion>.`

## 关键设计的选型理由

任务要求 → 分项论证 → 必要时展开子项 → 回扣决策。先解释技术特性为什么有用，再进入公式。可用如下句群组成一个自然段。

- 提出要求用 `For <task>, <requirement A> and <requirement B> must both be met.`
- 引出候选用 `<Method> is considered for two reasons.`
- 第一层理由用 `1) By <verb-ing>, <method> preserves <property>, which is needed to <goal A>.`
- 第二层理由用 `2) <Cost> can be reduced because <operation> is performed only when <condition>.`
- 若第二点含两个独立来源，可改用 `2) The reduction in <cost> stems from (i) <mechanism B1> and (ii) <mechanism B2>.`
- 收束用 `For these reasons, <method> is selected as <role> in <stage>.`

若两项理由相互补充，优先用编号或 First 和 Second。若两方面存在权衡，可用 On the one hand 和 On the other hand，结尾说明哪个约束决定了选择。

## 已有方法与本文设计

| 情况 | 推荐写法 |
|---|---|
| 直接沿用 | `Following <citation>, <operation> is applied to <input> to obtain <output>.` 若仅复用公式，可在公式前写 `The definition of <quantity> is taken from <citation>.` |
| 局部改进 | `The <component> of <citation> is retained, but <original operation> is replaced with <new operation> to <purpose>.` 后文重点解释差异与影响。 |
| 原创设计 | `To address <limitation>, <mechanism> is introduced. Its design is motivated by <observation>.` 接着展开原理、计算步骤及关键设计依据。 |

将 `<citation>` 换成真实引文。改写公式或变更记号时交代改动，保留出处。

## 模块首段

目的 → 手段 → 起作用的方式 → 引出定义

| 作用 | 英文句架 |
|---|---|
| 缓解问题 | `To mitigate <problem>, <module> is employed to <action>.` |
| 获取目标量 | `To obtain <quantity>, we apply <operation> to <input>.` |
| 解释实现方式 | `<Module> achieves <objective> by <verb-ing> <object>.` |
| 强调选择性 | `<Module> adjusts <quantity> by emphasizing <A> and suppressing <B>.` |
| 说明输出含义 | `<Module> outputs a vector, with each entry representing <quantity>.` |
| 说明不变性质 | `Regardless of <factor>, <mechanism> ensures <property> by <verb-ing> <object>.` |
| 交代比例关系 | `Each <item> is assigned a <quantity> that is inversely proportional to <measure>.` |
| 引出定义 | `We use <quantity>, as defined below, to <purpose>.` |

仅在性质确实不随该因素变化时使用 regardless of。若仅在测试条件下观察到该现象，用 `Across the tested <conditions>, <quantity> remained <state>.`

## 建模假设与图示

建模目的 → 变量属性 → 对照关系 → 图例 → 条件推论

- 引图用 `To characterize <process>, we adopt the model shown in Fig. <n>.`
- 建模用 `<Quantity> is modeled as <representation>.`
- 假设用 `<Variable> is assumed to be <property> under <condition>.`
- 补充所属属性用 `We introduce <variable>, whose <attribute> depends on <factor>.`
- 解释多个对象用 `<Elements>, which represent <concept>, are used to <action>.`
- 对比用 `<A> captures <property>, whereas <B> represents <other property>.`
- 反向关系用 `Conversely, if <condition>, then <reverse implication>.`
- 解释图例用 `Solid arrows in Fig. <n> indicate <relation A>, while dashed arrows denote <relation B>.`
- 描述倾向用 `<Elements> tend to <action> when <condition>.`
- 推导含义用 `Given <premise>, <consequence>, which means that <interpretation>.`
- 过渡到实现用 `To implement <operation>, we first apply <transform> to <input>.`

## 公式前后

引出计算量 → 展示公式 → 解释符号 → 点明性质

- 定义新量用 `<Quantity> is defined as follows.`
- 紧接公式用 `The resulting <quantity> is given by`
- 交代维度用 `Given a batch of <N> samples, each with <d> features, <module> computes <quantity> for each <unit> independently.`
- 解释符号用 `where <symbol> denotes the number of <items> belonging to <group>.`
- 按序对应多个量用 `Here, <x> and <y> denote <A> and <B>, respectively.`
- 定义索引集用 `Here, <S> denotes the set of indices satisfying <condition>, and |S| denotes its cardinality.`
- 联系前式用 `Substituting (<i>) into (<j>) yields <expression>.`
- 解释变化用 `It follows from (<n>) that <quantity> decreases as <factor> increases.`

公式承接上句且后面接小写 where 时，公式末尾用逗号。另起一句解释时用 Here, ...。

## 损失函数与优化

约束对象 → 惩罚机制 → 联合目标 → 参数更新

- `To encourage <property>, we introduce a loss term that penalizes <behavior>.`
- `Since <operation> already accounts for <factor>, we use <criterion> without additional <adjustment>.`
- `<Term> serves as a regularizer that encourages <property A> while discouraging <property B>.`
- `The overall objective is obtained by combining <terms> with weights <coefficients>.`
- `The coefficient <symbol> controls the relative contribution of <term>.`
- `We minimize <objective> with respect to <parameters> while keeping <others> fixed.`

### 分阶段训练

初始化 → 预训练 → 联合更新 → 部署

- `We initialize <parameters> to <value> and update them according to <rule>.`
- `We first pretrain <components> for <n> epochs and then jointly optimize <all components> for the remaining <m> epochs.`
- `Once training is complete, <component> is applied directly to <input> without further adaptation.`
