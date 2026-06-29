# 项目面试拷打 - 第二轮

> 格式：题目 → 满分答案 → 追问链（含追问的满分答案）。用于复习，不记录当时的作答过程。

---

## Q1：多租户/多仓数据隔离

### 问题

你们是 3PL，一个仓服务多个客户。

1. 一个查询库存的请求进来，系统怎么知道该返回**哪个客户/哪个仓**的数据？isolationId 从哪来、怎么传递、怎么自动加到 SQL 的 WHERE 条件里？
2. `@InventoryIsolation` 注解背后是什么机制？（和 MyBatis-Plus 某个特性有关）
3. 如果开发忘了加注解，会不会 A 客户查到 B 客户库存？怎么从机制上防止？

### 满分答案

**注解层次结构（代码实际）：**

```
@InventoryIsolation          ← 加在 Entity 上（如 InventoryLock、DocInventory）
    ↓ 元注解
@Isolation(fields = {"X-Inventory-Isolation-ID"})   ← xms-starter 通用注解
```

**完整执行链路：**

```
HTTP 请求进来
    → Filter/Interceptor 读 Header: X-Inventory-Isolation-ID
      同时从 JWT Token 读 facilityId、tenantId、applicationCode
    → 全部写入 IsolationHolder（ThreadLocal）

任意 SQL 执行（MP Lambda 或 XML Mapper）
    → TenantLineInnerInterceptor 拦截
    → CustomTenantLineHandler.ignoreTable(tableName)
        → 扫描 TableInfoHelper，找 Entity 类是否有 @Isolation（直接或元注解）
        → 没有 → ignoreTable=true → SQL 不改，直接放行
        → 有   → 调 getTenantId(tableName)
                    → InventoryTenantFieldProvider.getTenantIdField("X-Inventory-Isolation-ID")
                    → 读 IsolationHolder 里的 facilityId + applicationCode
                    → 特殊映射：cyclecount/client-portal/wcs/item-wms → 统一归 "wms"
                    → 拼出 "FACILITY_001_WMS"
    → JSqlParser 改写 SQL，注入 WHERE tenant_id = 'FACILITY_001_WMS'
```

**MP 扩展点对比：**

| | MP 原生 TenantLineHandler | 项目的 CustomTenantLineHandler |
|---|---|---|
| tenant 列 | 全库统一 | 默认 `tenant_id` |
| tenant 值 | 全局一个 | 按 `@Isolation.fields` + `TenantFieldProvider` 策略，**每表可不同** |
| 哪些表隔离 | 配白名单/黑名单 | **反射扫描 Entity 注解**，有才隔离 |
| 多隔离字段 | 不支持 | `fields={"A","B"}` 多字段拼接 |

**XML SQL 有没有保护？**

- **有**。拦截发生在 SQL 字符串层面（JSqlParser），不管是 MP Lambda 还是 XML `<select>`，只要走 MyBatis 执行链都受保护
- **没保护的盲点**：
  1. `JdbcTemplate` 直接 JDBC，绕过 MyBatis 插件链
  2. Entity 忘加注解 → `ignoreTable=true` → **静默放行，不报错不隔离**

### 追问链

**Q：TenantLineHandler 和自定义 InnerInterceptor 有什么区别？你们用的哪种？**

> 用的是自定义 `CustomTenantLineHandler`，核心差异在于支持"注解驱动按表差异化隔离"和多字段拼接 tenant key，而不是全库一刀切。

**Q：native XML `<select>` 会绕过 @InventoryIsolation 吗？**

> 不会。`TenantLineInnerInterceptor` 在 SQL 字符串层面改写，XML Mapper 查询同样走 MyBatis 插件链，JSqlParser 会注入条件。真正的盲点是 `JdbcTemplate` 或 Entity 忘加注解。

### 一句话关键词（面试表达）

> "基于 MyBatis-Plus `TenantLineInnerInterceptor` 封装了多维度隔离框架，通过自定义 `TenantLineHandler` + 元注解 + `TenantFieldProvider` 策略模式，实现注解驱动、按表差异化的租户隔离；SQL 重写在 MyBatis 执行链层面，XML 查询同样受保护；盲点是 Entity 漏加注解时静默放行。"

---

---

## Q2：FEFO 先进先出到期策略

### 问题

你们仓库有冷链/食品类客户，要优先出快到期的货（FEFO）。

1. 系统怎么知道哪批货先到期？picking 时怎么保证优先拣先到期的 LP？
2. `shipAllowDays` 是什么概念？承诺库存时排除"快到期"的货，会不会导致这批货永远卖不出去？
3. 同一 SKU 有两个 LP，一个今天到期、一个下周到期，系统能保证拣到期近的那个吗？

### 满分答案

**一、状态刷新：定时任务（`RefreshMfgDateSchedulerJobService`，XxlJob 调度）**

遍历每个客户、每个仓的可用库存：

```
扫描 GOOD/NEAR_EXPIRY 状态库存
├── now > expirationDate              → 自动创建 Adjustment（approveNow=true）→ 转 EXPIRED
└── daysUntilExpiration < shipAllowDays → 自动创建 Adjustment → 转 NEAR_EXPIRY
```

关键：不直接 UPDATE 字段，走 **Adjustment 审批流**（approveNow=true 自动通过），`inventory_activity` 有完整审计链路。

