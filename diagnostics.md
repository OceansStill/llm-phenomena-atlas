# 测量与干预

这里收录 16 项诊断。先确定采样位置、矩阵和分母，再决定需要哪种对照。文末给出正确答案保持率的两种定义，便于比较固定预算与超出训练轮数后的表现。

[现象索引](README.md) · [论文索引](papers.md) · [按观察结果选择对照](differential-diagnosis.md)

- **通用 LLM**　[逐层读出](#lens) · [加权写入](#weighted-values) · [选头与替换](#heads) · [输入扰动](#input-sensitivity) · [位置与精度对照](#position) · [表示几何](#geometry) · [三种谱指标](#spectrum) · [单元活性](#activity) · [激活替换与消融](#patching) · [正确性探针](#truth) · [训练监测](#training)
- **专家路由与词表输出**　[MoE 路由对照](#routing) · [词表几何与分词](#output)
- **跨层读取与循环模型**　[跨层来源消融](#source-reads) · [答案保持与复用](#retain) · [方向稳定性](#directional)

## 通用 LLM

<a id="lens"></a>

### 逐层预测轨迹与答案翻转

在固定输入和同一预测位置，用最终的归一化与输出头读出每层状态（logit lens），或在独立数据上学习逐层仿射校准（tuned lens）。对齐正确词与竞争词的 logit 差、首次读对层、首次读对后又变错的层。Halawi 等比较真假 few-shot 示范，发现错误示范可使预测在某一层之后逐渐偏离。跨层读出能力与最终生成正确率应分别记录。

例如第一名连续三层相同，第二名和第三名却在最后两层互换了位置。逐名次计算第 r 名与末层保持一致的起点，同时记录分差和真实下一词的损失。Yom Din 等将中间状态线性映射到末层表示，说明读出方式会影响所见的预测轨迹。用另一个读出复测时，分开报告结果。

[Belrose 等（arXiv 2023）](https://arxiv.org/abs/2303.08112) · [Halawi 等（ICLR 2024）](https://arxiv.org/abs/2307.09476) · [Lioubashevski 等（ICML 2025）](https://proceedings.mlr.press/v267/lioubashevski25a.html) · [Yom Din 等（LREC-COLING 2024）](https://aclanthology.org/2024.lrec-main.840/)

适用条目　[Deep-Layer Ineffectiveness / Layer Redundancy](phenomena/depth-training.md#deep-ineffectiveness) · [Curse of Depth](phenomena/depth-training.md#curse-of-depth) · [Subject Enrichment and Attribute Extraction](phenomena/depth-training.md#subject-enrichment) · [Token Rank Saturation](phenomena/routing-output.md#token-rank-saturation)

<a id="weighted-values"></a>

### 注意力加权值与实际写入

在每个头里计算单个来源对输出的向量贡献，即注意力权重乘 value 后再做该头的输出投影。并列查看接收权重、贡献范数以及贡献与总写入的夹角，能看到高权重小 value 或不同来源互相抵消。

[Kobayashi 等（EMNLP 2020）](https://aclanthology.org/2020.emnlp-main.574/) · [Guo 等（arXiv 2024）](https://arxiv.org/abs/2410.13835)

适用条目　[Attention Sinks](phenomena/attention.md#attention-sinks) · [Secondary Attention Sinks](phenomena/attention.md#secondary-sinks) · [Active–Dormant Attention Heads](phenomena/attention.md#active-dormant) · [Value-Non-Mixing](phenomena/attention.md#value-non-mixing) · [Value-State Drains](phenomena/activations.md#value-drains) · [Residual-State Peaks](phenomena/activations.md#residual-peaks) · [Gradient Sinks](phenomena/depth-training.md#gradient-sinks)

<a id="heads"></a>

### 注意力头的定位、写入与替换

某个头在随机重复串上指向正确位置，能否解释它在少样本问答中的作用？把筛选和验证分开。

1. 在开发集按预先指定的量选头，例如匹配前缀后一位的注意力、证据复制召回率，或换回任务平均写入后的恢复量。多个分数相关时，单列同时高分的头。
2. 在留出集按同一预测位置检查加权写入和目标分差。对照消融同层、同数量的其他头。跨步比较时记录每步的头集合以及交集大小除以并集大小。两集合均为空时单列。
3. 检验可替换性时，Q 按原始 query 头统计，K、V 按未复制的 KV 头统计。对照原模型、替换和消融，分别记录重建误差与模型损失。共享 KV 的多个 query 头要注明干预作用范围。

用真实输出或未来位置选出的头只能用于事后分析。评估实时选择时，限制为当前步已经可用的信息。

[Yin 与 Steinhardt（ICML 2025）](https://proceedings.mlr.press/v267/yin25e.html) · [Lin 等（ACL 2026）](https://aclanthology.org/2026.acl-long.715/) · [Shaikh 等（arXiv 2026）](https://arxiv.org/abs/2603.13314)

适用条目　[Inter-head Linear Predictability](phenomena/attention.md#inter-head-predictability) · [Retrieval Heads](phenomena/attention.md#retrieval-heads) · [Induction Heads](phenomena/attention.md#induction-heads) · [Function Vector Heads](phenomena/attention.md#function-vector-heads)

<a id="input-sensitivity"></a>

### 输入扰动与信息挤压

构造长度和任务相同的配对输入，只改决定答案的线索。比较最后位置的隐藏距离、两组正确答案的 logit margin 以及最终输出。分组改变线索距离与数值精度，可以定位哪类前缀差异在传播中消失。

[Barbero 等（NeurIPS 2024）](https://arxiv.org/abs/2406.04267)

适用条目　[U-Shaped Positional Attention Bias / Lost in the Middle](phenomena/attention.md#lost-in-the-middle) · [Information Over-Squashing](phenomena/representations.md#oversquashing)

<a id="position"></a>

### 分离位置、距离和数值精度

把一段证据从开头挪到中间，绝对位置和它离预测位置的距离通常一起改变。可按问题选择控制量。

| 要隔离的因素 | 保持不变 | 改变与记录 |
|---|---|---|
| 整体平移误差 | 旋转前的 Q、K，掩码和相对距离 | 平移所有 position IDs，分别提高旋转角、旋转运算和点积精度，比较分数残差 |
| 相对距离 | 旋转前的向量和频率设置 | 扫描相对距离，统计打分反转、严格相等和容差内接近 |
| 证据在长文中的位置 | 问题、总长度、证据内容和干扰文档集合 | 轮换位置并平衡文档次序，对齐证据注意力与逐题正确率 |
| 词元内容与位置 | 分别固定同一位置或同一词串 | 换文本或平移词串，记录单元触发率，按有效长度分组 |

在真实文本上移动证据会改变可用前缀。要定位纯打分效应，可先用固定向量做数值对照，再检验整模型是否出现相应行为。

[Wang 等（TMLR 2025）](https://arxiv.org/abs/2411.13476) · [Du 等（arXiv 2026，v1）](https://arxiv.org/html/2605.15514v1) · [Liu 等（TACL 2024）](https://aclanthology.org/2024.tacl-1.9/) · [Hsieh 等（Findings of ACL 2024）](https://aclanthology.org/2024.findings-acl.890/)

适用条目　[Attention Dispersion](phenomena/attention.md#dispersion) · [RoPE Relative-Position Breakdown in BF16](phenomena/attention.md#bf16-rope) · [U-Shaped Positional Attention Bias / Lost in the Middle](phenomena/attention.md#lost-in-the-middle) · [RoPE Score Inversion and Aliasing](phenomena/attention.md#rope-inversion-aliasing) · [Retrieval Heads](phenomena/attention.md#retrieval-heads) · [Massive Values in Q and K](phenomena/activations.md#qk-outliers) · [Positional Neurons](phenomena/activations.md#positional-neurons)

<a id="geometry"></a>

### 余弦逐维分解与表示谱

对原始表示、去均值表示和逐维标准化表示分别统计随机对余弦及近邻排序。同时查看各维对点积的贡献和表示谱。训练/评估分割应在拟合去均值、标准化和学习读出前确定。

[Timkey 与 van Schijndel（EMNLP 2021）](https://arxiv.org/abs/2109.04404) · [Ethayarajh（EMNLP-IJCNLP 2019）](https://aclanthology.org/D19-1006/) · [Nait Saada 等（ICML 2025）](https://proceedings.mlr.press/v267/nait-saada25a.html)

适用条目　[Residual-State Peaks](phenomena/activations.md#residual-peaks) · [Outlier Features / Channels](phenomena/activations.md#outlier-channels) · [Representation Anisotropy](phenomena/representations.md#anisotropy) · [Rogue Dimensions](phenomena/representations.md#rogue-dimensions) · [Subspace Collapse in Next-Token Prediction](phenomena/representations.md#subspace-collapse) · [Token Embedding Degeneration](phenomena/representations.md#token-embedding-degeneration) · [High-Dimensional Abstraction Phase](phenomena/representations.md#high-dimensional-abstraction) · [Representation Collapse in Sparse MoE](phenomena/routing-output.md#moe-collapse)

<a id="spectrum"></a>

### 有效秩、谱熵与能量阈值

同一矩阵的非零奇异值为 3 和 1。按奇异值占比计算的有效秩约为 1.755，按平方能量占比计算的熵指数约为 1.384，覆盖 90% 能量只需 1 个方向。

| 量 | 权重或规则 | 例子 | 论文中的对象 |
|---|---|---|---|
| 有效秩 | 奇异值除以奇异值之和 | 0.75、0.25 | Wang 等定义 4.1，按列中心化的注意力写入。图 2 再除以隐藏宽度 |
| 能量谱熵 | 奇异值平方除以平方和 | 0.90、0.10 | Queipo-de-Llano 等式（1），单个序列的 token 表示。原文研究熵，这里另给指数便于比较 |
| 能量阈值秩 | 按奇异值从大到小累加平方能量占比，达到阈值即停 | 阈值取 0.90，第一项即达标 | Sanyal 等第 2 节，softmax 后的单头注意力矩阵 |

前两项给定权重 $p$ 后，熵为 $H(p)=-\sum_j p_j\ln p_j$，熵指数为 $\exp(H(p))$。只对非零奇异值求和。零矩阵另记为零能量。复测时写清矩阵的行和列、是否中心化、如何处理 BOS 和填充，以及先按样本算还是先合并样本。

[Wang 等（ICML 2026）](https://proceedings.mlr.press/v306/wang26bh.html) · [Queipo-de-Llano 等（ICLR 2026）](https://arxiv.org/abs/2510.06477) · [Sanyal 等（TMLR 2026）](https://openreview.net/pdf?id=2zQn0bUoPf)

适用条目　[Attention Collapse / Lazy Layers](phenomena/attention.md#attention-collapse) · [Rank Collapse / Token Uniformity](phenomena/representations.md#token-rank) · [Rank Collapse in Width](phenomena/representations.md#rank-in-width) · [Compression Valleys](phenomena/representations.md#compression-valleys) · [Dimensional Collapse in Attention Outputs](phenomena/representations.md#attention-output-collapse)

<a id="activity"></a>

### 前馈单元活性分布

分别对每个样本计算活跃单元比例，对每个单元计算跨样本触发率。ReLU 可报告严格非零率，SwiGLU 应记录阈值和激活尺度。删除罕见单元时同时看稀有任务子集，以免平均分盖住专门功能。

对仍会激活的单元，统计覆盖 95% 触发的最少词串数，并按位置画触发率。固定词串换位置，再固定位置换内容，区分片段选择性与位置偏好。

[Li 等（ICLR 2023）](https://arxiv.org/abs/2210.06313) · [Gerstner 等（EMNLP 2026）](https://aclanthology.org/2026.emnlp-main.455/) · [Voita 等（Findings of ACL 2024）](https://aclanthology.org/2024.findings-acl.75/)

适用条目　[Lazy Neuron Phenomenon / Activation Sparsity](phenomena/activations.md#lazy-neurons) · [Dead Neurons](phenomena/activations.md#dead-neurons) · [N-gram-Detecting Neurons](phenomena/activations.md#ngram-neurons) · [Positional Neurons](phenomena/activations.md#positional-neurons)

<a id="patching"></a>

### 激活替换与消融后的补偿

对语义匹配的干净输入和扰动输入，在同一层、位置替换激活，测量正确答案相对干扰答案的 logit 差恢复了多少。用同层随机位置或对照方向检验选择性。记录后层是否产生反向补偿，避免只用总效应判定模块无用。

裁剪异常通道时，内容与归一化分母会一起改变。可用[分子和分母的四组对照](differential-diagnosis.md#rms)将两者分开。若换回某个头的任务平均写入，需用其他样本估计均值和选择候选头。

[Zhang 与 Nanda（ICLR 2024）](https://arxiv.org/abs/2309.16042) · [McGrath 等（arXiv 2023）](https://arxiv.org/abs/2307.15771) · [Rushing 与 Nanda（ICML 2024）](https://proceedings.mlr.press/v235/rushing24a.html) · [Todd 等（ICLR 2024）](https://proceedings.iclr.cc/paper_files/paper/2024/hash/4ae163cb8788970e53b4fd9578141139-Abstract-Conference.html) · [Qiu 等（COLM 2026）](https://proceedings.colm.cc/paper_files/paper/2026/hash/19f10adb6749b0c9f1ff7610bd01d44d-Abstract-Conference.html)

适用条目　[Attention Sinks](phenomena/attention.md#attention-sinks) · [Copy Suppression](phenomena/attention.md#copy-suppression) · [Massive Activations](phenomena/activations.md#massive-activations) · [Outlier Features / Channels](phenomena/activations.md#outlier-channels) · [Residual Sinks / Outlier-Driven Rescaling](phenomena/activations.md#residual-sinks) · [Super Weights / Super Activations](phenomena/activations.md#super-weights) · [Weakening Neurons](phenomena/activations.md#weakening) · [Entropy Neurons](phenomena/activations.md#entropy-neurons) · [LayerNorm Outlier Dimensions](phenomena/activations.md#layernorm-outliers) · [Token Frequency Neurons](phenomena/activations.md#frequency-neurons) · [Repetition Neurons](phenomena/activations.md#repetition-neurons) · [Deep-Layer Ineffectiveness / Layer Redundancy](phenomena/depth-training.md#deep-ineffectiveness) · [Residual Stream Erasure](phenomena/depth-training.md#residual-erasure) · [Hydra Effect / Self-Repair](phenomena/depth-training.md#hydra-effect) · [Function Vector Heads](phenomena/attention.md#function-vector-heads) · [Subject Enrichment and Attribute Extraction](phenomena/depth-training.md#subject-enrichment)

<a id="truth"></a>

### 正确性探针与外部行为

在独立训练集上，用答案相关 token 的隐藏状态拟合正确性探针，在留出集上报告 AUROC，并和模型输出置信度比较。按任务或数据集分割可检验可迁移性。能从状态预测错误只提供可读性证据，还可通过干预检验模型是否使用相应信息。

例如生成错误答案后，某个答案 token 的状态可能暴露错误。把生成前的预测、生成中的监测与整段生成后的检测分开，逐项写明探针能看见哪些 token。生成后才出现的信号不能用于生成前的预警。

[Orgad 等（ICLR 2025）](https://arxiv.org/abs/2410.02707)

适用条目　[Entropy Neurons](phenomena/activations.md#entropy-neurons) · [Token Rank Saturation](phenomena/routing-output.md#token-rank-saturation)

<a id="training"></a>

### 训练不稳定性监测

在同一批训练步对齐 logits 尺度、注意力行熵、裁剪前梯度、残差 RMS、损失和学习率。分别记录逐层统计、逐坐标尾部和时间序列，区分长时间失配与瞬时尖峰。控制优化器、精度或学习率后再比较。

[Zhai 等（ICML 2023）](https://proceedings.mlr.press/v202/zhai23a.html) · [Wortsman 等（ICLR 2024）](https://arxiv.org/abs/2309.14322) · [Huang 等（ICLR 2025）](https://proceedings.iclr.cc/paper_files/paper/2025/hash/7a70ad3d9c704fb9b81b5c69eda722dc-Abstract-Conference.html) · [Shleifer 等（arXiv 2021）](https://arxiv.org/abs/2110.09456)

适用条目　[Attention Entropy Collapse](phenomena/attention.md#attention-entropy) · [SwiGLU Weight Alignment / Outlier Amplification](phenomena/activations.md#swiglu) · [Curse of Depth](phenomena/depth-training.md#curse-of-depth) · [Premature Upper-Layer Attention Specialization](phenomena/depth-training.md#premature-attention) · [Pre-LN Gradient Magnitude Mismatch](phenomena/depth-training.md#gradient-mismatch) · [Attention Logit Growth](phenomena/depth-training.md#logit-growth) · [Gradient Spikes](phenomena/depth-training.md#gradient-spikes) · [Gradient Sinks](phenomena/depth-training.md#gradient-sinks)

## 专家路由与词表输出

<a id="routing"></a>

### 专家分配、容量与备选路由

两个专家各处理了 100 个 token。如果容量都是 100，截断前的请求数可能是 100 和 300。仅看处理量会漏掉第二个专家的 200 次溢出。以下比较使用同一 MoE 层，注明 top-k、共享专家和容量限制。

- **看负载。** 分别统计截断前分配次数、溢出和实际处理量。保留路由分数，只打乱分派顺序，再按原位置统计丢弃率。
- **看选择。** 固定前缀切换训练检查点，再固定检查点切换前缀。分别报告专家集合重叠与 top-k 边界分差。看专家内聚簇时可加入保持负载的随机分组。
- **看效用。** 在已知真实下一词的同一位置比较默认与备选路径。固定分组，逐步增加备选预算，分别报最佳、平均与默认概率。在线选择器须另报仅凭前缀选路的成绩和总开销。

[Fedus 等（JMLR 2022）](https://jmlr.org/papers/v23/21-0998.html) · [Xue 等（ICML 2024）](https://proceedings.mlr.press/v235/xue24c.html) · [Dai 等（ACL 2022）](https://aclanthology.org/2022.acl-long.489/) · [Yoon 等（arXiv 2026）](https://arxiv.org/abs/2605.07260)

适用条目　[Representation Collapse in Sparse MoE](phenomena/routing-output.md#moe-collapse) · [Routing Fluctuation](phenomena/routing-output.md#routing-fluctuation) · [Drop-towards-the-End](phenomena/routing-output.md#drop-towards-end) · [Expert Load Imbalance](phenomena/routing-output.md#expert-load-imbalance) · [Context-Independent Expert Specialization](phenomena/routing-output.md#context-independent-experts) · [Expert Misrouting on Fragile Tokens](phenomena/routing-output.md#fragile-token-misrouting)

<a id="output"></a>

### 词表可达性、分词与输出秩

一个生僻符号没有被原样复述，先记录输入和输出的 token ID。同一字符串可能对应多种切分。把字符串复述、指定 ID 的输出概率和线性输出头的几何分开检查。

**单个词的严格第一名。** 设固定输出头的第 $i$ 行为 $w_i$，偏置为 $b_i$。检查是否存在同一个 $h$，使每个竞争词 $j\ne i$ 都满足 $(w_i-w_j)^\top h + b_i-b_j>0$。若无解，词 $i$ 无法严格排第一。若有解，仍需检验模型在实际输入上能否产生相应状态。与其他词并列第一时需注明解码规则。

**多个语境的秩。** 在未截断的 logits 上减去同一参照词的分数，得到词间对数几率。沿语境轴逐列中心化，报告数值秩阈值。线性输出头隐藏宽度为 d 时，所得矩阵秩至多为 d。这一上界本身不能判定哪一个词不可达。

[Grivas 等（ACL 2022）](https://aclanthology.org/2022.acl-long.465/) · [Land 与 Bartolo（EMNLP 2024）](https://aclanthology.org/2024.emnlp-main.649/) · [Yang 等（ICLR 2018）](https://arxiv.org/abs/1711.03953)

适用条目　[Token Embedding Degeneration](phenomena/representations.md#token-embedding-degeneration) · [Unargmaxable Tokens](phenomena/routing-output.md#unargmaxable) · [Under-trained Tokens / Glitch Tokens](phenomena/routing-output.md#undertrained-tokens) · [Softmax Bottleneck](phenomena/routing-output.md#softmax-bottleneck)

## 跨层读取与循环模型

<a id="source-reads"></a>

### Attention Residual 的来源读取与消融

先写明来源是单个子层写入、块内写入和，还是累积隐藏状态。对每个来源分别记录读取权重、写入范数、加权写入在总和上的投影。固定其他权重后消去一项，与删除后重新归一化或重新运行路由分开报告。

[Kimi Team（2026 技术报告）](https://arxiv.org/abs/2603.15031) · [Luo 等（arXiv 2026）](https://arxiv.org/abs/2605.18855) · [Kobayashi 等（EMNLP 2020）](https://aclanthology.org/2020.emnlp-main.574/)

适用条目　[Routing Collapse across Depth](phenomena/depth-training.md#depth-routing-collapse)

<a id="retain"></a>

### Loop 的计算、保持与复用

固定输入，对每一轮都读出答案，分别统计首次解出、指定后续轮仍然正确、连续保持正确。若有模拟器或可验证的中间步骤，可替换中间状态，观察后续是否能正确消费其内容。Zhou 等的实验对象是 Mealy 机的上下文执行任务。

答案保持与状态复用有不同判据。可在中间结果首次正确及晚几轮时分别冻结同一位置，比较后续结果。Mealy 机有可验证的状态转移，迁移到自然语言任务时需另行定义正确的中间结果。[固定轮次的双向翻转示例](differential-diagnosis.md#loop)

[Zhou 等（arXiv 2026）](https://arxiv.org/abs/2610.19768)

适用条目　[Latent Overthinking](phenomena/depth-training.md#latent-overthinking)

<a id="directional"></a>

### 固定点附近的方向稳定性与潜在推理监测

同时比较相邻状态的相对更新量、答案 margin 与扰动后的多轮轨迹。在真实更新方向、随机方向、局部最大奇异方向分别加等范数微扰。TRM 的 Sudoku 实验观察到轨迹方向可能收缩，而其他方向仍扩张。对语言模型，另可对照固定前缀上不同循环次数和 prompt 扰动的读出。

同一状态可能沿实际更新方向收缩，却在另一个方向上把微扰放大。把一步的放大倍数与多轮后的距离分别画出。若实际更新为零，方向未定义。Huginn 的轨迹还包括定向漂移，可在前半段估计方向，在后半段检验净位移。

[Krishna 等（arXiv 2026）](https://arxiv.org/abs/2609.26487) · [Olszowiec 等（arXiv 2026）](https://arxiv.org/abs/2610.18127) · [Geiping 等（NeurIPS 2025）](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3b01972cf31e6fa0fe29e4b8b5c2a0a1-Abstract-Conference.html)

适用条目　[Layer-wise Cyclic Fixed Points](phenomena/depth-training.md#cyclic-fixed-points) · [Latent Orbits](phenomena/depth-training.md#latent-orbits) · [Latent Overthinking](phenomena/depth-training.md#latent-overthinking)

## 可直接计算的量

以下是把现象用于新实验时可采用的操作定义。使用论文阈值复现特定结果时，以各篇原文为准。

- **矩阵谱。** 首方向平方能量占比等于最大奇异值的平方除以全部奇异值平方和。其余定义和例子见[有效秩、谱熵与能量阈值](#spectrum)。
- **位置接收的注意力。** 对来源位置 $j$，在能看到它的 query 集合 $Q_j$ 上取平均，即 $s_j=\sum_{i\in Q_j}A_{ij}/|Q_j|$。长度、掩码和可见距离会改变基线，宜与同条件下的均匀注意力或匹配位置比较。
- **残差更新。** 对加法残差块记录 $\|h_{\ell+1}-h_\ell\|_2/(\|h_\ell\|_2+\varepsilon)$ 以及二者夹角。在替换式残差路由中，同时记录显式的来源混合与子层写入，才能区分读取变化和新计算。
- **条件正确保持率。** 令 $c_t(x)\in\{0,1\}$ 表示第 $t$ 轮的答案是否正确。以第 $t$ 轮答对的样本为队列，给出队列大小、末轮正确比例和全程正确比例。若队列为空，则记为未定义。

$$
R_{\mathrm{end}}(t,T)=
\frac{\sum_x c_t(x)c_T(x)}{\sum_x c_t(x)},\qquad
R_{\mathrm{all}}(t,T)=
\frac{\sum_x\prod_{u=t}^{T}c_u(x)}{\sum_x c_t(x)}.
$$

例如，一题在第 20、21、22 轮依次为「对、错、对」。从第 20 轮追踪至第 22 轮，它在末轮保持率中计为成功，在全程保持率中计为失败。若以「首次解出」构建队列，则只纳入首次答对恰好发生在第 $t$ 轮的样本。多轮自回归比较需固定提示词、输出位置和解码规则，或明确比较自由生成的整段答案。
