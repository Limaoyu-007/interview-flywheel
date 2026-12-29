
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