**二、`shipAllowDays` 是什么**

客户/SKU 级别配置：**"距到期不足 N 天的货不允许出给该客户"**（零售商要求收货时剩余保质期不少于 X 天）。

`filterInventoriesByShipAllowDays()` 逻辑：
- 只过滤 **OPEN** 状态库存（已占用的不动）
- `expirationDate - now >= shipAllowDays` → 保留，可承诺
- `expirationDate - now < shipAllowDays` → 过滤掉，不纳入承诺

**会不会永远卖不出去？** 不会：
- 定时任务刷成 NEAR_EXPIRY 后，若客户配了 `holdInventoryForGoodsTypes`，进 ONHOLD → 人工处理
- 可手动 Adjustment 调货类型，或做促销降价处理

**三、拣货时的 FEFO 双层保证**

**① 排序推荐（软约束）**
系统生成拣货建议时，若 item 的 `shippingRule = FEFO`，调用 `sortInventoriesByExpirationDate()`，按 `expirationDate ASC` 排序，优先推荐最早到期的 LP。

**② 扫码提交时校验（硬约束）**
工人扫 LP 提交后，`validateShippingRule()` 二次验证：

```
1. 取建议库位所有 OPEN 库存中最早到期日 = earliestAvailable
2. 取工人实际扫的库存到期日 = actualPicked
3. 若 actualPicked > earliestAvailable + 时间窗口容差 → 抛异常，拒绝提交
```

时间窗口容差支持两级：
- **SKU 级**：`item.shippingRuleTimeWindow`（天）
- **客户级**：`OutboundSetting.TimeWindowEnum`（DAILY/WEEKLY/MONTHLY）

容差的意义：同批次的货可以混拣，不强制要求精确到同一天，但跨批次跳着拣会被拦截。

### 追问链

**Q：为什么转 goodsType 要走 Adjustment 审批流，而不是直接 UPDATE？**

> Adjustment 流程会写 `inventory_activity` 审计记录，客户可以在系统里看到"哪批货什么时间被判定为临期/过期"，便于账期核对和品质追溯。直接 UPDATE 字段不留审计链路，出现争议无法举证。

### 一句话关键词（面试表达）

> "FEFO 分两层：定时任务负责把临期货的 goodsType 转 NEAR_EXPIRY/EXPIRED（走 Adjustment 留审计），拣货层面先排序推荐，再在工人扫码提交时校验实际到期日不能晚于系统建议库存最早到期日 + 时间窗口容差，两层缺一不可。"

---

---

## Q3：统一任务模型设计

### 问题（来自简历）

> "将 Pick、Pack、Stage、Load、PutAway、Replenishment、Cycle Count、Internal Transfer、Transload 等现场作业抽象为统一任务模型，通过任务状态、步骤推进、异常记录和历史追踪保障作业流转一致性。"

1. 抽象成"统一模型"，核心共同点是什么？共享哪些字段？
2. 不同任务类型状态流转差异怎么处理？一张表加 type 字段还是每种任务独立表？
3. "步骤推进"是什么设计？步骤和任务、原子动作是什么关系？数据库怎么建？

### 满分答案

**三层结构（代码实际）：**

```
Task（任务，event_pick_task / event_load_task 等各自独立表）
  └── TaskStep[]（步骤，event_task_step，taskId FK）
        └── TaskAction[]（原子动作，event_task_action，wmsTaskId FK）
```

**Task 基类共同字段：**

| 字段 | 含义 |
|---|---|
| `id` | 任务唯一 ID（带前缀 TASK-xxx） |
| `customerId` | 归属客户 |
| `status` | TaskStatus 枚举 |
| `assigneeUserId` | 当前执行人 |
| `priority` | HIGH/MIDDLE/LOW |
| `startTime / endTime` | 执行时间 |
| `taskSteps` | List\<TaskStep\> |

状态机统一：`NEW → IN_PROGRESS → CLOSED / FORCE_CLOSED / CANCELLED / EXCEPTION / NEEDS_APPROVAL`。关闭前校验（所有 step 完成才能 close）写在基类 `validateAllStepCompleted()` 里，子类复用。

**为什么用独立表而不是单表加 type：**

| | 单表 + type 字段 | 独立表（项目做法） |
|---|---|---|
| 优点 | 查询简单 | 字段干净，无大量 NULL，索引精准 |
| 缺点 | 字段爆炸、大量 NULL 列 | 跨类型统计需 UNION |
| 适合 | 字段高度相同的任务 | **差异字段多**（PickTask 有 pickMethod/shippingRule，LoadTask 有 forkliftId） |

**三层关系：**
- **Task**：整个作业单元
- **TaskStep**：有序步骤，`stepType`（枚举）+ `stepSequence` 控制顺序，状态独立（NEW/IN_PROGRESS/CLOSED/FORCE_CLOSED/CANCELLED/EXCEPTION）
- **TaskAction**：每步里的原子操作，一条 = 一次物理移动（从哪库位、哪个 LP、拣多少），`event_task_action` 通过 `wmsTaskId + wmsTaskType` 关联父任务

**类型差异处理：** 不在数据层，在各自的 ApplicationService 里封装（Pick 关闭前校验库存已移动，PutAway 关闭前校验货已到位）。

### 「你平时负责哪块、遇到什么难点」— 参考答案

