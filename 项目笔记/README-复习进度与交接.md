# 面试复习进度与交接索引（下次新对话直读）

> **更新日期**：2026-12-09（下午）  
> **当前主攻目标**：**小红书【28届实习】AI全栈工程师 - 跨境电商&支付**（**明天周四 12-10 上午面试**；真实 JD 职位类型为**后端开发**：**80% 硬核交易/支付后端 + 20% 驾驭 AI 编程工具区分“能跑通” vs “真的正确”**；兼顾毕马威后端开发实习）  
> **协作约定与已定型备战打法（下次新对话直接沿用！）**：
> 1. **全程以用户最新简历上的包装口径为准**（守住单体多模块、开发测试环境压测、原表未加 DB 同用户防重唯一索引等诚实边界，并用大厂演进方案补强）；`lmy-Agent` 不硬吹成重项目，只作“出于兴趣零框架探索过多 Bot 群聊与 Tool Calling、踩过真实工程坑”的诚实加分点；
> 2. **`D:\mianshi\面试飞轮\后端笔记\` 与用户手写的单条笔记只读不改**；沉淀内容统一维护在下面 4 份复盘文档中；
> 3. **下次新对话直接读本索引 + 对应复盘文档即可，无需重扫 `BusBooking` / `Department` / `lmy-Agent` 源码！**
> 4. **已定型「三层攻防备战法」+ 互动与表达偏好（重要！）**：
>    * **每次只讲 1 个点、全用大白话 + 具象比喻/实物示例、绝不一次性刷屏灌输黑话**，讲透一个再走下一个；
>    * **语气保持克制、客观、不情绪化、不吹捧/不夸大**，客观事实就说客观事实；**少用生硬的“高级包装词”**，凡出现专业简称（如“合并回源”“Upsert”等）必须先翻成大白话讲透，话术优先按用户自然说得出口的朴素表达定稿；
>    * 每条亮点统一按 **「第 0 层五步主动控场 → 第 1 层顺链路项目拷打（表/Key+SQL+双时序）→ 第 2 层顺关键词八股延伸」** 梳理；
>    * 用户喜欢**顺着底层操作系统/硬件物理原理与简明源码追问**（CPU 缓存/内存堆与栈/指令/Socket/epoll），用底层统一视角吸收最快；
>    * **算法手撕由用户自行安排练习，对话内不再代管手撕环节**。

---

## 一、核心复习四件套（所有细节与考前速览均已沉淀）

1. **🔥 周四上午考前 10 分钟速览卡（一页纸精华，早起只看这份！）**：[小红书-考前10分钟速览卡.md](小红书-考前10分钟速览卡.md)
2. **开场、自我介绍（含小红书定制版 + JD 王炸纠正 AI 代码话术）、项目总述与反问**：[面试开场与通用话术.md](面试开场与通用话术.md)
3. **项目一（校车预约｜4 条亮点完整三层攻防战书 + Redis 全景 + 跨境电商支付 5 大模块 + Spring 事务 5 步模型）**：[校车预约系统-面试深挖与八股复盘.md](校车预约/校车预约系统-面试深挖与八股复盘.md)
4. **项目二（融合考核｜卡 5～8 全部完整三层攻防战书 + 树存储/数据库全景 + 按钮 A/B 锁粒度终极拆解 + 线程池容量推导 + 设计模式）**：[部门融合考核平台-面试深挖与八股复盘.md](融合考核/部门融合考核平台-面试深挖与八股复盘.md)

---

## 二、真实代码底子 vs 简历包装边界速查（省去重读源码）

* **项目一（`D:\XinDongLi\BusBooking`）**：Java 8 + Spring Boot 2.5.6 单体多模块（`busBooking-admin` 承载管理端与移动端接口，`BusBooking_Manage` 为 Vue 3 前端）。老库真实表：`t_schedule`（班次，`cur_num` / `seat_open`）、`t_record`（预约记录，原表未加同用户防重唯一索引）、`t_bus`、`t_driver`、`t_rent`。简历重点包装并已彻底打通三层攻防的 4 条：Redis Lua + RabbitMQ 异步预约（8 并发 P95 17～22ms → 约 6ms）、公共详情与个人状态拆分缓存（64 并发/16 连接 P95 11.46ms → 4.97ms）、同事务 MySQL 提醒表（CAS 条件领取/租期恢复/版本令牌/退避与幂等收件）、班次停运一致性（行锁 + 持久化补偿表；口述“维护有效占位”统一说成“有效占座数 `cur_num`”，遇追问给 `cancel_token` / 有效占位表大厂方案）。
* **项目二（`D:\XinDongLi\Department`）**：Java 17 + Spring Boot 2.5.6 单体多模块（`departmentEvaluate-admin` / `common` / `front`，`manage` 为 Vue 3 前端）。真实业务：年度考核方案与任务书、邻接表多级指标树（`EvaluateItem` 含 `parent_id` / `is_leaf`）、七八类多主体录分（暂存 → 批量提交，含 **40% 评 A 优秀配额上限**）、递归汇总算分、已真实落地的 `PageParaUtils`（MyBatis-Plus 元数据排序白名单防 SQL 注入）。简历拔高并已打通逻辑的 4 条：邻接表 O(n) 建树 + `FOR UPDATE` + `afterCommit` 清缓存；联合唯一索引 + `ON DUPLICATE KEY UPDATE` + 用户级分布式锁（外层 `try...finally` 释放！）+ 固定顺序加锁防死锁；内存 `BigDecimal` + 后序递归 + `CASE WHEN` 批量写回 + 自定义线程池/`CompletableFuture`/按任务书隔离事务；模板方法 + 策略模式 + 元数据白名单。
* **🔥 AI 个人项目王牌底子（`D:\XinDongLi\lmy-Agent`｜「上朝 · ShangChao-Agent」，已精读核心源码！）**：
  * **定位**：纯 Java 21 + Jackson 手写原生多智能体治理原型（**零黑盒 Agent 框架**，直接手写百炼 OpenAI 兼容 Chat Completions 协议适配 `BailianModelClient`）。
  * **核心工程亮点（专打小红书「AI 全栈」）**：
    1. **原生 Tool Calling 循环（`Agent.java` + `ToolRegistry`）**：多轮 `messages + tools` 解析与工具执行、工具异常转 `toolResult` 回传模型自纠错、`MAX_MODEL_ROUNDS = 12` 熔断上限、达上限不自动重跑有副作用工具（防重复调用！）、代码层物理隔离工具权限（无工具场景不发 `tools` 字段，不靠 Prompt 赌安全）与 API Key 脱敏；
    2. **多 Agent 并发编排（`CourtOrchestrator.java`）**：**Java 21 虚拟线程**（`newVirtualThreadPerTaskExecutor`）并行承接高延迟 LLM HTTP IO + **单协调线程 `BlockingQueue` 事件驱动串行提交状态**（天然无锁）+ **不可变会议快照与乐观版本号控制**（运行中合并新版本 `requestedVersion`，敏感退朝动作 `END_COURT` 强制校验 `snapshotVersion == session.version()` 过期重评）+ `MAX_AUTO_ACTIONS=12 / MAX_MODEL_CALLS=80` 双重熔断防 Agent 无限互聊烧 Token；
    3. **状态持久化边界**：普通朝会记录（`CourtRecordStore`）与正式决策圣旨（`EdictStore`）分离，采用临时文件原子替换 + 文件锁保存。

---

## 三、当前总进度雷达图（10 张核心卡）与下轮攻克清单

### ✅ 已吃透 / 已沉淀（8 张项目核心卡全满贯 + 小红书真实 JD 专属考点全清！）
* **项目一·校车预约 4 张卡（4/4 全部完成三层攻防！详见校车复盘第六节）**：
  * 卡 1（异步预约 6 站 12 题 + ZSet 10 行无矛盾立墓碑代码 + 幂等 Lua 原理 + 异常分类 + `cancel_token` 防重）
  * 卡 2（热点缓存 8 题 + Lua 封死 `GET→DEL` GC 临界窗口 + Redisson 看门狗/热 Key 多级缓存）
  * 卡 3（可靠提醒 8 题 + 7 行合体定时骨架 + `trigger_time` vs `lease_expire_time` + 两张表与严格三态）
  * 卡 4（班次停运 7 题 + 三方先抢父行锁防死锁 + 停运 `DEL`/取消 2 行 Lua 补偿幂等 + `afterCommit` 写库需 `REQUIRES_NEW`）
* **项目二·融合考核 4 张卡（4/4 全部完成三层攻防！详见融合考核复盘第六节）**：
  * 卡 5（邻接表两遍/单遍 `O(n)` 建树 + 模板预生 ID 映射深拷贝批量写 + 锁顶层 `evaluate_task` 行防跨层删爷增孙僵尸节点 + `afterCommit()` 判事务激活清缓存）
  * 卡 6（按钮 A 单条暂存三代演进含不存在行 Gap Lock 死锁 + 联合唯一索引；按钮 B 40% 配额用户级锁放事务外层 `try...finally` + 按 ID 排序防死锁 + 随机 UUID 页分裂）
  * 卡 7（两阶段 `BigDecimal` 3 坑 + 后序递归 + `CASE WHEN ... WHERE id IN` + `TransactionTemplate` 压缩事务 + DB IO 连接池配额 `core=max=8` 防假扩容 + `CompletableFuture` 故障隔离）
  * 卡 8（模板方法 + 策略模式 Spring 集合注入 + 单例无状态 & `final` 致 CGLIB `@Transactional` 失效 + `TableInfoHelper` 内存元数据白名单补齐主键防 `ORDER BY` 盲注）
* **小红书真实 JD 冲刺增量（2026-12-08 全部吃透！详见 [小红书-考前10分钟速览卡.md](小红书-考前10分钟速览卡.md)）**：
  * **真实 JD 定位 + 定制自我介绍 + 王炸题**：职位类型为后端开发（80% 交易/支付后端 + 20% 驾驭 AI 编程工具区分“可以跑通” vs “真的正确”）；
  * **底层统一总框架**：4 硬件（CPU/内存/网卡/磁盘）+ 1 核心矛盾（不干等慢 IO）串通线程池、连接池、`epoll`、Java 21 虚拟线程、QPS 量级常识、4 步级联雪崩与竞争 3 大内耗；
  * **MySQL 核心盲区全清**：聚簇/二级索引两棵树（回表 & 覆盖索引）、联合索引消 `ORDER BY`、`LIMIT 1000000,20` 子查询延迟关联原理（含大宽表小数据量加速）与游标分页、MVCC（`Undo Log` 版本链 + `ReadView`）、RC vs RR 区别、**RR 快照读+当前读混用致幻读破功**；
  * **Redis 高并发盲区全清**：5,000 万商品冷热分离 + String/Hash + TTL 防雪崩、10 万 QPS 热点 Key 发现（`--hotkeys`/监控/客户端滑窗京东 `hotkey`）与解决（Caffeine 多级缓存 + Key 分片）、为何不只用 Redis、跳表结构与退化 `O(n)`；
  * **手撕 LRU Cache**：双哨兵零 Bug 模板 + Q54 3 句话（HashMap `O(1)` 查、双向链表 `O(1)` 删前驱、`Node` 必存 `key` 同步删 Map）。
* **跨境电商 & 支付全景底图**（校车复盘 5.5 节）+ **Spring `@Transactional` 5 步底层模型**（校车复盘第七节）。

* **🔥 12-08 晚 ～ 12-09 上午增量突破（结合 GPT 模拟面 64 分暴露的短板全部精准补齐！详见 [小红书-考前10分钟速览卡.md](小红书-考前10分钟速览卡.md) 与两份项目复盘）**：
  * **8 张卡 6 处细节彻底扫清**：卡 1 完整预占 Lua 脚本（上查下写 + `DECR`/`SADD`/`ZADD` 含义）；卡 4 持久化补偿表 7 字段结构 + Canal 伪装从库听 Binlog 客观取舍；卡 6 联合唯一索引在本项目下 **`(item_id, user_id)` 即够用**、外层 `try...finally` 放锁 vs `afterCommit()` 删缓存代码对比；卡 7 分清内层 `TransactionTemplate` 独立短事务 vs `.exceptionally()` 异步异常兜底；卡 8 模板+策略扒掉黑话还原最朴素代码、`#{}` vs `${}` 在 `ORDER BY` 下的 JDBC `PreparedStatement` 预编译原理；
  * **JUC 四大核心块全面补平（解决模拟面最大 P0 软肋）**：
    1. **JMM + `volatile` 底层硬件**：CPU 核 L1/L2 + `Store Buffer` + MESI 协议，x86 写后插 `lock addl $0x0, (%rsp)` 刷写缓冲/使他核缓存行 `Invalid`/禁重排；**红线：`volatile` 只保可见性与有序性，绝不保原子性！**
    2. **`count++` + CAS + `synchronized` + AQS**：`count++` 读-改-写三步非原子 → `AtomicInteger`（`volatile` + `lock cmpxchg` CAS 自旋，高并发换 `LongAdder`，ABA 用版本号）；`synchronized` 对象头 64 位 `Mark Word` + 线程栈临时 `Lock Record` 备份原 `Mark Word` + 锁升级（JDK 15 默认废弃偏向锁）+ `ObjectMonitor` 4 字段；`AQS`（`ReentrantLock` 内部组合 `Sync extends AQS`，`volatile int state` 在**共享堆内存**非线程栈 + FIFO 双向队列 `LockSupport.park/unpark`，一通百通 `CountDownLatch`/`Semaphore`/`ReadWriteLock`）；
    3. **`ConcurrentHashMap`**：JDK 7 分段锁 → JDK 8 `CAS + synchronized` 锁单个桶头节点、`volatile` 无锁读、禁 `null` 键值；
    4. **`ThreadLocal` 源码级打通**：数据存在每条 `Thread` 自己的 `ThreadLocalMap threadLocals`（核心目的：消灭多线程竞争实现彻底无锁），`ThreadLocal` 只是入口与 key；`Entry extends WeakReference<ThreadLocal>`（`key` 弱引用、`value` 强引用）；叠加线程池线程不销毁 → `Thread → Map → Entry → value` 强引用链不断引发内存泄漏（及 `static final` 忘 `remove()` 致跨请求串号）→ 用完必在 `finally`/`afterCompletion` 调 `remove()`；
  * **Tomcat / Socket / NIO(`epoll`) / Java 21 虚拟线程全链路**：Tomcat 4 站流转（内核 Socket → Connector NIO/`epoll` 盯 8192 连接 → 200 工作线程池 → `DispatcherServlet`/拦截器/业务代码）；物理对比（1 空闲 Socket 仅几～十几 KB vs 1 OS 线程 ~1MB 栈）；BIO → NIO(`epoll`) → 虚拟线程（JVM 堆几 KB，遇 IO 自动 `unmount/mount` 释放 OS 载体线程，不建议池化复用、限流用 `Semaphore`，JDK 21 `synchronized` Pinning 坑；大厂现状：存量核心 JDK 8/17 线程池隔离+动态线程池+Sentinel，新 AI/高 IO 网关用虚拟线程或 Netty/Go）；
  * **GPT 模拟面 6 大硬口误/漏洞全校准**：
    1. **校车异步返回时机 + 请求级回滚**：入口返“排队受理中 + `requestId`”（非预约成功），轮询到 `SUCCESS` 才算成功；防同用户二次预约 ABA 误回滚 → `users:{scheduleId}` 从 Set 升为 **`Hash(field=userId, value=requestId)`**，回滚 Lua 比对 `HGET == requestId` 才 `HDEL + INCR`；
    2. **压测追问纯人话应答**：诚实承认只测了入口响应，补全链路思路（下单到落库总耗时与消化速度 + MySQL 是否仍卡顿 + 压完核对 0 超卖/0 漏单）；
    3. **缓存击穿无锁等待**：手写 `SET NX EX` 是 `sleep` 短休眠有限次重试（**绝不说“挂起”**），Redisson 才是 Pub/Sub + `Semaphore`；大厂常规读优先**单机合并查库**（`ConcurrentHashMap.putIfAbsent` + `CompletableFuture` 或 `Caffeine.get`）；
    4. **MySQL 锁与当前读纠偏**：**当前读直接读聚簇索引数据页最新已提交真实行 + 加锁，不是读 `undo log`！** 清晰区分表级意向锁 `IS/IX` vs 行级 4 兄弟（记录锁 / 间隙锁 / 临键锁 / 插入意向锁；核心分界：**只有 `SELECT ... FOR UPDATE` 查空行才加间隙锁致双事务插入意向锁死锁，正常 `INSERT` 不加间隙锁**）；补齐 `ON DUPLICATE KEY UPDATE` 自增 ID 跳号原理、MySQL 5.7 同唯一键 S→X 死锁边界及大厂“先 `UPDATE` 影响 0 行再 `INSERT` 撞唯一键补 `UPDATE`”写法；
    5. **跨境支付 4 独立入口 + 跨系统退款幂等协议**：`POST /order/create`（含 30min 延迟闹钟）→ `POST /pay/create` → `POST /pay/callback`（验签/核金额币种/条件更新 + 主动查单“推拉结合”）→ `order.close.queue`（已付直接 ACK，未付先主动查单+关单再放库存）；**跨系统退款防重必须靠商户侧全局唯一退款请求号 `out_refund_no`（幂等键）**，超时重试带同一个 `out_refund_no` 由第三方唯一约束兜底；分清**回调（对方推）** vs **主动查单/关单（我方拉）**；
    6. **AI 客服 Agent 工程底牌**：亮出 `lmy-Agent` 原生 Tool Calling + 轮次熔断经验；严格区分**只读工具（可有限重试） vs 写工具（Agent Runtime 绝不盲目自动重试 + 代码层物理隔离不传非授权工具 + 人工二次确认 Human-in-the-loop + `tool_call_id`/业务幂等键双层防重 + 服务端从登录态强注 `userId` 绝不信任模型传参）**。

