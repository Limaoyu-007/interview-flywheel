存在当前这台机器的 JVM 堆内存里，可以理解成“带容量上限、过期时间和自动淘汰功能的超级 `ConcurrentHashMap`”）。多级缓存就是：先查本地 Caffeine（最快、不走网络）→ 没命中查共享的 Redis → 还没命中查 MySQL。


## Caffeine底层数据结构
[[ConcurrentHashMap]]