> "我主要负责库存链路和任务编排。任务这边最麻烦的是**状态并发**——两人同时扫同一个 TaskAction 提交会重复扣库存，用幂等 key + 分布式锁解决：Action 提交前 `tryLock(actionId)`，失败直接返回，成功后再检查 Action 是否已 CLOSED 防止重复处理。另一个坑是 forceClose 场景——现场异常强制关单后库存状态要人工核对，我们有专门的 exception recovery 流程，走 Adjustment 补单。"

### 一句话关键词（面试表达）

> "统一任务模型分三层：Task 基类抽象通用状态机，各任务类型独立建表继承基类避免字段污染，TaskStep 控制步骤顺序，TaskAction 是每步里的原子操作；类型差异封装在各自 ApplicationService 里，不污染数据层。"

---

---

## Q4：线上排查经历（非简历直接写，面试必问）

### 问题类型

> "给我讲一个你印象最深的线上 Bug，怎么发现、怎么排查、根因是什么、怎么修的、怎么验证的？"

### 满分答案（Caffeine 多节点脏读导致库存承诺超卖）

**发现：**
客户反馈库存承诺出现超卖——系统返回 COMMITTED 但实际可用库存不够。自己复现时发现同一接口重试结果不稳定，有时 COMMITTED 有时 PARTIAL_COMMITTED，表现随机。

**排查（有层次）：**
1. SkyWalking 链路追踪：同一 customerId 的承诺请求落到了不同 Pod
2. 对比两 Pod 日志：算出来的 `shipAllowDays` 不一样——Pod A 是旧值 7，Pod B 是新值 14
3. 查数据库变更记录：确认当天下午 3 点客户把 `shipAllowDays` 从 7 改成了 14
4. 根因定位：Pod A 在 2:58 刷新了 Caffeine 缓存（读到旧值），TTL 5 分钟，要到 3:03 才失效；Pod B 在 3:01 第一次读，直接读到新值。两 Pod 对同一批临期货的"可承诺范围"判断不同，Pod A 多承诺了 Pod B 会排除的那批货。

**根因（一句话）：**
Caffeine 是 JVM 内缓存，每节点独立持有，配置变更只更新数据库，未通知各节点主动失效，多节点部署下不同 Pod 读到不同时间点的配置，计算结果不一致。

**修复：**
- 短期：关键配置字段（影响库存计算的，如 `shipAllowDays`）Caffeine TTL 从 5 分钟降到 30 秒
- 长期：配置变更时通过 Redis Pub/Sub 广播失效消息，各节点收到后主动 `cache.invalidate(key)`，秒级一致，不依赖 TTL 自然过期

**验证：**
STAGE 多实例模拟配置变更后立即发起承诺请求，确认所有节点读到一致值。上线后监控两天无复现。

### 追问链

**Q：为什么不全用 Redis 缓存，就没有多节点不一致了？**

> Redis 集中式、一致性好，但每次读有网络 RTT（几毫秒）；客户配置是高频读（每次承诺、每次拣货都要读），压力大时有延迟。方案是：**Caffeine 一级缓存降延迟 + Redis Pub/Sub 失效广播保一致性**，两者配合，不是非此即彼。

**Q：Redis Pub/Sub 消息丢了怎么办？**

> Caffeine 保留兜底 TTL（30 秒）。即使消息丢了，最多 30 秒后本地缓存自然失效。对客户配置类数据，30 秒不一致窗口业务上可接受。

**Q：SkyWalking 怎么帮你定位 Pod 差异？**

> 每条 trace 里有 host/pod 信息，从两条结果不同的请求 trace 里看到它们落在不同服务实例，再去对应 Pod 日志查同时间点缓存命中情况，才发现读到的值不同。没有链路追踪，这类多节点问题很难定位。

---

---

## Q4-补充：线上排查故事库（面试官必问，按需选一个讲）

> 除了 Q4 的 Caffeine 脏读，以下三个也是基于项目真实代码的可用故事。

---

### 故事二：任务重复执行（OrderPlan 定时调度重复生成 Pick Task）

**发现**：同一批 orderIds 生成了两条拣货任务，数量翻倍。

**排查**：
1. `OrderPlanSchedulerService.scheduleStart()` 执行前把 `isRunning=true`，逻辑上防重入
2. 多实例部署下，两 Pod 几乎同时查到 `isRunning=false`，都通过了"可执行"判断
3. 两个 Pod 几乎同时 `scheduleStart()`，各自继续执行，各生成一套 Pick Task

**根因**：`isRunning` 的 read-then-write 不是原子操作，多实例下存在 TOCTOU 竞态。

**修复**：
- 短期：`scheduleStart()` 的 UPDATE 加 `WHERE isRunning = false`，利用 DB 行锁保证原子性，UPDATE 影响行数为 0 的直接退出
- 长期：执行入口加 Redisson 分布式锁，`tryLock(schedulerId, waitTime=0)`，拿不到锁直接跳过

**验证**：STAGE 双实例同时触发，确认只有一个执行成功。

---

### 故事三：慢 SQL（event_task_action 全表扫）

**发现**：拣货 App"我的任务"列表 P99 从 200ms 飙升到 5-8s，Prometheus + SkyWalking 告警。