* **🔥 12-09 下午小红书同部门两份真题面经查漏补缺（6 个单点全清！详见 [小红书-考前10分钟速览卡.md](小红书-考前10分钟速览卡.md) 四（C）与 [面试开场与通用话术.md](面试开场与通用话术.md) 第五节）**：
  1. **通用缓存淘汰 + Caffeine 诚实降维答法**：区分 FIFO/TTL/LRU（最后访问时间，怕冷数据冲刷）/LFU（访问次数，纯实现费内存 + 老热点赖着不走）→ Caffeine/Redis 工程共性 = **近似估算热度 + 定期衰减**（无需给每个 Key 存精确大计数器；不硬背 `W-TinyLFU`/`Count-Min Sketch` 生僻词，诚实划清未读源码边界）；
  2. **缓存 Key 设计 & 容量估算**：`业务:模块:标识`，仅长查询条件/含特殊字符时对动态段做 MD5 并留前缀；容量按 `单条大小 × 预计热 Key 数`，Redis 留 1.5～2 倍余量（控 ~70% 水位），Caffeine 占应用自身内存严格按条数封顶（不展开深层 JVM GC 细节）；
  3. **三大 MQ 对比 + RocketMQ 事务消息 + 分布式两板斧**：RabbitMQ（路由灵活/ACK 删/万级）vs RocketMQ（`CommitLog` 顺序写 + `ConsumeQueue` 轻索引 + Offset 游标回放/十万级/交易全家桶）vs Kafka（多分区顺序写+批量+零拷贝拉日志/百万级）；**RocketMQ 事务消息物理真相** = 防“先提交 DB 再发普通 MQ 两行间断电失忆”，与本地消息表本质相同都是**提前持久化留底**（Broker 偷换入 `HALF` 隐藏队列 + `OP` 追加销账 + 断电后回调同组任意存活机查库反查）；提炼**分布式统一骨架（分片抗扩展 + 副本抗可用 + 同步/异步复制权衡）**；
  4. **线程池 + `CountDownLatch` vs `CompletableFuture`**：从“堆中对象”底层打通——`CountDownLatch`（AQS `state` 倒计时 + 等待队列，必 `finally` 减计数 + 带超时）；`CompletableFuture`（`result` + 无锁 `stack` 回调链，天然返回值/异常隔离/事件接力，**`supplyAsync` 必传自定义线程池**防堵死 `ForkJoinPool.commonPool()`）；
  5. **单元化 & 跨机房写缓存（大白话概念防顺嘴问）**：按 `user_id`（或含用户基因的 `order_id`）打包独立“分店”放多机房，降跨城延迟/破容量上限/机房容灾；**纠正关键点：不是全公司仅 1 个主库，而是具体到同一用户同一时刻只在所属分店单点写**（全国多主分摊 + 异步备胎）；跨机房缓存不靠业务同步跨城写，走本机房闭环写库 + Binlog/MQ 异步通知异地本地失效；
  6. **两道高频软题 + 7-2-1 展示广度节奏**：**7 分答实 + 2 分多走半步（共性/演进）+ 1 分主动亮边界**；业务 vs 技术平台（扎根业务链路抠底层底座）；最大挑战（4 步讲清校车异步一致性闭环，不堆中间件、不断点）；保持积极沟通状态。
