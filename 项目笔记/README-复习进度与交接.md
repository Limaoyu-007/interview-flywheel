# 面试复习进度与交接索引（下次新对话直读）

> **更新日期**：2026-12-06  
> **当前主攻目标**：**小红书【28届实习】AI全栈工程师 - 跨境电商&支付**（下周面试，兼顾毕马威后端开发实习）  
> **协作约定与已定型备战打法（下次新对话直接沿用！）**：
> 1. **全程以用户最新简历上的包装口径为准**（守住单体多模块、开发测试环境压测、原表未加 DB 同用户防重唯一索引等诚实边界，并用大厂演进方案补强）；
> 2. **`D:\mianshi\面试飞轮\后端笔记\` 与用户手写的单条笔记只读不改**；沉淀内容统一维护在下面 3 份复盘文档中；
> 3. **下次新对话直接读本索引 + 对应复盘文档即可，无需重扫 `BusBooking` / `Department` / `lmy-Agent` 源码！**
> 4. **已定型「三层攻防备战法」+ 互动偏好**：
>    * 每条亮点统一按 **「第 0 层五步主动控场（痛点→选型→落地→主动爆 2 坑+兜底→量化）→ 第 1 层顺链路项目拷打 → 第 2 层顺关键词八股延伸」** 梳理；
>    * 回答“具体怎么实现”时不背 Java 代码，只讲 **「表/Key 约束 + 核心 SQL/命令 + 两种先后时序」**；
>    * 用户喜欢**主动发问推动**，且看**具体表字段、Redis Key 实物示例、极简伪代码骨架**吸收最快，讲解力求具象无黑盒。

---

## 一、核心复习三件套（所有细节与代码骨架均已沉淀）

1. **开场、自我介绍、项目总述与反问**：[面试开场与通用话术.md](面试开场与通用话术.md)
2. **项目一（校车预约｜4 条亮点完整三层攻防战书 + Redis 全景 + 跨境电商支付 5 大模块 + Spring 事务 5 步模型）**：[校车预约系统-面试深挖与八股复盘.md](校车预约/校车预约系统-面试深挖与八股复盘.md)
3. **项目二（融合考核｜第 5～8 条 + 树存储/数据库全景 + 按钮 A/B 锁粒度终极拆解 + UUID 主键八股 + 线程池容量推导 + 设计模式）**：[部门融合考核平台-面试深挖与八股复盘.md](融合考核/部门融合考核平台-面试深挖与八股复盘.md)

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

### ✅ 已吃透 / 已沉淀（模拟面单日从 54.4 飙升至 72，校车 4 卡全满贯！）
* **项目一·校车预约 4 张卡（4/4 全部完成三层攻防！详见校车复盘第六节）**：
  * 卡 1（异步预约 6 站 12 题 + ZSet 10 行无矛盾立墓碑代码 + 幂等 Lua 原理 + 异常分类 + `cancel_token` 防重）
  * 卡 2（热点缓存 8 题 + Lua 封死 `GET→DEL` GC 临界窗口 + Redisson 看门狗/热 Key 多级缓存）
  * 卡 3（可靠提醒 8 题 + 7 行合体定时骨架 + `trigger_time` vs `lease_expire_time` + 两张表与严格三态）
  * 卡 4（班次停运 7 题 + 三方先抢父行锁防死锁 + 停运 `DEL`/取消 2 行 Lua 补偿幂等 + `afterCommit` 写库需 `REQUIRES_NEW`）
* **项目二·融合考核最硬骨头（卡 6｜录分与批量提交定稿，详见融合考核复盘第六节）**：
  * 拆清「按钮 A 单条暂存（三代演进含 `FOR UPDATE` 查不存在行间隙锁+插入意向锁死锁、`(task_id, item_id, user_id)` 区别于 UUID 主键）」vs「按钮 B 批量提交（40% 配额用户级锁放外层 `try...finally` 绝不放 `afterCommit` + 按 ID 排序防死锁）」
  * 吃透 InnoDB 聚簇索引、随机 UUID 页分裂与二级索引膨胀八股
* **跨境电商 & 支付全景底图**（详见校车复盘 5.5 节）+ **Spring `@Transactional` 5 步底层模型**（详见校车复盘第七节）。

### 🔥 下次新对话优先攻克（按最高 ROI 排序，直击小红书面试！）
1. **P0｜小红书「AI 全栈」专属王牌（卡 9）**：
   * 改写**小红书版自我介绍**（彻底替换掉“只用 coding AI 写前端”，亮出真实手写的 `lmy-Agent` Java 21 多 Agent 与 Tool Calling 实践！）；
   * 速通 AI 全栈高频题：Tool Calling / Function Calling 底层协议、RAG 检索增强全流程、**AI 流式输出 SSE vs WebSocket（前后端代码骨架）**、跨境支付/电商场景下 Agent 调用高敏工具的幂等与安全护栏。
2. **P0｜MySQL MVCC（`ReadView`）+ 三大日志（Redo / Undo / Binlog + 两阶段提交）15 分钟速通**（唯一剩余 P0 八股空缺！）。
3. **P0｜按「三层攻防格式」快速补齐融合考核剩余 3 张卡**：
   * 卡 5（多级指标树邻接表 $O(n)$ + `FOR UPDATE` + `afterCommit` 清缓存）
   * 卡 7（两阶段算分 `BigDecimal` + `CASE WHEN` + DB IO 线程池与按任务书隔离事务）
   * 卡 8（模板方法 + 策略模式 + MyBatis-Plus 元数据白名单防注入）
4. **P1｜融合考核 + AI 全栈综合压力模拟面试 + 算法 Hot 100 手感保持**。