**排查**：
1. SkyWalking 定位慢在 `event_task_action` 查询
2. `EXPLAIN` 显示 `type=ALL`，全表扫；查询条件 `isolationId + status + assigneeUserId` 均无索引
3. 表已有 200 万行，早期数据量小时未暴露，随数据增长才触发

**根因**：高频查询字段无索引，数据量到百万级后从量变到质变（WISE2018-32232）。

**修复**：新增 `idx_tenant_isolation_id(isolationId)`、`idx_status(status)`、`idx_order_id(orderId)`、`idx_from_location_id(fromLocationId)` 等索引；高频联合查询场景评估是否需要联合索引。

**验证**：`EXPLAIN` 变成 `type=ref`，接口响应回落到 50ms 以内。

---

### 故事四：接口超时（Feign 调用 WCS 雪崩）

**发现**：装车提交偶发卡死 30 秒，报 `feign.RetryableException: Read timed out`，仓库工人重复操作。

**排查**：
1. WCS Feign 配置：`readTimeout=30000`（30 秒）
2. WCS 当时线程池打满（ASRS 大批量入库指令排队），响应超时
3. 我们的 Feign 同步阻塞，30 秒内线程挂着等待，高并发下 Tomcat 线程池也被耗尽

**根因**：外部系统慢通过同步 Feign 调用把线程占用传导给自己，雪崩放大。

**修复**：
- 加 Resilience4j 熔断（项目已引入 `resilience4j-feign`），连续失败超阈值后快速失败
- WCS 下发指令改异步：先写 MQ 立即返回给 App，WCS 从 MQ 消费后再执行
- WCS 指令加幂等 key（taskActionId），防止重复下发重复执行

**验证**：STAGE 模拟 WCS 慢响应，确认 5 次连续失败后熔断触发，后续请求快速失败而非等待 30 秒。

---

### 追问：你们超时之后用户重复操作，那不就重复装车了？怎么保证幂等？

> 装车操作本身有状态校验——TaskAction 状态为 CLOSED 后拒绝重复提交，同时 WCS 指令用 taskActionId 做幂等 key，重复消费只执行一次。所以即使用户重复点击，系统只会处理一次。

---

---

## Q5：UOM 换算

### 问题（来自简历）

> "结合订单过滤、客户配置、库存锁定、库位规则、UOM 换算和拣选策略，支撑 Order Plan 和 Pick Task 自动生成。"

1. WMS 里 UOM 换算发生在哪个环节，解决什么问题？
2. 换算关系存在哪？是写死代码里还是可配置？
3. 订单下的 EA（件），库里只有 CS（箱），系统怎么处理？Pick Task 按什么单位拣？

### 满分答案

**核心矛盾**：订单下单单位 ≠ 库里存货单位（订单要 10 CS，库里存的是 72 EA）。

**换算发生的两个关键点**：
- 库存承诺时：计算可用库存是否满足订单需求
- Pick Task 生成时：告诉工人拣多少单位

**换算系数存储方式：编码进 `uomId` 字符串**（配置在 Item Master，不写死代码）：

```
"CS6"   → 1箱 = 6 EA
"CS6.0" → 同上
"PLT48" → 1托盘 = 48 EA
"EA"    → 件（基础单位，系数=1）
```

`UomUtil.extractBaseQty("CS6.0")` 用正则解析出 `6.0`，即换算系数，无需查表。

**系统内部统一用 baseQty（EA件数）计算**：

```
库存：qty=12, uomId="CS6", baseQty=72 EA
订单：qty=60, uomId="EA",  baseQty=60 EA
可用判断：72 >= 60 ✅

Pick Task 显示：UomUtil.calculateTotalQty(60, "CS6") = 60/6 = 10 CS
```

**`requireWholeUom`（不拆箱约束）**：

订单下的是 CS 时，不能拆箱，用 `roundDownToWholeUom()` 向下取整到整箱数：
```java
// baseQty=7, uomId="CS6" → 1整箱=6 EA，返回 6（不够2箱）
// baseQty=5, uomId="CS6" → 连1箱都不够，返回 0
```

**Dual UOM（双单位）**：库存记录有 `qty/uomId` + `qty2/uomId2` 两套字段，支持同时追踪件数和重量（如 `10 CS` + `25.5 KG`），承诺时两个维度都校验。

### 追问链

**Q：uomId 把系数编码进字符串，有什么坑？**

> 规格变更时（如一箱从6件改成12件），历史库存是 `CS6`，新入库是 `CS12`，同一 SKU 混存两种 uomId，查询和计算需要额外处理。所以 MDM 侧 UOM 配置很少允许直接修改，必须新建 UOM。

### 一句话关键词（面试表达）

> "系统内部统一用 baseQty（EA）做库存比较，uomId 字符串本身编码换算系数（CS6=1箱6件），`requireWholeUom` 保证不拆整包，Dual UOM 支持同时追踪件数和重量两个维度。"

---

---

## Q6：Koa BFF 聚合接口设计

### 问题（来自简历）

> "参与 Koa BFF 聚合接口设计，将部分作业页面多接口调用收敛为聚合查询，统一处理分页结构、字段适配和异常返回，减少前端重复请求和数据拼装逻辑。"

1. 整个项目是 Java 体系，为什么 BFF 用 Koa（Node.js）？
2. 下游某个接口超时或报错，整个 BFF 接口怎么处理？
3. 如何统一处理分页结构和异常返回？

