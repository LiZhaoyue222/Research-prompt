# 问题定义与方法

## Problem Formulation

定义对象 → 给定条件 → 优化目标

- `Let <symbol> denote <quantity>, where <index> indexes <set>.`
- `Given <inputs>, the objective is to <action> subject to <constraint>.`
- `Throughout this work, we assume that <assumption>.`
- `Under this assumption, <task> can be formulated as <problem>.`

## Overall Framework

引图 → 拆分阶段 → 交代输入输出

- `Fig. <n> illustrates the overall architecture of <method>.`
- `The proposed framework consists of <components>, each of which <shared function>.`
- `In the first stage, <input> is processed by <module> to obtain <output>.`
- `The resulting <output> is then fed into <module> for <purpose>.`
- `During inference, only <components> are retained to <action>.`

## 模块首段

目的 → 手段 → 起作用的方式 → 引出定义

| 作用 | 英文句架 |
|---|---|
| 缓解问题 | `To mitigate <problem>, <module> is employed to <action>.` |
| 获取目标量 | `To obtain <quantity>, we apply <operation> to <input>.` |
| 解释实现方式 | `<Module> achieves <objective> by <verb-ing> <object>.` |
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
- 解释符号用 `where <symbol> denotes the number of <items> belonging to <group>.`
- 按序对应多个量用 `Here, <x> and <y> denote <A> and <B>, respectively.`
- 联系前式用 `Substituting (<i>) into (<j>) yields <expression>.`
- 解释变化用 `It follows from (<n>) that <quantity> decreases as <factor> increases.`

公式承接上句且后面接小写 where 时，公式末尾用逗号。另起一句解释时用 Here, ...。

## 损失函数与优化

约束对象 → 惩罚机制 → 联合目标 → 参数更新

- `To encourage <property>, we introduce a loss term that penalizes <behavior>.`
- `The overall objective is obtained by combining <terms> with weights <coefficients>.`
- `The coefficient <symbol> controls the relative contribution of <term>.`
- `We minimize <objective> with respect to <parameters> while keeping <others> fixed.`
