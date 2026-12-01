
## 四种常用的Exchange

|类型|中文|路由策略|
|---|---|---|
|Direct|直连交换器|精确匹配|
|Fanout|广播交换器|全部转发|
|Topic|主题交换器|通配符匹配|
|Headers|头部交换器|消息属性匹配|

规则围绕 RoutingKey 和 BindingKey
**Binding 是提前配置在服务端的路由规则，RoutingKey 是生产者每次发送消息时提供的路由信息**

### Direct Exchange 精准匹配

RoutingKey 和 BindingKey 完全相等。

### **Fanout Exchange：广播**

**忽略 RoutingKey，将消息路由到所有与自己绑定的队列。**

### **Topic Exchange：通配符匹配**

BindingKey 按照正则的规则 和 RoutingKey 匹配

### **Headers Exchange：属性匹配**


建立 Binding 时，我们可以指定多个属性作为匹配条件。

<!-- interview:634a43e5422f472d92f2dfae6e20c25a -->
### 面试口述 · 2026-12-01

**问题**　生产者把消息发给 Exchange 后，Direct、Fanout、Topic 和 Headers 四种交换器各自根据什么条件决定投递到哪些队列？

**我的口述**　有两个关键的 key，一个是 routing key，一个是 binding key。创建队列时，通过 binding key 把队列和 exchange 绑定。生产者把消息发到 exchange 时会提供 routing key。Direct 模式下，routing key 和 binding key 相等，就把消息投递到这个队列。Fanout 类似广播，会把消息投递到所有和 exchange 连接的队列。Topic 是主题模式，除了 routing key，还会加上消息的主题等信息。Topic 通过正则和 binding key 匹配，handler 才是携带其他属性信息和 binding key 匹配。

**评分**　6/10。技术准确性 3/6，要点覆盖 2/2，表达结构 1/2。Direct 的精确匹配和 Fanout 的广播范围答对了，也提到了四类交换器的路由依据。队列可以先声明、再绑定，binding key 在建立绑定时指定。主要失分在后两类：Topic 的主题信息由 routing key 表达，没有额外的主题字段，匹配用的是分段通配符，并非正则表达式。最后一类应叫 Headers，你提到了属性匹配，但匹配双方应是消息头和绑定参数。先讲两个 key 再逐类说明，开头清楚，结尾把 Topic 和 Headers 的条件混在了一起。

**参考回答**　Direct 看 routing key 是否与某个队列的 binding key 完全相等，相等就投递，多个队列都匹配就都投递。Fanout 忽略 routing key，把消息投递给所有与它绑定的队列。Topic 用绑定时指定的模式匹配 routing key，两者都按点号分段，星号（*）匹配恰好一段，井号（#）匹配零段或多段。Headers 也忽略 routing key，它用消息头与绑定参数中指定的条件匹配。x-match 设为 all 时要求所有条件都满足，设为 any 时满足任意一个即可。
<!-- /interview -->
