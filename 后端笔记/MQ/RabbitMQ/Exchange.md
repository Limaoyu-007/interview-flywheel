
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