
- **数据划分：** RabbitMQ 传统队列以 Queue 为分布单位，通过多个 Queue 实现业务分片。
    
- **数据路由：** Exchange 决定目标 Queue，集群内部负责定位对应节点。
    
- **数据副本：** Quorum Queue 为每个队列建立独立的 Raft 复制组。
    
- **高可用：** 通过多数派确认、Leader 选举与故障转移实现。


