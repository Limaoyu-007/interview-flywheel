
Token 是语言模型处理文本时使用的基本离散**单位**

## Tokenizer（Token怎么来）

文本被分成很多的token

### 怎么切割、为什么这么切割、采用什么算法


### Vocabulary（词表）
类似数据库 映射token和id（TokenID） 再通过id去数据里取到 向量


### 工程问题

词表越大，模型每次预测需要面对的候选空间就越大


## Embedding（向量）

一个token 映射 一个向量 才能参与数学计算


### 计算开始
点积
余弦相似度
欧式距离

|对比维度|点积|余弦相似度|欧氏距离|
|---|---|---|---|
|英文|Dot Product|Cosine Similarity|L2 Distance|
|衡量对象|方向与长度的共同作用|方向|空间距离|
|是否受向量长度影响|是|否|是|
|越相似时|通常越大|越大|越小|
|数值范围|无固定上下界|[-1,1]|[0,+∞)|
|时间复杂度|O(D)|O(D)|O(D)|
|常见应用|推荐、Attention|文本语义检索|向量近邻搜索|


## Transformer
它引入的核心设计是，让序列中的 Token 通过 Attention 机制直接建立联系


## 自回归生成

![[自回归生成.png|510]]

### 强依赖关系 就是单线程的速度
### 持续放大幻觉


### 下一个Token怎么选的

#### Logits：模型输出的原始分数

#### Softmax：把分数转换成概率
（1）Temperature：温度参数 （多了一个除法）
- Temperature 越低，概率越集中在高分 Token 上。
- Temperature 越高，概率分布越平缓，低分 Token 被选择的机会越大。

（2）Top-K：限制候选 Token 数量
那么可以只保留概率最高的 K 个候选 Token。

（3）Top-P：核采样（Nucleus Sampling）
按照概率从高到低排序，保留累计概率达到指定阈值的最小候选集合。

|业务场景|Temperature 参考值|主要需求|
|---|--:|---|
|校园通知结构化提取|0～0.2|字段稳定|
|SQL 生成|0～0.2|语法和业务准确性|
|Tool Calling|0～0.3|工具选择与参数稳定|
|RAG 知识库问答|0～0.3|忠于检索资料|
|AI 面试评价|0.1～0.4|评价一致性|
|校园陪伴聊天|0.5～0.9|自然性与多样性|
|创意文案|0.7～1.0|表达多样性|
|小说创作|0.8～1.2|创造性|
#### Greedy Decoding：贪心解码
每次都选概率最大的Token

#### Sampling：随机采样


## Context Window上下文窗口


Context Engineering 的目标可以理解为：
**在有限的 Token 预算下，尽可能保留当前任务所需要的有效信息。**


## KVcache（大模型生成Token用的缓存）


## Prefill 与 Decode阶段

### 四个性能指标

（1）TTFT：Time To First Token
首 Token 延迟。

（2）TPOT：Time Per Output Token
平均每个后续输出 Token 所需要的时间。

（3）TPS：Tokens Per Second
每秒处理或生成的 Token 数量。

（4）E2E Latency：端到端延迟
从用户发起请求，到完整回答生成结束的总耗时