### 满分答案

**1. 为什么用 Koa**

核心理由 = **职责归属 + 技术适配**：

> "UI 聚合逻辑（哪些字段给 App、怎么组合数据）属于视图层的事，前端工程师比后端更清楚需求。用 Koa 让前端团队自己维护 BFF，不用每次改字段都排后端需求队列。技术上，Koa 的 async I/O 模型天然适合 fan-out 场景——用 `Promise.all` 并发调 3 个下游接口，比串行快；Java 做同样的事要用 CompletableFuture，相对繁琐。"

**2. 下游报错的处理：强依赖 vs 弱依赖**

- **强依赖**（主流程数据，如库存信息）：任一下游失败 → 整个接口 reject，前端展示错误
- **弱依赖**（辅助数据，如扩展字段）：下游失败 → 降级返回空/默认值，主流程不受影响

实现：用 `Promise.allSettled`（等所有请求完成，不管成功失败，再按 `status` 决定是否降级），而非 `Promise.all`（一个 reject 全部中断，不适合弱依赖）。

**3. 统一分页和异常格式**

下游各接口字段名可能不同（`records` / `list` / `items`），BFF 适配层标准化：

```javascript
function normalizePageResponse(res) {
  const data = res.data;
  return {
    list: data.records ?? data.list ?? data.items ?? [],
    total: data.total ?? 0,
    page: data.current ?? 1,
    pageSize: data.size ?? 20,
  };
}
```

全局错误中间件统一异常格式，不把下游原始错误透传给前端：
```javascript
app.use(async (ctx, next) => {
  try { await next(); }
  catch (err) {
    ctx.status = err.status ?? 500;
    ctx.body = { code: err.code ?? 'INTERNAL_ERROR', message: err.message };
  }
});
```

好处：下游接口改字段名，只改 BFF 适配函数，前端代码不动。

### 一句话关键词（面试表达）

> "选 Koa 的核心理由是 UI 聚合逻辑属于前端域，让前端自己维护 BFF；async I/O 天然适合 fan-out 并发；下游报错区分强弱依赖，用 `Promise.allSettled` 实现部分降级；统一分页和异常格式由 BFF 适配层抹平，下游变更只改一处。"

---

---

## Q7：AI Agent 工作台

### 问题（来自简历）

> "近期参与企业内部 AI Agent 工作台建设，具备 Agent Runtime、工具调用、状态持久化、多模型 Provider 接入等 AI 工程化实践经验。"

1. Agent Runtime 是什么？自己实现的还是用框架？负责做什么？
2. SQL Guard 是什么场景，怎么实现的？
3. 状态持久化——Agent 中途挂了怎么恢复？状态存在哪？

### 满分答案

**1. Agent Runtime：严格状态机**

Runtime 是 Agent 的控制中枢，本质是一个**事件驱动状态机**，驱动 Agent 走完完整生命周期：

```
idle → analyzing（理解目标）
     → planning（生成执行计划，有 planVersion 版本号）
     → admitting（准入校验：工具权限、安全策略）
         ↓ blocked → repairing
     → executing（执行，有 executionRound 轮次计数）
     → verifying（验证结果）
         ↓ failed → repairing → retry / partial_replan / full_replan
     → finished / failed / aborted
```

追踪指标：`planVersion`、`executionRound`、`repairCount`（防无限修复循环）、`blockedAttempts`。

> "Runtime 管三件事：驱动生命周期；在 admitting 阶段做准入校验；处理异常修复——根据错误类型决定 retry、局部 replan 还是完整重规划。"

**2. SQL Guard：四层 AST 校验**

基于 `node-sql-parser` 做 AST 解析，不是关键词过滤：

| 校验层 | 规则 |
|---|---|
| 语句类型 | 只允许 SELECT，INSERT/UPDATE/DELETE/DDL 全拒绝 |
| 语句数量 | 禁止多语句（防 SQL 注入拼接） |
| 自动 LIMIT | 无 LIMIT 自动注入 LIMIT 50（防全表扫描把数据全吐给 LLM） |
| 表名白名单 | 引用了未授权表 → 拒绝 |
| 列名 schema | session 启动时查并缓存表结构，列名不存在 → 拒绝（防 AI 幻觉字段名） |

> "核心是 AST 解析而不是关键词匹配，绕不过去。"

**3. 状态持久化：两层设计**

- **运行时状态（内存）**：`ThreadRunStateStore`（Map），存 turnId/status/AbortController，进程重启丢失
- **业务状态（持久化）**：`saveDeterministicCheckpoint()` 在关键节点写入 DB

| 持久化内容 | 作用 |
|---|---|
| `turn_summary` | Turn 目标摘要，恢复时重建 prompt |
| `turn_continuation` | 已完成步骤、上下文 |
| `turn_plan` | completed/pending 步骤列表 |
| `evidence_digest` | 执行过程收集的证据摘要 |

**恢复**：读 `getContinuationByTurnId()`，用 `buildSyntheticContinueInput()` 重建压缩上下文，直接告诉 LLM "你已完成哪些步骤、下一步是什么"，从断点继续，不重放整个历史。

> "状态分两层：运行时状态存内存易失；业务状态通过 checkpoint 持久化到 DB。恢复时不重放历史，而是用摘要压缩上下文让 LLM 从断点继续。"

