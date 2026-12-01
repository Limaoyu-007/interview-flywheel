
AMQP协议 类似 http
建立一个 TCP连接
channel 在此之上复用

## 如何实现

### ChannelID


### AMQPFrame 协议帧


![[AMQP数据帧.svg]]



<!-- interview:5db8f1b477f44413b84ec0529445c6a0 -->
### 面试口述 · 2026-12-01

**问题**　多个 RabbitMQ Channel 共用一条 TCP 连接时，接收方怎么从交错到达的 AMQP 帧中分辨出每一帧属于哪个 Channel？

**我的口述**　AMQP 帧中记录了 Channel 的 ID，通过这个 ID 就可以分辨出该通知进入哪一个队列。

**评分**　6/10。技术准确性 3/6，要点覆盖 1/2，表达结构 2/2。你答中了关键字段，表述也简洁。主要失分在最后一步：接收方用帧头里的 Channel ID 判断当前帧属于哪个 Channel。对于发布的消息，目标队列由交换机按路由规则确定。

**参考回答**　以 RabbitMQ 常用的 AMQP 0-9-1 为例，每个帧的帧头都带有一个通道号。接收方从 TCP 字节流中依次解析各帧，读取通道号，再把当前帧交给这条连接上对应的 Channel 处理。所以即使不同 Channel 的帧交错到达，也能逐帧区分。
<!-- /interview -->