* **🔥 12-09 傍晚 GPT 第 2 场全真模拟面（64 → 73 分弱推荐）最终 5 处纠偏全部收口**：
  1. **Spring 事务绑定连接**：就是 **`ThreadLocal`** 绑 `Connection`，同线程多 Mapper 复用同一连接、切子线程为空故事务失效；
  2. **停运补偿与热点缓存彻底打通两类 Key**：区分只读展示 `detail`（`DEL` 不覆盖新值；`SET NX` 锁仅加在读重建、不挡写删缓存，靠短 TTL 兜底）vs 预占闸门 `stock`（窗口期靠 MySQL 条件更新 `status=1` 守底线；旧停运补偿重试前查 DB 最新 `status/version`，已恢复直接作废跳过防误删刚恢复库存）；
  3. **电商订单 & 退款补齐**：不漏下单预扣与关单条件更新释放库存；问第三方叫**主动查单**（绝不说成回调）；退款超时配**定时查单 + T+1 对账**；
  4. **AI 间接提示词注入防线**：不靠输入正则，服务端从登录态强注 `userId` + 退款走**人工二次确认卡片**；
  5. **表达 3 动作 + 反问避雷**：开口先给业务骨架再分 1-2-3；砍垫词换停顿；拗口英文说精准中文；正式一面绝不反问“对我整场的主观感受”。

### 🔥 考前最后收尾（周三晚 → 周四上午）
1. **周三晚间**：不再加新模拟面，用户自主复习算法题、早睡养精神；
2. **周四上午考前**：只看 [小红书-考前10分钟速览卡.md](小红书-考前10分钟速览卡.md) 10 分钟，稳稳上场！