---

---

## Q8：多模型 Provider 接入

### 问题（来自简历）

> "具备多模型 Provider 接入等 AI 工程化实践经验。"

不同模型 API 格式不一样，怎么做到统一切换的？某个 Provider 限流或挂了怎么处理？

### 满分答案

**统一抽象：Vercel AI SDK**

用 Vercel AI SDK（`ai` 包）的 `LanguageModel` 统一接口，业务代码只调 `streamText(model, messages)`，不关心底层 Provider：

接入了四种：
- `@ai-sdk/anthropic` → Claude
- `@ai-sdk/openai` → GPT / o 系列
- `@ai-sdk/moonshotai` → Kimi
- `@ai-sdk/openai-compatible` → DeepSeek 或任意私有模型（兼容 OpenAI 格式即可，通用兜底）

**Provider 配置动态化**

Provider 的 apiKey、baseUrl、默认模型存 DB，Admin 面板配置，API Key 加密存储。`getProviderMap()` 用 fingerprint（id+baseUrl+isEnabled+updatedAt 拼接）做缓存，Admin 更新后调 `invalidateModelCache()` 主动清缓存，改配置立即生效不用重部署。

**按 UseCase 路由模型**

```typescript
type ModelUseCase = 'default' | 'title' | 'summary' | 'classification'
// 生成标题用小模型，核心推理用旗舰模型，分类用专用模型
```

**Thinking Budget 差异处理（真正复杂的地方）**

| Provider | Thinking 方式 | maxOutputTokens |
|---|---|---|
| Anthropic / MoonshotAI | Thinking 从 output budget 里扣 | `thinkingBudget + outputCeiling` |
| OpenAI o 系列 | Reasoning 独立计算 | 只需 `outputCeiling` |
| OpenAI-Compatible | 未知，保守处理（共享） | `thinkingBudget + outputCeiling` |

不处理这个差异会导致 token 超限或推理截断。

**限流/挂了怎么办（诚实答法）**

当前无 Provider 级自动 failover——挂了直接报错给用户。现有容错是 Admin 可以 `isEnabled=false` 禁用某 Provider，`resolveDefaultModel` 会跳过禁用的选下一个可用的。完整 failover 需要 Provider 优先级列表 + 主 Provider 失败时自动降级到备用。

### 一句话关键词（面试表达）

> "用 Vercel AI SDK 做统一抽象，四种 Provider 实现同一 LanguageModel 接口，业务层无感知；配置存 DB 动态读取，fingerprint 缓存 + 主动失效，改配置不用重部署；不同 Provider 的 Thinking Token 计费差异通过 outputProfile 分别处理。"

---

---

## Q9：订单调度与波次拣选

### 问题（来自简历）

> "参与订单调度与出库计划相关模块开发，结合订单过滤、客户配置、库存锁定、库位规则、UOM 换算和拣选策略，支撑 Order Plan 和 Pick Task 自动生成。"

1. 为什么要批量波次调度而不是一单一单生成 Pick Task？
2. Order Plan 和 Pick Task 是什么关系？从订单到工人开拣经过哪些步骤？
3. 系统会过滤掉哪些订单？依据是什么？

### 满分答案

**1. 为什么要波次**

效率问题：50 个订单要拣同一 SKU，逐单生成 Pick Task 工人要跑 50 次同一库位；攒成波次合并，一次拣够，路径最短。额外好处：批量 inventory commitment 原子性更强，同一 dock/车次订单一起拣装车效率高。

**2. 完整链路**

```
OrderDispatchSetting（预配置规则）
  → filterOrderBySetting()        按 CustomerOrderFilter 规则捞 Order
  → filterOrderByExistOrderPlan() 去掉已在进行中 OrderPlan 里的订单（防重复）
  → commitAllOrders()             批量库存 commitment（失败单按配置剔除或整批报错）
  → filterOrderBySecondaryOrderFilters()  承诺后二次过滤（ApplyTiming=AFTER_COMMITTED）
  → doOrderPlan()                 创建 OrderPlan（逻辑波次，绑定这批 Order）
  → doCreatePickStrategy()        计算拣货策略（从哪些 VLG/库位拣、什么顺序）
  → releaseOrderPlan()
  → doCreatePickTask()            生成 PickTask + PickItemLine（工人实际执行的）
  → createReplenishmentTaskIfNeed() 拣货位库存不足时触发补货任务
```

- **OrderPlan** = 波次逻辑计划，"要拣什么"，一对多关联 Order
- **PickTask** = 工人任务，一个 OrderPlan 可按区域/VLG 拆成多个 PickTask

**3. 两阶段过滤**

| 阶段 | 过滤逻辑 |
|---|---|
| 承诺前 | `OrderFilter` 规则（订单状态、客户、日期、VLG 等），已在进行中 OrderPlan 的直接排除 |
| 承诺后 | `ApplyTiming=AFTER_COMMITTED` 的二次规则，库存承诺失败的单按配置剔除或整批报错 |

结果分三类：`successOrderPlans`（成功）/ `failInventoryCommitOrderIds`（库存锁定失败）/ `exceptionOrderIds`（进了调度但未进 Plan 的，被过滤/剔除）。

### 一句话关键词（面试表达）

