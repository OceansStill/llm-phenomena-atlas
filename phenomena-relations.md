# 现象之间的关系

[现象目录](README.md) · [按观察结果选择对照](differential-diagnosis.md) · [测量与干预](diagnostics.md) · [开放问题](open-questions.md)

同一个 BOS 可以同时吸收很多注意力、带着很大的残差向量，却在某些头上只写入很小的向量。要解释这组观察，先对齐模型、输入、层、头和位置，再区分每条关系的证据。下文的“共现”只表明同时观察到，“推导”依赖给定假设，“干预”限于实际改变的变量和测过的模型。尚待验证的因果顺序列在[开放问题](open-questions.md#sink-order)。

<a id="sinks"></a>

## 同一个位置，六种观察

| 观察对象 | 要记录什么 | 与其他现象的关系 |
|---|---|---|
| [Massive Activations](phenomena/activations.md#massive-activations) | 哪个 token 的哪个通道很大 | 单个标量的平方给出了该行平方范数的下界。整行很大也可能来自多个中等数值 |
| [Residual-State Peaks](phenomena/activations.md#residual-peaks) | 整个 token 的残差范数 | [Guo 等图 1](papers.md#paper-drain) 在同一 BOS 上展示了残差范数峰、注意力汇聚和较小的平均 V 范数。图中各量的汇总范围不同 |
| [Attention Sinks](phenomena/attention.md#attention-sinks) | 单头某一列接收的注意力 | 先扣除可见性基线，再看同一头对输出的实际贡献 |
| [Value-State Drains](phenomena/activations.md#value-drains) | 同一头上该位置的 V 范数 | 高权重可以乘上小 V。还要经过输出投影，并与其他来源相加。[加权写入](diagnostics.md#weighted-values) |
| [Compression Valleys](phenomena/representations.md#compression-valleys) | 整个序列的表示谱熵 | [Queipo-de-Llano 等](papers.md#paper-valleys) 给出巨值行导致谱集中的条件。一个 BOS 就能主导未归一化的谱，其余 token 仍可能互相区分 |
| [Gradient Sinks](phenomena/depth-training.md#gradient-sinks) | 给定损失下各位置的反向梯度 | [Chen 等](papers.md#paper-grad-sink) 在因果掩码下分析前向汇聚如何集中梯度，并检验只改反向路径的干预。不能仅由一张注意力图推断梯度大小 |

还有一个相近名称。[Residual Sinks](phenomena/activations.md#residual-sinks) 沿**固定通道**统计多个 token，考察它们如何改变 RMSNorm 分母。上表的残差峰沿**固定位置**观察整行。可用[分子与分母的交叉对照](differential-diagnosis.md#rms)区分作用。

<a id="icl"></a>

## 都能答对，头做了什么

| 输入变化 | 现象 | 证据及限制 |
|---|---|---|
| 让 A B … A 中的 B 换成 C | [归纳头](phenomena/attention.md#induction-heads) | 检查是否读取匹配前缀的后继并促进新的续写。[Olsson 等](papers.md#paper-induction) 对不同模型给出的因果证据强度不同 |
| 将带有答案的证据从文章开头移到末尾 | [检索头](phenomena/attention.md#retrieval-heads) | [Wu 等](papers.md#paper-retrhead) 测证据复制，[Lin 等](papers.md#paper-dynamic-heads) 还按生成步骤测活跃集合。平均得分高的头未必每步都活跃 |
| 让同一批词按两种规则配对，换一个没出现过的输入 | [函数向量头](phenomena/attention.md#function-vector-heads) | [Todd 等](papers.md#paper-function-vectors) 通过替换和注入检验任务迁移。需排除只改变常见候选词偏好的解释 |
| 保持主体，换所问的关系 | [主体属性富集与提取](phenomena/depth-training.md#subject-enrichment) | [Geva 等](papers.md#paper-geva-recall) 干预流向预测位置的注意力边，区分关系与主体的传递阶段 |
| 前文含有或不含一个已经被预测的词 | [复制抑制](phenomena/attention.md#copy-suppression) | [McDougall 等](papers.md#paper-copy-suppress) 在 GPT-2 Small 中发现有些头会压低复制候选词的分数。头关注了一个词，也可能降低它的分数 |

同一个头可能在多项测试中得高分。[Yin 与 Steinhardt](papers.md#paper-icl-heads) 对比归纳头与函数向量头时，还区分了长序列前后位置的损失差和少样本任务准确率。两种指标回答不同问题，建议在同一批头上交叉报告。

<a id="depth"></a>

## 深度上的相似现象

| 容易连在一起解释的观察 | 证据能区分什么 |
|---|---|
| [表示趋同](phenomena/representations.md#token-rank)、[注意力近秩一](phenomena/attention.md#attention-collapse)、[注意力写入降维](phenomena/representations.md#attention-output-collapse) | 三个矩阵分别按 token、query 和跨样本的写入取行。单头路由、合并后的写入和残差流之间夹着 V、输出投影及残差加法。[三个谱指标](diagnostics.md#spectrum) |
| [预测排名稳定](phenomena/routing-output.md#token-rank-saturation)、[深层更新变小](phenomena/depth-training.md#curse-of-depth)、[深层可剪](phenomena/depth-training.md#deep-ineffectiveness) | 第一名保持、相对更新量小、删层后分数接近分别需要逐层读出、测残差和实际删层。[删层对照](differential-diagnosis.md#depth) |
| [残差擦除](phenomena/depth-training.md#residual-erasure) 与 [消融补偿](phenomena/depth-training.md#hydra-effect) | 前者在正常前向中寻找抵消，后者比较干预前后下游响应的差。一个模型中两者可能共存 |
| [块内各层跨轮收敛](phenomena/depth-training.md#cyclic-fixed-points)、[轮末绕行](phenomena/depth-training.md#latent-orbits)、[解被改错](phenomena/depth-training.md#latent-overthinking) | 固定采样边界后比较原空间的回返和扰动响应。用同一读出头另外记录答案。有限轨迹、局部稳定与答题表现分别报告 |

<a id="routing"></a>

## 路由和输出层的三个分母

- [跨层路由](phenomena/depth-training.md#depth-routing-collapse) 的分母来自同一 token 可读取的历史来源。比较不同深度时列出来源数量和定义。
- [专家负载](phenomena/routing-output.md#expert-load-imbalance) 统计一批 token 发出的分配请求。[末尾丢弃](phenomena/routing-output.md#drop-towards-end) 要进一步按位置分组，区分请求与实际处理。即使负载均衡，[同一专家内的表示](phenomena/routing-output.md#moe-collapse) 仍可能聚簇。
- [困难 token 的备选路由](phenomena/routing-output.md#fragile-token-misrouting) 比较同一位置的多个专家组合。概率在词表上归一化，差距按位置汇总。用真实答案挑选组合与仅凭前缀选路使用的信息不同。

词表层面另有三种判据。[无法严格排第一](phenomena/routing-output.md#unargmaxable) 问单个词的线性不等式能否成立，[复述失败](phenomena/routing-output.md#undertrained-tokens) 问一次实际输入输出，[Softmax Bottleneck](phenomena/routing-output.md#softmax-bottleneck) 则约束跨语境矩阵的秩。[检查方法](diagnostics.md#output)