> "波次调度核心是批量合并同 SKU 需求减少行走路径。流程：OrderFilter 捞单 → 去重 → 批量 commitment → 二次过滤 → 生成 OrderPlan → 拣货策略 → 生成 PickTask；过滤分承诺前和承诺后两阶段，承诺失败的单根据配置决定剔除还是整批报错。"

---

---

## Q11：库存锁定与出库承诺

### 问题（来自简历）

> "库存锁定与出库承诺模块"

1. 库存锁定（Inventory Lock）和库存承诺（Inventory Commitment）在系统里有什么区别？分别在什么时机触发？
2. 同时有两个订单争同一批库存，怎么保证不超卖？用了什么并发控制手段？
3. 锁定失败的库存系统怎么处理？锁定成功后的 Lock 在什么情况下释放？

### 满分答案

**1. Lock vs Commitment**

- **Inventory Commitment（库存承诺）**：下订单/波次调度时触发的动作，系统判断当前可用库存是否足够支撑订单需求，足够则执行承诺。
- **Inventory Lock（库存锁记录）**：承诺成功后生成的 DB 记录，记录"订单 X 占用了 item Y 的 N 个单位"。后续所有计算可用库存时都会 `availableQty - sum(lockedQty)`，确保这部分库存不会再被别人拿走。

**2. 防超卖并发控制**

两层：
- **Redis 分布式锁（`@RedisLockMethod`）**：承诺入口加分布式锁，同一 item 的并发承诺串行执行，避免多线程同时读到相同 availableQty 都认为"够用"。
- **乐观锁 CAS**：DB 层更新 availableQty 时带版本号/条件更新，若并发修改导致版本冲突则事务回滚，调用方重试或返回承诺失败。

**3. Lock 的释放时机**

| 场景 | 处理方式 |
|---|---|
| 承诺失败 | 事务回滚，Lock 记录根本未写入 |
| 订单取消 | Lock 记录删除，实际库存不扣减（货还在仓库，availableQty 恢复） |
| 发货完成 | Lock 记录删除 + 实际库存扣减（availableQty 永久减少，货已出库） |

关键区分：取消是"退回承诺"，发货是"核销承诺+扣账"，两者都叫释放锁但后者还要做实际库存核减。

---

---

## Q12：Kafka vs RabbitMQ 选型

### 问题

系统里同时用了 Kafka 和 RabbitMQ，为什么两个都用？分别用在什么场景？如果让你选一个做"订单状态变更通知"，你选哪个，理由是什么？

### 满分答案

**两个都用的原因**

- **RabbitMQ**：内部业务解耦。定时任务触发通知、订单状态变更通知下游、WCS/WES 之间指令传递。路由灵活（Exchange + Routing Key）、消息确认完善、延迟队列支持好，适合"业务消息、必须消费、顺序不严格"场景。
- **Kafka**：高吞吐事件流。操作日志、库存变动事件审计、跨系统数据同步（WMS → ERP/WCS）。吞吐极高、消息持久化、消费者可回放历史，适合"事件日志、允许延迟消费、需要回溯"场景。

**订单状态变更通知选 RabbitMQ，三个理由**

1. **消息必达**：订单状态是业务核心，需要 ACK 确认、失败重试、死信队列兜底，RabbitMQ 消息确认机制更直接。
2. **路由灵活**：不同下游（WES、WCS、通知服务）关心不同状态变更，Topic Exchange 按 routing key 精确分发，Kafka 做不到这种粒度。
3. **消息量不大**：订单状态变更是低频事件，不需要 Kafka 级别吞吐，用 Kafka 反而引入 offset 管理和消费者组协调的额外复杂度。

**一句话总结**

> "Kafka 适合事件流和日志，追求吞吐和回溯；RabbitMQ 适合业务消息，追求可靠投递和灵活路由。订单状态通知必达优先，选 RabbitMQ。"

---

## Q13：Spring @Scheduled 集群防重复执行

### 问题

1. 你们用什么做定时任务？为什么不用 Quartz 或 XXL-Job？
2. 集群多节点情况下同一个定时任务会不会重复执行？怎么解决的？

### 满分答案

**选型：Spring `@Scheduled`**

- 配置零成本，适合固定频率的内部任务（刷临期状态、清过期锁等）
- Quartz 适合动态 cron、任务持久化、内置集群协调，引入成本高，没有这类需求
- XXL-Job 适合需要管理台可视化调度、任务分片的场景，同样过重

**集群防重复：Redisson `tryLock`**

`@Scheduled` 没有集群感知，每个节点独立触发。在任务入口用 Redisson 分布式锁：

1. 任务触发时执行 `tryLock`（非阻塞，立即返回结果）
2. 抢到锁的节点执行任务，完成后释放锁
3. 没抢到锁的节点直接跳过

**关键：必须用 `tryLock` 而不是 `lock`**。`lock` 会让其他节点排队，上一个节点执行完后它们依次执行，变成重复执行；`tryLock` 拿不到就放弃，才能真正保证"只执行一次"。

项目中通过 `@RedisLockMethod` 注解封装了这个逻辑，方法级别切面自动完成 tryLock + 跳过。

**一句话总结**

> "`@Scheduled` + Redisson `tryLock`，抢到锁的节点执行，没抢到的直接跳过；用非阻塞 tryLock 确保不会排队重复执行。"

---

## Q14：最后悔的技术决策

### 问题（开放题）

回顾 WMS 四年——哪一个技术决策现在看来是错的，或者有明显更好的方案？你会怎么重新设计？

### 满分答案

**答：Caffeine 本地缓存不该用在多节点场景**

系统里配置类数据（客户配置、OrderFilter 规则、UOM 配置等）用了 Caffeine 本地内存缓存，理由是"改动频率低、读多写少、本地缓存性能最好"。

**问题**：Caffeine 是 JVM 内缓存，每个节点各自维护一份。运营在管理台改了一条配置，只有接到这个请求的节点会刷新缓存，其他节点缓存还是旧的，可能持续 5 分钟（TTL）才过期。这段时间内同一个订单在不同节点调度出的结果可能不一致。最难排查：复现需要特定节点路由，单节点日志完全正常。

**应该怎么做**：从一开始就用 Redis + 本地二级缓存两层结构：
- Redis 作为共享缓存，存最新配置
- 本地 Caffeine 做极短 TTL（30s 以内）热点缓存，纯粹减少 Redis 网络开销
- 管理台改配置时主动 invalidate Redis key + 发 RabbitMQ 广播让所有节点清本地缓存

**为什么当时没这么做**：早期单节点，Caffeine 完全够用；迁移集群时历史包袱太重，每个缓存点都要改，排期一直排不进去，就带着这个技术债跑下来了。

**一句话总结**

> "Caffeine 在单节点是最优解，但集群横向扩展后变成隐患。如果重来，共享配置缓存都应该用 Redis + 本地极短 TTL 两层结构，不能图省事只用本地缓存。"

---

## Q14（备用）：索引优化与慢查询 SQL 经历

### 问题

说下你的索引优化经历和慢查询 SQL 排查经历。

### 满分答案

**案例：event_task_action 表索引重构（WISE2018-32232）**

`event_task_action` 是全系统最重的表，20+ 种任务类型的操作记录全写这一张，数据量随业务增长极快。

早期表上只有两个索引：`idx_groupId` 和 `idx_parentActionId`，按"外键关联"的思路加的，不是按"业务查询"加的。实际业务最常查的是按 `isolationId`（租户隔离）+ `status`（状态）过滤、按 `orderId` 查订单所有 action、按 `itemId`/`fromLocationId`/`toLocationId` 做库存统计——这些字段一个索引都没有。

大促期间出库接口响应飙升，`EXPLAIN` 追到是这批查询全表扫描，`rows` 估算百万级。

**修复**：删掉原来两个无效索引，新增 `idx_isolationId`、`idx_status`、`idx_orderId`、`idx_itemId`、`idx_fromLocationId`、`idx_toLocationId`、`idx_batchNo`、`idx_barcode`。上线后对应慢查询从 4s+ 降到 50ms 以内。

**慢 SQL 排查标准流程**

1. `EXPLAIN` 看执行计划：关注 `type`（ALL = 全表扫描）、`key`（用了哪个索引）、`rows`（扫描行数）、`Extra`（有无 `Using filesort` / `Using temporary`）
2. 定位问题类型：没走索引 → 加索引；索引选择性太低 → 考虑联合索引；`Using filesort` → ORDER BY 字段加进索引
3. **联合索引最左前缀**：`(a, b, c)` 索引，查询必须包含 `a` 才能命中
4. **常见索引失效坑**：
   - 对索引列做函数：`WHERE DATE(created_at) = '...'` → 改成范围查询
   - 隐式类型转换：varchar 字段传 int 参数 → 不走索引
   - `OR` 连接不同索引字段 → MySQL 可能放弃索引

**一句话总结**

> "慢查询排查第一步 `EXPLAIN`，看 type 和 rows；索引设计对齐业务查询模式而非表结构外键；联合索引注意最左前缀，避免对索引列做函数运算。"

---

## Q15：HashMap 优化与线程安全

### 问题

`HashMap` 在 JDK 8 之后做了什么优化？线程不安全体现在哪里？什么时候用 `ConcurrentHashMap`，什么时候用 `Collections.synchronizedMap`？

### 满分答案

**JDK 8 优化：链表 → 红黑树**

JDK 7 用"数组 + 链表"，同一桶元素多时查询退化到 O(n)。JDK 8 引入链表转红黑树：桶内链表长度超过 **8** 且数组长度超过 **64** 时自动转红黑树，查询 O(log n)；元素减少到 **6** 以下时退回链表。

**线程不安全体现**

- **JDK 7**：并发扩容时头插法形成**环形链表**，`get` 死循环，CPU 100%
- **JDK 8**：尾插法解决死循环，但并发 `put` 仍可能**数据丢失**（两线程同时写同一桶，后者覆盖前者）
- `size` 无 volatile，多线程读 size 不准

**ConcurrentHashMap vs synchronizedMap**

| | ConcurrentHashMap | synchronizedMap |
|---|---|---|
| 锁粒度 | CAS + synchronized 锁单桶 | 整张 Map 一把锁 |
| 并发性能 | 高 | 低，所有操作串行 |
| 迭代安全 | 弱一致性，不抛 CME | 迭代需手动加锁 |
| 适用场景 | 高并发读写 | 遗留代码改造，并发量极低 |

**结论**：多线程场景无脑选 `ConcurrentHashMap`，`synchronizedMap` 只在极少数要求强一致迭代的遗留代码里用。


