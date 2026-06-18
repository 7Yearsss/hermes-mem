# 根据简历定制的面试答案手册（带代码依据）

> 对应题库：`docs/resume-based-interview-questions.md`
>
> 这份答案不是单纯背八股，而是按你简历里的表述，把回答落到当前几个项目的真实代码上。面试时建议按“业务背景 -> 技术方案 -> 代码/表结构依据 -> 异常和并发处理”的顺序说，可信度会高很多。

## 0. 代码依据索引

### 库存服务：`E:\Code\WORK\inventory-service-backend`

- 库存主表模型：`inventory-app/src/main/java/com/item/inventory/domain/inventory/model/entity/Inventory.java`
  - 对应 `doc_inventory`，包含 `customerId/titleId/itemId/qty/uomId/baseQty/qty2/uomId2/status/lotNo/expirationDate/lpId/locationId/orderId/adjustmentId/pickTaskId/packTaskId/loadTaskId/replenishTaskId/movementTaskId/originalId/originalBaseQty` 等字段。
- 库存锁模型：`inventory-app/src/main/java/com/item/inventory/domain/inventorylock/model/entity/InventoryLock.java`
  - 对应 `doc_inventory_lock`，包含 `orderId/orderItemLineId/itemId/uomId/qty/baseQty/titleId/customerId/lotNo/status/goodsType/availableBaseQty/qty2/uomId2`，并提供 `activate()` / `deactivate()`。
- 库存流水：`inventory-app/src/main/java/com/item/inventory/domain/inventory/model/entity/InventoryLog.java`
  - 对应 `event_inventory_log`，记录 `fromQty/toQty/fromQty2/toQty2/changeBefore/changeAfter/originalInventoryId/changeFromInventoryId`。
- 库存活动：`inventory-app/src/main/java/com/item/inventory/domain/inventory/model/entity/InventoryActivity.java`
  - 对应 `event_inventory_activity`，记录 `activityType/fromLPId/toLPId/fromLocationId/toLocationId/fromStatus/toStatus/taskId/taskType/orderId/receiptId`。
- 库存状态：`inventory-app/src/main/java/com/item/inventory/domain/inventory/model/valueobject/InventoryStatus.java`
  - 状态包括 `OPEN/DAMAGE/ONHOLD/ADJUSTOUT/RECEIVING/PICKED/PACKED/LOADED/SHIPPED/RESTOCKED`，`getExcludeOnHandStatus()` 排除不可用库存。
- 库存动作类型：`inventory-app/src/main/java/com/item/inventory/domain/inventory/model/valueobject/InventoryActivityType.java`
  - 覆盖 `RECEIVE/PUT_AWAY/REPLENISH_COLLECT/REPLENISH_DROP/MOVEMENT_COLLECT/MOVEMENT_DROP/PICK/STAGE/LOAD/PACK/ADJUST/MOVE/MATERIAL`。
- 库存锁定：`inventory-app/src/main/java/com/item/inventory/application/inventorylock/service/InventoryLockApplicationService.java`
  - `inventoryLockByOrder()`、`batchInventoryLock()`、`aggregateByItemKey()`，按 item/title/lot/goodsType 聚合，计算 `availableBaseQty`，区分 `ACTIVE/INACTIVE`。
- 库存移动：`inventory-app/src/main/java/com/item/inventory/domain/inventory/service/InventoryMoveService.java`
  - `moveInventory()` 查询原库存、校验可用量、条件扣减、插入新库存、写流水和活动，并用 `AfterCompletionExecutor` 在事务后发库存变化事件。
- 并发扣减 SQL：`inventory-app/src/main/java/com/item/inventory/infrastructure/persistence/inventory/InventoryMapper.java`
  - `UPDATE doc_inventory SET qty = qty - ?, baseQty = baseQty - ? WHERE id = ? AND qty >= ? AND baseQty >= ?`，影响行数为 0 时抛库存不足。
- 库存调整：`inventory-app/src/main/java/com/item/inventory/domain/adjustment/service/AdjustmentService.java`
  - `approve()` 使用 `doubleSubmitUtils.lockForDoubleSubmit("adjustment:approve", adjustmentId)`，支持 `ADD_INVENTORY/ADJUST_QTY/ADJUST_STATUS/ADJUST_TITLE/ADJUST_GOOD_TYPE/ADJUST_LOCATION/ADJUST_LP` 等类型。

### WMS/WES 后端：`E:\Code\wms-backend`

- 统一任务状态：`wms-app/src/main/java/com/item/wms/domain/task/common/enums/TaskStatus.java`
  - `NEW/IN_PROGRESS/EXCEPTION/NEEDS_APPROVAL/CLOSED/FORCE_CLOSED/CANCELLED`；`start()` 只允许 `NEW -> IN_PROGRESS`，`close()` 只允许 `IN_PROGRESS -> CLOSED`。
- 任务步骤状态：`wms-app/src/main/java/com/item/wms/domain/task/common/enums/TaskStepStatus.java`
  - 终态 `CLOSED/FORCE_CLOSED/CANCELLED` 不允许重新分配。
- 任务 DTO：`wms-app/src/main/java/com/item/wms/application/task/common/dto/TaskBaseDto.java`、`TaskStepDto.java`
  - 任务主信息包含 `status/assigneeUserId/lastAssignedWhen/priority/startTime/endTime/taskSteps`；步骤包含 `exceptionCode/sysNote/stepType/taskId/taskType/stepSequence/assigneeUserIds`。
- 拣货策略：`wes-app/src/main/java/com/item/wes/application/outbound/pick/PickStrategyApplicationService.java`
  - 基于 `OrderPlanInfo`、`InventoryLockInfo`、客户信息、商品信息、VLG/库位限制、`ShipAllowDaysHelper` 调用 `pickStrategyDomainService.suggest()` 生成并 `batchSave()`。
- Caffeine 缓存：`wms-app/src/main/java/com/item/wms/support/ConfigurationMapCacheUtil.java`
  - `expireAfterWrite(5, TimeUnit.MINUTES)`、`maximumSize(10000)`，支持 `clearCache(key)`。
- OnPrem 配置缓存：`wms-app/src/main/java/com/item/wms/domain/config/service/OnPremConfigService.java`
  - `expireAfterWrite(10, TimeUnit.MINUTES)`、`maximumSize(100)`，cache key 包含 `IsolationHolder.getFacilityId()`。
- 分布式锁：`common/src/main/java/com/item/common/annotation/RedisLockMethod.java`、`common/src/main/java/com/item/infrastructure/aspect/RedisLockAspect.java`
  - 注解包含 `keyPrefix/key/keyGenerator/waitTime/leaseTime`，切面执行前加锁、finally 释放。
- MQ 消费幂等：`common/src/main/java/com/item/common/annotation/MessageIdempotent.java`
  - Redis key 前缀、header 组合、TTL 默认 30 分钟。
- 异步任务状态：`wms-app/src/main/java/com/item/wms/infrastructure/task/AsyncTaskManager.java`
  - 状态 `PENDING/RUNNING/COMPLETED/FAILED`，Redis 保存运行任务 ID 和任务结果。
- 调度执行历史：`common/src/main/java/com/item/infrastructure/schedule/entity/ScheduleTaskExecution.java`、`ScheduleTaskExecutionService.java`
  - 表 `history_schedule_task_execution`，保存 module/taskType/start/end/status/error，写入使用 `REQUIRES_NEW`。
- 分布式异步 Runner：`common/src/main/java/com/item/infrastructure/schedule/DistributedAsyncTaskRunner.java`
  - 封装分布式锁、异步执行、Redis 进度、generation 隔离、多实例取消和 `forceUnlock()`。
- SFTP SKU 同步：`wms-app/src/main/java/com/item/wms/application/nishinomiya/service/SkuSyncApplicationService.java`
  - `@RedisLockMethod(key = "sftp:sku-sync", leaseTime=600, waitTime=5)`，异步恢复租户/仓库上下文，记录任务状态，批量创建/更新 item。
- SFTP 订单同步：`wms-app/src/main/java/com/item/wms/application/nishinomiya/service/NishinomiyaOrderSyncApplicationService.java`
  - `@RedisLockMethod(key = "sftp:order-sync", leaseTime=-1, waitTime=5)`，按 chunk 读取 CSV，落 staging，失败清理，启动恢复 `INGESTING` 任务。

### BFF：`E:\Code\wms-bam`

- Koa 启动：`src/app.ts`
  - Koa + `koa-bodyparser`，body 限制 200MB，接入 routing-controllers、Nacos、日志、优雅关闭。
- 统一响应：`src/common/infra/web/R.ts`
  - `R.ok/R.error/R.translatedError/R.list/R.page`，统一 `code/success/msg/data` 和分页结构。
- 作业报表 Controller：`src/controllers/activity/ActivityReportController.ts`
  - `/activity/activity-report` 支持 API 数据返回和 Excel 下载；校验客户和时间范围，API 分页默认 1000，最大 5000；提供发送 Pick 明细到 Kafka、发送/移除 BI 数据。
- SKU 库存报表 Provider：`src/report/sku-inventory-stat/NishinomiyaSkuInventoryStatProvider.ts`
  - QueryEngine + Drizzle，分页查询和 Summary 用 `Promise.all` 并行；简单查询用 `selectDistinct`，聚合查询用 `groupBy/havingSum/havingCount`。
- 报表 Enricher：`src/report/sku-inventory-stat/enrichers/NishinomiyaInventoryEnricher.ts`
  - 批量收集 itemIds，`Promise.all` 并行查锁定数量和预计入库；锁定数量通过 `doc_inventory_lock` + `wms.doc_order` cross-database JOIN 一次性汇总。

### Agent：`E:\Code\wms-agent`

> 这块面试要诚实表达：项目本体不是 Java，而是 Next.js/TypeScript + Go bridge。可以把它作为“AI Agent 工程化/平台能力”经历，映射到 Java 后端里的状态机、异步任务、权限控制、审计和工具服务封装。

- Bridge 设计：`bridge/README.md`
  - WebSocket + protobuf 控制面，本地 SQLite 状态，PKCE 登录，短期 X.509 身份，支持 `bridge_host/bridge_vm/bridge_container` 执行目标。
- 控制协议：`bridge/proto/bridge_control_plane.proto`
  - `LeaseAssigned/StepAssigned/StepResult/ApprovalGrant/AuditEvent/AuditBatch/Resume`。
- Agent 任务队列：`src/core/execution/task-queue.ts`
  - `enqueue/claimNext/claim/heartbeat/complete/fail/recoverStaleJobs`，支持租约、心跳、失败重排。
- 任务调度器：`src/core/execution/dispatcher.ts`
  - 创建 job，标记 running，执行成功后 complete 并释放 lease，失败后 fail 并释放 lease。
- SQL/DB 安全：`src/lib/providers/mysql-readonly.ts`
  - 连接时校验 `SHOW GRANTS FOR CURRENT_USER()`，只允许 `USAGE/SELECT/SHOW VIEW`，拒绝写权限。
- 工具调用防滥用：`src/core/guardrails/db-batching-guardrail.ts`
  - 针对 `db_search/db_query_raw` 检测同模板多次标量查询，达到阈值后要求改为批量 `IN` 查询。

## 一、自我介绍与项目真实性

### 1. 请做一个 2-3 分钟自我介绍

可以这样答：

我主要做 Java 后端开发，项目经验集中在 WMS 仓储系统。这个项目不是简单的 CRUD，核心是围绕订单、库存、任务、报表这些高频业务链路做后端能力建设。我在里面参与比较多的是库存核心链路、出库计划和拣货策略、统一任务模型、定时任务和异步任务治理、报表/BFF 聚合，以及一个 AI Agent 工程化项目的部分能力理解和落地。

库存这块我会重点说库存锁定、移动、调整和流水追踪。比如库存不是只有一个数量字段，还要同时记录基础数量、业务单位、库存状态、库位、容器、批次和任务关系。做库存移动时，我会先校验可移动库存和单位换算，再通过数据库条件更新防止并发扣成负数，同时写库存流水和活动记录，保证后续能追踪这次库存为什么变化。

任务这块我参与的是把 Pick、Pack、Stage、Load、PutAway、Replenishment、Internal Transfer 这些现场作业抽象成统一任务模型。统一任务有状态、步骤、分配人、优先级、开始结束时间、异常信息，状态流转统一在后端校验，比如任务必须先开始才能完成，终态任务不能再被重新执行，避免前端绕过按钮直接越级操作。

另外我也做过一些工程治理能力，比如 SFTP 同步和异步任务加 Redis 分布式锁、任务状态、失败原因和恢复逻辑；配置类高频查询用 Caffeine 做短 TTL 本地缓存；报表和 BFF 层通过分页、聚合查询、批量查询替代循环查询来降低超时风险。整体来说，我不是只写页面接口，而是比较关注业务状态一致性、幂等、并发和可追踪性。

自查依据（面试不主动说）：`Inventory.java`、`InventoryMoveService.java`、`InventoryMapper.java`、`TaskStatus.java`、`TaskBaseDto.java`、`SkuSyncApplicationService.java`、`NishinomiyaSkuInventoryStatProvider.ts`。

### 2. 你说“负责/参与”，到底做到什么程度？

建议说得克制一点：

我会区分“负责”和“参与”。库存移动、调整、锁定这类核心逻辑，我能讲清楚表结构、事务边界、并发扣减、流水和异常处理；出库计划和拣货策略我主要参与后端链路和规则适配，比如从 Order Plan、Inventory Lock、客户规则、VLG/库位限制、批次/UOM 信息生成 Pick Suggest；任务模型和状态机我参与的是公共状态字段、步骤、异常和状态流转校验。BFF 和 Agent 我不会包装成纯 Java 项目，BFF 是 Koa/TypeScript，中间层做聚合和字段适配；Agent 是 Next.js/TypeScript + Go bridge，我更多从工程化角度理解和参与，重点是任务状态持久化、工具权限和审计。

这样回答的好处是不会被追问穿帮。面试官如果问“哪个模块最熟”，优先讲库存一致性，因为代码证据最硬：库存主表、锁定表、流水表、活动表、条件扣减 SQL、调整审批幂等都有。

### 3. 项目整体架构怎么讲？

可以这样讲：

整体是偏微服务/多模块的 WMS 后端架构。业务后端主要承接库存、订单、任务、出入库和报表能力；库存服务有独立的库存主表、锁定表、流水表和活动表；出库侧负责把订单计划、锁定库存、商品、客户规则和库位规则组合起来生成拣货建议；BFF 层是 Koa，用于页面聚合、统一响应、分页和字段适配；前端调用 BFF 或后端接口。

如果画图，可以画成：

```text
前端 wms-web
  -> BFF wms-bam：页面聚合、分页统一、字段适配、报表 API/Excel
  -> WMS/WES 后端：任务、订单、出库计划、拣货策略、调度任务
  -> Inventory Service：库存主表、锁定、移动、调整、流水、库存活动
  -> MySQL / Redis / MQ / SFTP / 文件服务
```

## 二、库存核心链路

### 1. WMS 库存核心链路包括哪些动作？

可背回答：

WMS 的库存核心链路我一般拆成五类：库存锁定、库存占用/释放、库存移动、库存调整、库存流水/活动追踪。锁定发生在订单计划或出库计划阶段，目的是把可用库存和订单行建立关系，防止后续策略或任务重复使用同一批库存。移动是库存从一个 LP/库位/状态移动到另一个 LP/库位/状态，比如 PutAway、Replenishment、Movement、Pick、Stage、Load 等。调整是人为或系统修正库存数量、状态、货主、批次、库位、LP 等。流水和活动用于审计和追踪，不只是“记录数量变化”，还要能看出从哪里来、到哪里去、哪个任务或订单触发。

从实现模型上看，库存不是单表更新，而是“当前库存 + 订单锁定 + 变更流水 + 业务活动”的组合。当前库存解决“现在有多少、在哪里、什么状态”，锁定记录解决“被哪个订单或任务占用”，流水记录解决“数量和属性怎么变的”，活动记录解决“这次变化属于拣货、移动、调整还是出库加载”。

### 2. 库存锁定、占用、扣减有什么区别？

可背回答：

锁定是计划层面的预留，通常发生在出库计划或拣货策略生成前后。它不会立即把库存从仓库拿走，而是记录订单行需要的 SKU、单位、数量、批次、货权和锁定状态。重新锁定时一般会先释放同一订单或订单行的旧锁，再按 SKU、货权、批次和货品类型聚合计算，最后再分配回具体订单行，这样可以减少重复占用和重复生成锁定记录的风险。

占用更偏业务语义，表示这批库存已经被某个订单或任务使用，不能再被别的订单重复使用。锁定表里的 ACTIVE 锁定就是一种占用表达。

扣减是库存当前态真正发生数量变化，比如拣货、移动、调整导致 `doc_inventory.qty/baseQty` 变化。扣减必须在数据库层做并发保护，项目里不是“先查再扣”，而是条件 UPDATE：`WHERE id = ? AND qty >= ? AND baseQty >= ?`，影响行数为 0 就抛库存不足。

自查依据（面试不主动说）：`InventoryLockApplicationService.java`、`InventoryMapper.java`、`InventoryMoveService.deductMoveQtyFromOriginalInventory()`。

### 3. 为什么库存不能只设计一个 quantity 字段？

可背回答：

因为 WMS 里的库存不仅仅是数量，还要表达货权、单位、状态、批次、库位、容器、任务关系和追踪关系。比如同一件商品可能有业务单位和基础单位，还可能有第二单位；库存状态会影响它是否可用；容器和库位决定它在哪里；批次、效期、生产日期决定能不能按客户规则出货；订单、收货单、拣货任务、复核任务、装载任务这些关联字段则用于追踪库存是在哪个业务环节发生变化的。

如果只有一个 `quantity`，就没法回答“同一个 SKU 哪些批次可拣”、“哪个 LP 上的库存被哪个任务移动过”、“箱和件怎么换算”、“ONHOLD 或 DAMAGE 是否算可用库存”。所以库存模型必须是当前态 + 属性维度 + 业务引用，而不是简单数量字段。

### 4. 两个订单同时占用同一批库存，怎么防止超卖？

可背回答：

我会分两层防：业务层先计算可用库存，数据库层再做原子条件更新。业务层不能只看库存现有数量，还要扣掉已经生效的锁定，并考虑批次、货品类型、货权、客户、可出货天数和不可用状态。这样可以先在业务层减少重复占用同一批库存的概率。

但是只靠业务层不够，因为两个请求可能同时查到有货。所以真正扣减库存时，要用数据库条件更新做并发兜底，核心思想是“只有当前数量仍然足够时才允许扣减”，类似：

```sql
UPDATE doc_inventory
SET qty = qty - #{moveQty}, baseQty = baseQty - #{moveBaseQty}
WHERE id = #{id}
  AND qty >= #{moveQty}
  AND baseQty >= #{moveBaseQty}
```

这样数据库会保证扣减是原子的。如果两个线程同时扣同一行，只有满足条件的更新成功；失败的一方影响行数为 0，就按库存不足或并发冲突处理并回滚。这比“先 SELECT 再 UPDATE”可靠，因为查询和扣减之间没有并发空窗。

### 5. 条件 UPDATE 影响行数为 0 怎么处理？

可背回答：

影响行数为 0 不能简单忽略，必须按库存不足或并发冲突处理。我的处理思路是直接抛业务异常，让上层事务回滚，后续的新库存记录、流水和活动都不能继续写下去。异常信息里要带上库存标识、移动数量和基础数量，方便排查到底是库存不足、单位换算异常，还是并发抢占导致。

如果是用户操作，可以提示库存不足或库存状态已变化；如果是异步任务或 MQ 消费，要记录失败原因，后续可以重试或人工处理。关键点是：不要在影响行数为 0 后继续插入新库存或写成功流水，否则会造成库存主表和流水不一致。

### 6. 库存流水为什么不建议修改或删除？

可背回答：

库存流水是审计账，不是当前态。当前库存可以被调整，但流水应该保留“当时发生了什么”。比较完整的流水不只记录变更前后数量，还要保存变更前后的关键库存快照；活动记录则要带上动作类型、来源/目标容器、来源/目标库位、来源/目标状态、关联任务和订单。删除或修改流水会导致后面无法定位库存为什么变成某个状态，也无法做对账。

如果发现流水错了，正确做法通常是新增一条调整或补偿流水，而不是改历史。这样能保留问题发生、修复和审批的完整链路。

### 7. 库存移动和库存调整有什么区别？

可背回答：

库存移动是把库存从一个维度搬到另一个维度，重点是“库存实体位置或属性转移”，比如从 A 库位到 B 库位、从一个 LP 到另一个 LP、从 OPEN 到 PICKED。完整流程一般是查询原库存、校验数量和单位、扣减原库存、生成目标库存，并写库存流水和库存活动。

库存调整是业务审批后的修正动作，可能是新增库存、调整数量、调整状态、货权、good type、SN、批次、效期、生产日期、库位、LP 等。调整比普通移动多了审批、防重复提交、调整原因和调整历史。很多调整底层也会复用库存移动能力，但它的业务语义是“经过审批的库存修正”。

### 8. 如果库存主表更新成功但流水插入失败怎么办？

可背回答：

库存主表更新和流水插入应该放在同一个事务里。也就是说，扣减原库存、生成目标库存、写库存流水、写库存活动要作为一个整体提交。如果流水插入失败，事务应该整体回滚，不能让库存当前态成功但审计记录缺失。

事务后才适合做外部通知。库存主数据和流水提交成功以后，再异步发库存变化、增量同步或审批事件，可以避免“数据库事务还没提交，下游已经消费到消息”的问题。核心原则是：强一致的库存变更在本地事务里完成，外部通知放到事务提交之后做最终一致。

### 9. 如果库存变成负数，你第一时间查什么？

可背回答：

我会按四步查。第一，看负数库存是哪条 `doc_inventory`，确认 `id/itemId/lpId/locationId/status/uomId/baseQty`。第二，查对应 `event_inventory_log`，根据 `inventoryId/originalInventoryId/changeFromInventoryId` 看是哪次变更前后导致变负。第三，查 `event_inventory_activity`，看 `activityType/taskId/taskType/orderId/receiptId/adjustmentId`，定位是拣货、移动、补货、调整还是加载出库触发。第四，看这条链路是否绕过了条件扣减 SQL，或者是否存在 qty2/baseQty 换算不一致。

如果是并发扣减导致，重点看所有扣减入口是否都走了“数量足够才扣减”的条件更新。如果有地方先查再改，或者直接 update 数量，没有判断当前数量是否足够，就可能造成负库存。

## 三、出库计划与拣货策略

### 1. Order Plan、Pick Suggest、Pick Task 分别是什么？

可背回答：

Order Plan 是出库计划层的业务对象，可以理解为把订单转成仓库可执行计划后的结果，包含订单、订单行、客户、拣货配置、库存锁定等信息。Pick Suggest 是系统根据 Order Plan、库存锁定、客户规则、库位/VLG 限制、商品和 UOM 信息计算出来的“建议从哪里拣、拣多少、怎么拆”的结果。Pick Task 是现场人员或设备真正执行的任务，它会有任务状态、步骤、分配人和执行记录。

生成 Pick Suggest 的时候，系统一般会先拿到出库计划及其订单行、库存锁定、客户和商品信息；如果这个计划之前已经生成过建议，就走重建逻辑，避免重复生成；如果是首次生成，就会结合库位限制、优先库位、客户规则、批次和 UOM 信息，计算出建议从哪些库存上拣、每个 SKU 拣多少，最后再保存成拣货建议。

### 2. 拣货策略一般考虑哪些因素？

可背回答：

我会从六类因素讲：

1. 订单计划因素：Order Plan 的订单、订单行、优先级、拣货方式、是否多设置。
2. 库存因素：Inventory Lock、itemId、qty/baseQty、lotNo、状态、库存所在 LP 和库位。
3. 客户和商品规则：客户配置、商品 UOM、title、效期规则、shipAllowDays。
4. 库位规则：VLG、pickFromVlgIds、优先库位、同 VLG 优先、排除自动化区域等。
5. 批次和效期：FIFO/FEFO 场景要优先选择合适批次，避免临期或不允许出货的库存。
6. 任务生成因素：是否需要重建，是否已有策略，是否要合并或拆分成任务。

自查依据（面试不主动说）：拣货策略服务会聚合 Order Plan、Inventory Lock、商品、客户、VLG/库位限制和 shipAllowDays，并处理限制库位和优先库位。

### 3. UOM 换算为什么会影响拣货？

可背回答：

订单单位和库存单位可能不同，比如订单要 12 件，库存以箱存储，一箱 6 件，这时要把订单单位转成基础数量，再判断库存能否完整满足。库存模型通常会同时保存业务单位数量和基础单位数量，移动或拣货时也要做单位换算。如果换算结果不是业务允许的整数，就应该直接报错，而不是生成半箱、半包这种不可执行的任务。

面试时可以强调：不能出现半箱、半包这种业务不允许的拆分，否则后续拣货、复核、报表都会对不上。所以 UOM 换算不仅是数学问题，也是业务约束。

### 4. 什么情况下需要重建拣货策略？

可背回答：

当订单计划已经生成过 Pick Suggest，但库存、客户规则、库位限制、优先库位、订单取消或缺货状态发生变化时，就需要重建。重建时不能简单重复创建一批新建议，而是要先判断哪些建议受影响，再按订单计划分组更新，避免重复任务和重复占用。

重建的核心风险是重复任务和重复占用，所以应该先找出需要重建的范围，而不是全量删除重建；对已经执行中的任务也要区别处理，比如未开始的可以重建，已拣货的要走异常或补偿流程。

### 5. 如果 Pick Suggest 生成很慢，怎么优化？

可背回答：

我会先拆解慢在哪里：拿 Order Plan 慢、查库存锁慢、查商品/客户慢、策略计算慢，还是保存慢。优化方向包括：批量查询替代循环远程调用；把 item/customer/orderPlan 一次性取回并在内存 map；对库存候选查询增加组合索引，比如 `itemId/status/locationId/lotNo/customerId`；限制策略计算范围，例如通过 VLG 和 shipAllowDays 先过滤候选库存；对高频配置做 Caffeine 缓存。

我在项目里会用两个思路优化：一是把订单计划、商品、客户和相关策略尽量批量取回来，减少循环远程调用；二是像报表聚合那样先收集一批 SKU，再一次性查询锁定数量和预计入库，避免对每个 SKU 单独查一次。

## 四、统一仓储任务模型

### 1. 为什么要把不同仓储作业抽象成统一任务模型？

可背回答：

Pick、Pack、Stage、Load、PutAway、Replenishment、Cycle Count、Internal Transfer 这些作业业务细节不同，但现场执行上都有共同结构：创建任务、分配/领取、按步骤执行、异常记录、完成/取消、历史追踪。如果每种任务都做一套独立模型，状态字段、分配逻辑、异常处理、审计、权限都会重复，后续很难统一看板和治理。

统一任务模型一般会抽象出任务 ID、客户、状态、备注、标签、分配人、优先级、开始/结束时间、步骤列表、项目或波次等公共字段；步骤层面再抽象步骤状态、异常码、系统备注、步骤类型、步骤顺序、分配人和执行时间。这些字段不绑定某一种任务，可以支撑多种现场作业。

### 2. 任务状态和任务步骤有什么区别？

可背回答：

任务状态是整个任务的生命周期，比如 NEW、IN_PROGRESS、EXCEPTION、CLOSED、CANCELLED；步骤状态是任务内部某个操作节点的生命周期，比如某个 Pick step、Pack step 或 Load step 是否完成。一个任务可能整体是 IN_PROGRESS，但其中部分步骤 CLOSED、部分步骤 EXCEPTION。

实现上任务状态和步骤状态是分开的。任务状态控制整个任务是否新建、执行中、异常、关闭或取消；步骤状态控制某个具体操作节点是否完成、异常或还能不能重新分配。这种拆分让任务看板可以看整体进度，也能定位具体卡在哪个步骤。

### 3. 为什么不为每种任务都建一套完全独立的表？

可背回答：

完全独立的表短期开发快，但长期会有三个问题。第一，状态和异常逻辑重复，Pick 和 PutAway 都要处理领取、取消、异常、完成，如果各写各的容易规则不一致。第二，看板和报表很难统一，想查“某个用户当前所有任务”或“某个客户异常任务”要 union 很多表。第三，跨任务流转难，比如 Pick 完成后进入 Pack、Stage、Load，如果没有统一任务模型，就很难做步骤推进和历史追踪。

更合理的是“公共任务模型 + 业务扩展字段/明细”。公共层沉淀状态、步骤、分配、异常、历史；不同任务保留自己的业务明细，例如 Pick 有 SKU/库位/数量，Load 有装车/发运信息。项目的 `TaskBaseDto` + `TaskStepDto` 就是这种思路。

## 五、任务状态机与异常恢复

### 1. 任务状态机怎么设计？

可背回答：

任务状态机的核心是把允许的状态流转放在后端，而不是只靠前端按钮。比如任务只能从新建进入执行中，只有执行中的任务才能正常完成，已经完成、强制关闭或取消的任务不能再被重新执行。如果当前状态不符合目标动作，就要直接拒绝。这能防止用户绕过前端直接调接口造成越级流转。

实际业务里还会加更多校验：任务是否已分配给当前人、步骤是否全部完成、关联库存是否满足、是否存在异常未处理、取消是否需要释放库存。终态一般是 `CLOSED/FORCE_CLOSED/CANCELLED`，终态不能再回到处理中，否则会造成重复执行和库存重复扣减。

### 2. 什么叫越级流转？怎么防？

可背回答：

越级流转就是任务没有经过必要步骤，直接从一个状态跳到不该去的状态。比如任务还是 NEW，用户直接调用完成接口变成 CLOSED；或者任务已经 CANCELLED，又被重新执行库存扣减。这类问题不能靠前端隐藏按钮解决，后端必须在状态机里校验当前状态和目标状态。

防越级流转的关键是每个动作都校验当前状态。比如完成任务前必须确认任务确实处于执行中；重新分配步骤前必须确认步骤还不是已完成、强制关闭或取消。面试时可以说：状态机的判断要靠数据库当前状态作为准入条件，必要时还可以用条件更新兜底，避免并发下两个请求都完成同一个任务。

### 3. 异常任务恢复怎么讲？

可背回答：

异常恢复不能简单把状态改回 IN_PROGRESS，要先判断异常发生在哪个阶段。如果任务还没操作库存，可以直接恢复或重新分配；如果库存已经锁定但任务没生成，需要释放锁定或重建任务；如果库存已经扣减但任务没完成，要看流水和活动记录决定是补任务状态、补流水，还是做反向库存移动/调整。

任务恢复需要同时看任务状态、步骤异常信息和库存流水。比如任务进入异常、需要审批或强制关闭时，要先看具体异常码和备注，再通过任务号反查库存活动，确认库存有没有被锁定、扣减、移动过，最后决定是恢复任务、释放锁定、补状态，还是做反向库存补偿。

## 六、定时任务与异步任务治理

### 1. 集群环境下定时任务有什么风险？怎么防重复？

可背回答：

集群环境下多个节点都会跑同一个定时任务，最大风险是重复拉 SFTP 文件、重复生成报表、重复处理订单、重复写库存或重复发消息。我的处理方式是给任务入口加 Redis 分布式锁，不同任务使用不同的业务锁 key；短任务可以设置固定过期时间，长任务可以用自动续期，执行完成后在 finally 中释放锁。

但我不会只依赖锁，因为锁失效或节点宕机时仍可能有重复执行。所以还要配任务状态和业务唯一键。异步任务会记录待执行、执行中、成功、失败和当前运行任务 ID；调度任务会保存执行历史；SFTP 订单同步这类链路会先把 CSV 落到 staging，失败时清理半成品数据，服务启动时再恢复卡住的导入任务。

### 2. 分布式锁过期时间怎么设置？

可背回答：

锁时间要根据任务性质定。短任务可以设置固定 leaseTime，比如 SKU 同步 600 秒，避免节点挂了锁永远不释放；长任务或无法准确预估时可以用 Redisson watchdog，比如订单同步 `leaseTime=-1`，让执行中的节点自动续期。`waitTime` 不能太长，否则请求线程或调度线程会堆积。

同时要有业务兜底：任务实例状态、文件处理状态、唯一键、失败清理和恢复任务。因为分布式锁解决的是“尽量同一时间只有一个执行者”，不是业务幂等的全部。

### 3. 文件解析一半失败怎么办？

可背回答：

大文件导入不要一次性读到内存，也不要解析一半就直接落正式业务表。项目里订单 SFTP 同步是 ingest 阶段：下载 CSV 后创建 INGESTING job，按 chunk 读取，比如每 1000 行落 staging；如果失败，会删除 partial rows，并把 job 标记 FAILED；如果服务重启，`recoverIngestingJobs()` 会恢复卡在 INGESTING 的任务，标失败并清理。

这种做法的好处是失败边界清楚。正式业务处理只消费完整的 INGESTED job，避免半个文件进入业务主表。

### 4. 报表或导出为什么适合异步？

可背回答：

报表一般数据量大、查询慢、还要生成文件。如果同步导出，HTTP 请求容易超时，也会占用 web 线程和内存。异步方式是用户提交任务后立即返回 taskId，后台生成文件，任务表记录状态、结果、失败原因、文件路径或下载地址，前端轮询或刷新状态。

异步任务状态模型可以复用：创建时是待执行，真正开始后是执行中，成功后保存结果，失败后保存失败原因。如果任务很长，还可以保存当前进度、总量、取消标记和运行实例信息，方便前端查询进度，也方便异常恢复。

## 七、Caffeine 本地缓存

### 1. 为什么选择 Caffeine 本地缓存？

可背回答：

Caffeine 适合缓存读多写少、变化频率低、对短时间不一致可接受的数据，比如客户配置、库位规则、作业策略、SFTP/API on-prem 配置。它是进程内缓存，不需要网络 IO，延迟比 Redis 更低，适合在高频接口里减少远程配置服务或数据库查询。

项目里的配置类缓存采用短 TTL 和容量上限，比如配置映射缓存 5 分钟、SFTP/API 这类 on-prem 配置缓存 10 分钟，并且缓存 key 会带上仓库维度，避免多仓配置串用。配置变更后还可以主动失效指定 key。

### 2. Caffeine 和 Redis 的区别？

可背回答：

Caffeine 是本地缓存，优点是访问快、实现简单、没有网络开销；缺点是多节点各有一份，天然存在不一致窗口，重启后缓存丢失。Redis 是分布式缓存，优点是多节点共享、可做锁和集中失效；缺点是有网络开销，Redis 故障会影响依赖它的链路。

所以我会把 Caffeine 用在“配置类、高频读、可短暂不一致”的数据上，把 Redis 用在“跨节点共享、分布式锁、幂等 key、任务状态”这类需要全局一致或跨实例协调的场景。比如配置读取适合 Caffeine，SFTP 任务锁和 running taskId 适合 Redis。

### 3. 多节点本地缓存不一致怎么办？

可背回答：

三层处理。第一，短 TTL 控制不一致窗口，比如项目里 5 分钟或 10 分钟过期。第二，提供主动失效接口，配置变更后调用 `clearCache(key)`。第三，如果要求更实时，可以通过 MQ/Redis pubsub 做失效广播，让每个节点收到消息后 invalidate。即使广播失败，短 TTL 仍然兜底。

面试时要强调：库存数量、订单状态这类强一致数据不适合放 Caffeine；配置类数据才适合。否则缓存延迟会直接造成库存错乱。

### 4. 缓存穿透、击穿、雪崩怎么答？

可背回答：

缓存穿透是查不存在的数据，每次都打到后端。可以做参数校验、缓存空值、布隆过滤器。配置表场景可以缓存空列表，但 TTL 要短，避免新增配置后长时间查不到。

缓存击穿是热点 key 过期后大量请求同时打后端。可以用 Caffeine 的 `cache.get(key, loader)` 避免同进程重复加载，也可以对热点 key 增加互斥加载或提前刷新。

缓存雪崩是大量 key 同时失效或缓存服务不可用。可以给 TTL 加随机抖动、分批预热、降级读取、限制并发加载。本地 Caffeine 还要关注 maximumSize，设置太小命中率低，太大占内存。

## 八、MySQL 与接口性能优化

### 1. 你做过哪些性能优化？

可背回答：

我做过的优化主要有四类。第一是查询条件收敛，比如报表和活动查询限制客户、时间范围、分页大小，避免无边界扫描；API 查询会设置默认分页，并限制最大 pageSize。第二是分页和聚合查询优化，根据是否有聚合条件选择普通去重查询或聚合查询。第三是批量查询替代循环查询，先收集一批 itemId，再一次性查锁定数量和预计入库。第四是并行化无依赖查询，比如分页结果和汇总数据可以并行查，减少整体接口耗时。

如果面试官追问 SQL，可以讲 `doc_inventory_lock` + `wms.doc_order` 的 cross-database JOIN：通过 `itemId IN (...) GROUP BY itemId` 一次性查出锁定数量，避免每个 SKU 单独查一次。

### 2. 慢 SQL 怎么定位？

可背回答：

先看链路日志和接口耗时，确认慢在数据库、远程调用还是文件生成。数据库慢再看慢 SQL 日志、执行计划和扫描行数。`EXPLAIN` 重点看 `type/key/rows/filtered/Extra`：有没有走索引、是不是全表扫、是否 Using temporary/filesort、rows 是否过大。然后结合业务条件判断索引是否合理。

以库存报表为例，常见过滤条件会围绕 `customerId/itemId/status/isolationId/lpId/locationId/lotNo`，如果查询经常按客户、状态、SKU、库位过滤，就适合设计组合索引。聚合报表如果必须 group by/having，就要先通过 where 收敛数据范围，再聚合，不能让 having 承担所有过滤。

### 3. 批量查询替代循环远程调用怎么讲？

可背回答：

循环调用的问题是 N+1：页面查 100 个 SKU，如果每个 SKU 查一次锁定数量和预计入库，就会有 200 次查询或远程调用，接口很容易超时。更好的做法是先把 itemId 去重，再用一条批量查询查出锁定数量，用另一条批量查询查出预计入库，最后在内存里按 itemId 映射回结果。

这个思路也适用于 Java 后端：先收集 IDs，批量查，转 Map，再组装返回。不要在 for 循环里 Feign 或 Mapper 调用。

### 4. 报表查询和在线接口查询有什么区别？

可背回答：

在线接口更关注低延迟和稳定返回，一般要限制 pageSize、避免复杂 group by、只查页面必要字段。报表查询更关注完整性和汇总能力，可能需要跨表 join、group by、having、导出文件，所以更适合异步或分页批处理。

项目里 `ActivityReportController` 对 API 返回做分页限制，避免一次拉太多导致内存溢出；SKU 库存报表 Provider 则单独封装为 report category，用 QueryEngine/Drizzle 做聚合和 summary。面试时可以说：报表不要直接复用在线列表接口无限导出，最好拆成异步任务或专门报表查询链路。

## 九、异步报表与文件处理

### 1. 异步报表任务表怎么设计？

可背回答：

核心字段包括：`taskId/userId/customerId/facilityId/reportType/queryParamHash/status/submitTime/startTime/endTime/resultFilePath/downloadUrl/errorMessage/retryCount/createdBy/updatedBy`。状态一般是 `PENDING/RUNNING/COMPLETED/FAILED/CANCELLED`。如果有进度，还可以保存 total/current。

项目里可以参考异步任务和调度历史的设计：任务状态里记录提交时间、开始时间、结束时间、结果和错误信息；调度历史记录模块、任务类型、执行时间、状态和异常。生产上如果报表结果要长期查询，建议 MySQL 持久化任务表，Redis 只放运行态和进度。

### 2. 如何避免大数据量 Excel/CSV OOM？

可背回答：

不要一次把所有数据查到内存再生成文件。方案是分页查询或游标流式读取，分批写 CSV/Excel；Excel 用 streaming writer，CSV 用 buffered writer；每批处理后及时释放对象；限制导出时间范围、最大行数和并发数。BFF 层也要限制 pageSize，避免页面接口把大数据一次塞进内存。

如果是异步导出，文件生成过程要有临时文件和最终文件区分。生成失败删除临时文件，成功后再写任务状态和下载地址。

### 3. 任务状态 SUCCESS 但文件丢了怎么办？

可背回答：

先查任务记录里的 filePath/downloadUrl，再查对象存储或文件系统是否存在；如果文件不存在但任务成功，说明“生成文件”和“更新状态”之间缺少最终一致性校验。修复上可以把任务状态分得更细：GENERATING、UPLOADING、COMPLETED；只有文件存在且可访问后才置 COMPLETED。排查时也要看文件清理任务是否误删、路径是否按 facility/customer 隔离、下载地址是否过期。

项目里 BFF 的报表 Controller 既有 API 数据返回，也有 Excel 下载 `koa-send`，这类同步下载更要限制范围；真正大报表建议沉到异步任务表。

## 十、SFTP、CSV/Excel 导入导出

### 1. SFTP 同步一般怎么设计？

可背回答：

完整流程是：定时任务触发 -> 分布式锁防重复 -> 连接 SFTP -> 列出待处理文件 -> 下载到本地临时目录 -> 校验文件名、格式和业务字段 -> 分批解析 -> 落 staging 或业务表 -> 记录成功/失败明细 -> 归档或重命名远端文件 -> 更新任务状态。失败时要记录文件名、行号、错误原因，支持重试或人工处理。

SKU 同步这类短任务会加固定过期时间的分布式锁，异步执行时恢复租户、仓库、应用和时区上下文，并更新任务状态。订单同步更偏 ingest 模式，CSV 按 chunk 落 staging，失败删除半成品数据，启动时恢复卡住的导入任务。

### 2. 部分成功、部分失败怎么处理？

可背回答：

要看业务要求。如果是强一致导入，比如订单主档，可能要求整文件失败回滚，避免半个订单进入系统。如果是 SKU 或基础资料同步，可以允许部分成功，但必须记录失败明细，包括行号、关键字段、失败原因、原始数据和批次号。用户看到的不是“导入失败”四个字，而是成功多少、失败多少、失败原因是什么。

项目里 SKU 同步有 batch cache 和 postProcessBatch 的批量创建/更新逻辑，失败明细可以对应 `SftpSyncDetail` 这类结构。订单同步更偏严格，失败会删除 partial rows，把 job 标 FAILED。

### 3. 同一个文件重复上传怎么防重复？

可背回答：

不能只靠文件名。比较稳的是业务唯一键 + 文件指纹 + 处理状态。文件维度可以用 remotePath/fileName/fileSize/lastModified/hash 形成唯一键；业务维度可以用订单号、订单行号、客户、仓库组合唯一键。处理前先查是否已处理或处理中；处理完成后归档/重命名远端文件；即使重复下载，落库时也要靠唯一键和幂等逻辑兜底。

如果文件名相同但内容变了，单靠文件名会误判，所以至少要加 size/mtime/hash。大文件 hash 成本高，可以下载后计算，或结合远端 mtime 和业务批次号。

## 十一、BFF 聚合接口

### 1. 什么是 BFF？为什么项目需要？

可背回答：

BFF 是 Backend For Frontend，核心是面向特定前端页面做接口聚合、字段适配、分页统一和异常统一。WMS 页面经常需要同时展示任务、库存、订单、客户、报表汇总，如果前端自己调多个后端接口，会有重复请求、字段拼装、分页结构不一致和错误处理分散的问题。

BFF 是 Koa/TypeScript 实现的中间层，负责把页面需要的数据聚合好，并统一响应结构、分页结构、字段适配和异常返回。有些报表入口既支持 API 数据返回，也支持 Excel 下载，还会做参数校验、分页限制以及对 BI/Kafka 的同步触发，这些都属于 BFF 适合做的适配层能力。

### 2. BFF 和 Java 后端职责边界是什么？

可背回答：

Java 后端负责核心业务规则和数据一致性，比如库存扣减、任务状态机、订单状态、事务、幂等；BFF 负责页面视角的聚合和转换，比如把多个后端结果拼成页面需要的结构、统一分页、字段名适配、下游错误包装。BFF 不应该直接改库存、绕过任务状态机，也不应该沉淀强业务规则，否则会形成两套业务逻辑。

比如库存一致性必须在 Java 后端的库存领域逻辑和数据库更新里保证，不能靠 BFF 判断“页面上还有库存”。BFF 可以做的是把库存汇总、锁定数量、预计入库等字段聚合给页面展示。

### 3. BFF 聚合多个接口时串行还是并行？

可背回答：

无依赖的查询应该并行，有依赖的才串行。比如报表页面里的分页数据和汇总数据互不依赖，就可以并行查；锁定数量和预计入库互不依赖，也可以并行查。这样可以减少总耗时。

但并行也要控制并发量，不能对每个 item 起一个 promise 去查数据库，这会变成另一种 N+1。正确方式是批量收集 itemIds，一次 SQL 查出结果，再组装。

### 4. BFF 如果变成大泥球怎么治理？

可背回答：

边界上要坚持 BFF 只做页面聚合，不做核心业务决策。结构上按 controller、service、provider/enricher 拆分；通用能力下沉到 QueryEngine、分页工具、统一响应；复杂查询封装成 provider，避免 controller 里堆 SQL。项目里的 SKU 库存统计就是 Provider + Enricher 模式，Controller 只负责入口和参数，不把所有查询逻辑写在一个方法里。

如果发现某段逻辑多个页面复用，或者涉及库存状态变更，就应该下沉到 Java 后端服务，而不是继续留在 BFF。

## 十二、消息中间件与最终一致性

### 1. 项目里哪些场景适合 MQ？

可背回答：

库存核心扣减这类强一致动作不适合完全异步，因为用户需要立即知道是否成功，且必须在事务里防止负库存。但库存变化后的通知、调整审批后的事件、报表发送、BI 同步、活动数据发送到 Kafka，这些适合 MQ。我的理解是：主链路先在本地事务里完成，事务提交后再把事件发给下游。

所以我的理解是：核心状态变更同步事务保证，外部通知和下游同步用 MQ 做最终一致。

### 2. 数据库提交和消息发送如何保证一致？

可背回答：

最怕两种情况：消息发了但数据库回滚，或者数据库提交了但消息没发。项目里一个常见做法是事务后发送，库存移动和调整审批都用了 `AfterCompletionExecutor`，等事务完成后再发事件，避免未提交数据被消费者看到。

更严格的方案是 Outbox 本地消息表：业务事务里同时写业务表和 outbox 表，后台任务扫描 outbox 发送 MQ，发送成功再标记 SENT，失败重试。消费者端再用业务唯一键或消息幂等表防重复消费。项目里有 `MessageIdempotent` 注解，支持用 header 组合 Redis 幂等 key，TTL 默认 30 分钟，可以作为消费端防重复的一种方式。

### 3. MQ 重复消费导致库存释放两次怎么办？

可背回答：

消费端必须幂等。释放库存时不能简单 `qty += releasedQty`，要先判断业务状态，比如该 orderId/orderItemLineId 的锁是否仍然 ACTIVE，或者释放记录是否已经处理。可以用业务唯一键 `orderId + orderItemLineId + eventType` 做幂等 key；如果是库存锁，释放可以通过删除或置 INACTIVE，重复释放时查不到 ACTIVE 锁就直接返回成功。

库存锁本身要有生效和失效状态，释放库存时要先判断当前锁是否还有效；如果已经释放过，再收到重复消息应该直接幂等成功。消息层还可以用业务唯一键做 Redis 幂等，避免同一条释放消息重复处理。

## 十三、Spring Boot / Spring Cloud / MyBatis-Plus

### 1. `@Transactional` 失效有哪些场景？

可背回答：

常见失效场景有：方法不是 public；同一个类内部自调用；异常被 catch 但没有抛出；默认只回滚 RuntimeException，受检异常没配置 rollbackFor；事务方法被 final/private 修饰导致代理不起作用；多线程里执行的逻辑不在原事务；数据库表不支持事务。

结合项目可以说：库存移动、库存锁定、调整审批都需要明确事务边界。事务里完成主表、流水、活动或调整历史；事务提交后再发事件。这样既保证数据库一致，又避免事务未提交就通知下游。

### 2. 参数校验和全局异常怎么做？

可背回答：

参数校验一般用 Bean Validation，比如 `@Valid`、`@NotNull`、`@NotBlank`，Controller 或 ApplicationService 入参先校验，业务异常用自定义 `BadRequestException` 携带错误码。全局异常处理用 `@ControllerAdvice` 或全局 handler，把异常转成统一响应，不把堆栈直接返回前端。

项目里库存锁定 `inventoryLockByOrder(@Valid InventoryLockByOrderCmd cmd)` 有入参校验；状态机和库存不足会抛 `BadRequestException` 或业务异常。BFF 层也有 `R.error/R.translatedError` 统一响应。

### 3. MyBatis-Plus 常用功能和项目里的例子？

可背回答：

MyBatis-Plus 常用功能包括实体映射、BaseMapper、LambdaQueryWrapper、分页、自动填充、逻辑删除、枚举和 JSON 字段处理。项目里常规 CRUD 可以用 MyBatis-Plus，但库存扣减这类并发敏感逻辑不能只依赖普通 update，而要写明确的条件更新 SQL，并判断影响行数。

我理解 MyBatis-Plus 适合常规 CRUD，但核心库存扣减这类并发敏感逻辑不能完全依赖 save/updateById，而要写明确 SQL，带上 `qty >= moveQty` 这样的业务条件，并判断影响行数。

### 4. Feign 调用失败怎么处理？

可背回答：

Feign 调用失败要区分超时、连接失败、下游 4xx/5xx、反序列化错误。处理方式包括设置合理超时、降级或 fallback、统一日志、traceId 透传、失败重试但限制重试次数，不能在事务里长时间调用远程服务。

面试时可以说：Feign 调用要有超时、日志、fallback 和 trace 透传。库存扣减这种强一致逻辑不建议在持锁或持事务时循环 Feign；如果必须调用，先批量查询、缩短事务，或者把外部通知放到事务后事件。

## 十四、DDD 分层与复杂业务抽象

### 1. 你怎么理解 DDD？

可背回答：

DDD 不是把包名改成 domain/application/infrastructure，而是把复杂业务规则放到领域模型和领域服务里，让应用服务负责编排流程，基础设施负责数据库、MQ、外部接口。它适合库存、订单、任务这种状态多、规则多、并发风险高的业务。

库存服务比较适合用 DDD 思路拆分：领域模型表达库存当前态和业务属性；领域服务处理库存移动、数量校验、单位换算、流水和活动；应用服务编排订单锁定、释放和外部服务调用；基础设施层负责数据库 SQL、MQ 和外部接口。这样面试时能讲清楚“规则在哪里、编排在哪里、技术实现在哪里”。

### 2. 应用服务和领域服务怎么区分？

可背回答：

应用服务偏用例编排，比如接收命令、查外部数据、调用多个领域服务、控制事务、返回 DTO。领域服务偏核心业务规则，比如库存如何移动、如何校验可用量、如何写活动和流水。

订单锁定编排更像应用服务：它负责释放旧锁、聚合订单行、计算锁定并分配回具体订单行。库存移动更像领域服务：它负责校验库存、单位换算、扣减原库存、生成新库存、写流水活动。拣货策略生成也偏应用服务，因为它要从多个外部服务拿数据，再交给领域逻辑计算建议。

### 3. DDD 会不会过度设计？

可背回答：

会，所以要看复杂度。简单 CRUD 没必要强行 DDD；但库存和任务这种业务，状态多、并发多、异常多、追踪多，如果都写在一个 Service 方法里，后期很难维护。判断边界可以看几个指标：是否有明确生命周期、是否有强业务不变量、是否需要事务一致性、是否经常被多个用例复用。库存就是典型领域，BFF 字段适配就不是领域层。

## 十五、AI Agent 工程化

### 1. 你简历里写 AI Agent，具体怎么讲不容易被质疑？

可背回答：

我会先说明这个项目不是 Java 后端，而是一个 AI Agent 工程化项目，技术栈是 Next.js/TypeScript 加 Go bridge。我参与和学习的重点不是模型算法，而是 Agent 运行时工程化：Thread/Turn/Run 的状态持久化、工具调用、长任务异步执行、工具权限控制、SQL 安全、防重复工具调用和审计。

比如 Agent 里会有任务入队、领取、心跳、完成、失败和过期恢复，和 Java 后端的异步任务队列很像；执行器会把任务标记为运行中，成功后保存结果，失败后保存错误并释放租约；高风险工具要有审批，执行过程要有审计。数据库工具还会校验只读权限，避免 Agent 执行写操作。

### 2. AI Agent 和普通 ChatBot 有什么区别？

可背回答：

普通 ChatBot 主要是问答，输入一段文本，输出一段文本。AI Agent 除了对话，还能规划步骤、调用工具、读写状态、处理长任务、根据工具结果继续推理，并且要有权限和审计。工程上 Agent 更像一个带状态机和工具系统的后台任务平台，而不是简单接口转发。

项目里的证据是：有 task queue、worker lease、heartbeat、recover stale jobs；有 bridge 控制协议传递 StepAssigned/StepResult；有 ApprovalGrant 和 AuditEvent；有 MySQL read-only provider 和 DB batching guardrail。这些都是 ChatBot 不一定需要，但 Agent 工程化必须考虑的。

### 3. Tool Calling 和权限控制怎么设计？

可背回答：

工具注册表至少要有工具名、描述、参数 schema、权限等级、是否需要审批、超时时间、执行环境、审计字段。模型只能提出工具调用，真正执行前由后端校验参数、权限和上下文。高风险工具，比如写数据库、执行 shell、访问内网、删除文件，必须二次确认或审批。

项目里 bridge 协议的 `ApprovalGrant` 有 `grant_id/lease_id/scope/issued_at/expires_at/approver_id`，说明审批不是一句“允许”，而是有作用域和有效期；`AuditEvent` 记录 `tool/args_hash` 等信息，用于审计。SQL 工具层还有只读权限校验和批量查询 guardrail。

### 4. SQL Guard 怎么设计？

可背回答：

第一层是账号权限，只给只读账号，并在连接时校验当前账号的授权。第二层是 SQL 语法限制，只允许单条 SELECT，拒绝 INSERT、UPDATE、DELETE 和 DDL。第三层是结果和字段控制，比如限制行数、脱敏手机号、邮箱、token。第四层是行为 guardrail，比如检测模型连续对同一模板做多次单值查询，提示改成批量 IN 查询。

这样即使模型生成危险 SQL，也会在工具执行前被拦截。

### 5. Agent 项目和 Java 后端能力有什么关系？

可背回答：

它不是 Java 项目，但工程问题和 Java 后端是相通的：任务状态持久化对应 Java 的异步任务表；worker lease 和 heartbeat 对应分布式任务调度；ApprovalGrant 对应权限审批；AuditEvent 对应操作审计；SQL Guard 对应安全网关；Provider 抽象对应策略模式或适配器模式。面试时我不会说“我用 Java 写了 Agent”，我会说“我理解并参与了 Agent 工程化能力，这些能力可以迁移到 Java 后端实现”。

## 十六、行为面试与项目复盘

### 1. 你遇到过最难的技术问题是什么？

建议讲库存一致性：

最难的是库存一致性，因为它同时涉及业务状态、并发、事务、UOM、流水和异常恢复。比如两个订单或任务同时操作同一批库存，如果只是先查库存再更新，就可能查到同一个可用数量，最后扣成负数。我们的处理是业务层先按状态、批次、锁定数量计算可用量，数据库层再用条件 UPDATE 原子扣减，并且影响行数为 0 就抛库存不足，整个事务回滚。同时写 `InventoryLog` 和 `InventoryActivity`，便于后续排查。

回答时不要只泛泛说“加锁”，要讲清楚业务层如何计算可用库存，数据库层如何用条件更新兜底，失败后如何回滚并通过流水追踪。

### 2. 你怎么保证上线质量？

可背回答：

我会从四块保证：第一，业务状态机校验，核心接口不能只靠前端限制；第二，事务和幂等，库存扣减、调整审批、任务完成都要防重复；第三，异常和日志，失败原因要能通过 taskId/orderId/inventoryId 查出来；第四，灰度和回滚，配置缓存有短 TTL 和 clearCache，异步任务有状态和失败记录。

上线前我会重点压测或联调高风险路径，比如库存并发扣减、SFTP 重复执行、报表大数据分页、任务重复完成。

### 3. 你的短板怎么回答？

建议这样说：

我目前的短板是对一些底层中间件源码和大规模架构经验还需要继续加强，比如 MQ 的高阶调优、数据库分库分表、跨区域一致性这些。但我在实际业务项目里比较重视把问题闭环：能从业务流程、表结构、事务、日志、异常恢复讲清楚，也愿意通过读源码和复盘不断补齐。最近我也在把 AI Agent 工程化、BFF 聚合和 WMS 领域建模这些经验系统整理成可复用的方法。

## 十七、简历风险点：面试官可能会核验

### 1. Kafka、RabbitMQ 到底项目里用了哪个？

建议真实回答：

项目里两类都能对应到场景，但不要说所有链路都深度负责。RabbitMQ 在库存调整审批事件里有明确代码，`AdjustmentService` 事务后发送 `RABBIT_MQ_INVENTORY_ADJUSTMENT_APPROVE_TOPIC`。Kafka 在 BFF 的 Activity Report Controller 里有发送 Pick Task detail to Kafka 的入口。我的掌握重点是 MQ 的使用场景、事务后发送、消费幂等、失败重试和最终一致性，不会把核心库存扣减设计成纯异步。

### 2. Redis 用在缓存、锁还是其他？

可背回答：

Redis 在项目里主要用在分布式锁、幂等和异步任务状态。分布式锁用于控制集群任务重复执行；异步任务会用 Redis 保存运行中的任务 ID、任务状态和进度；长任务还可以用 Redis 计数器和取消标记做进度查询与跨实例取消；MQ 消费幂等也可以用 Redis key 和 TTL 实现。

### 3. 慢 SQL 有没有具体例子？

可背回答：

可以讲 SKU 库存报表。原始风险是每个 SKU 分别查询锁定数量、预计入库和汇总，会变成 N+1。优化思路是先批量收集 itemIds，一次性查锁定数量并按 itemId 分组；预计入库也按 itemIds 批量查，最后在内存 Map 回填。另外报表查询可以根据是否有聚合条件选择简单查询或聚合查询，并把分页数据和汇总数据并行查询。

如果面试官问优化前后耗时，你没有真实数字就不要编，可以说“具体耗时要看当时压测/日志，我现在能明确讲的是优化手段和代码位置，没有必要虚报一个数字”。

### 4. BFF 是你写 Node/Koa 代码还是只参与讨论？

建议回答：

可以按实际说：BFF 是 Node/Koa/TypeScript 项目，我参与的是接口聚合设计和部分链路理解/实现，不把它说成 Java 后端。它解决的是前端多接口调用、分页结构不统一、字段适配和报表 API/Excel 返回问题。核心业务一致性仍在 Java 后端，例如库存扣减和任务状态机。

### 5. AI Agent 是生产项目还是学习项目？

建议回答：

说成“工程化实践/内部工具方向”更稳，不要包装成 WMS 生产核心链路。强调你能讲清楚它的任务队列、租约、审批、审计和 SQL 安全，并能把这些能力映射到 Java 后端实现。

## 十八、英文面试备用答案

### 1. Can you briefly introduce yourself?

I am a Java backend developer with experience in WMS-related systems. My main work focuses on inventory, outbound planning, warehouse task workflow, asynchronous jobs, reporting, and BFF integration. In the inventory area, I worked on inventory lock, movement, adjustment, and audit tracking. I care a lot about consistency, idempotency, transaction boundaries, and traceability, because inventory errors can directly affect warehouse operations.

### 2. How do you ensure inventory consistency?

We do it in multiple layers. At the business layer, we calculate available inventory based on status, lot, UOM, and existing active locks. At the database layer, we use conditional update to deduct inventory atomically, for example updating quantity only when `qty >= moveQty` and `baseQty >= moveBaseQty`. If the affected row count is zero, we treat it as insufficient inventory or concurrent conflict and roll back the transaction. We also write inventory logs and activity records for auditing and recovery.

### 3. What is the role of BFF in your project?

BFF is used to aggregate backend data for frontend pages, normalize pagination and response formats, adapt fields, and reduce repeated frontend requests. Core business rules such as inventory deduction and task state transition still stay in Java backend services. The BFF should not bypass backend consistency rules.

### 4. What is the difference between an AI Agent and a ChatBot?

A ChatBot mainly returns text responses, while an AI Agent can keep runtime state, call tools, execute long-running tasks, handle approvals, and record audit events. In our Agent project, the runtime includes task queues, worker leases, heartbeat, approval grants, audit events, and SQL safety guardrails.

## 十九、最值得优先背的 20 个问题

### 1. 请做一个 2-3 分钟自我介绍

我主要做 Java 后端开发，项目经验集中在 WMS 仓储系统。这个项目里我重点参与库存核心链路、出库计划与拣货策略、统一任务模型、异步任务和报表链路，也参与过 BFF 聚合和 AI Agent 工程化相关能力。库存这块我比较熟，能讲清楚库存主表、锁定表、流水表、活动表、条件扣减 SQL 和异常恢复。比如库存移动不是简单改数量，而是先校验可用库存和 UOM，再用 `qty >= moveQty` 的条件 UPDATE 防并发，成功后写流水和活动，事务提交后再发事件。

自查依据（面试不主动说）：`InventoryMoveService.java`、`InventoryMapper.java`、`InventoryLog.java`、`InventoryActivity.java`。

### 2. 你负责的库存核心链路具体包括哪些？

可以概括为库存锁定、占用/释放、移动、调整和追踪。锁定解决“这批库存被哪个订单预留”，移动和扣减解决“库存从哪里转到哪里、数量怎么变化”，调整解决“经过审批的库存修正”，流水和活动解决“后续能不能查清楚为什么变了”。我重点关注的不是单个接口，而是库存从订单计划、锁定、拣货、移动、调整到流水可追溯的完整链路。

### 3. 库存锁定、占用、扣减有什么区别？

锁定是计划层预留，记录订单行需要多少库存；占用是业务语义，表示这部分库存不能再被其他订单使用；扣减是真正修改库存当前态。锁定一般会有生效和失效状态，扣减则必须通过数据库条件更新来保证当前数量足够时才修改。

### 4. 如何避免库存被重复占用？

业务层计算可用库存时要扣掉已有生效锁定，按 SKU、货权、批次、货品类型、客户等维度收敛。重新锁定时先释放原订单行锁定，再按库存维度聚合并分配回原订单行。数据库层还要靠唯一约束或幂等键兜底，比如订单号、订单行号和 SKU，避免重复生成锁定记录。

### 5. 两个订单同时占用同一批库存怎么防止超卖？

不能只靠“先查库存”。先查只是业务预判，最终扣减必须走数据库原子条件更新，也就是在更新条件里带上“当前数量大于等于本次扣减数量”。如果两个请求并发扣同一行，数据库只会让满足条件的一方成功，失败方影响行数为 0，然后按库存不足或并发冲突回滚。

### 6. 库存流水有什么作用？是否允许修改？

流水用于审计、对账和问题恢复，不建议修改或删除。流水要记录变更前后数量和关键库存快照，活动记录要记录动作类型、来源/目标容器、来源/目标库位、来源/目标状态、关联任务和订单。发现问题应通过补偿或调整新增记录，而不是改历史记录。

### 7. 库存移动和库存调整有什么区别？

移动是库存从一个位置、容器或状态转到另一个位置、容器或状态；调整是审批后的库存修正，可能调整数量、状态、货权、批次、库位、LP 等。移动强调库存实体的转移，调整强调有审批、有原因、有历史，很多调整底层可以复用移动能力，但业务语义不同。

### 8. Order Plan、Pick Suggest、Pick Task 分别是什么？

Order Plan 是出库计划，承载订单和拣货配置；Pick Suggest 是系统基于库存锁定、客户规则、库位/VLG 限制、批次和 UOM 算出的拣货建议；Pick Task 是现场执行任务，有状态、步骤、分配和异常。我的理解是：先有计划和锁定，再有系统建议，最后才落到现场任务执行。

### 9. 拣货策略一般考虑哪些因素？

订单计划、库存锁定、库存状态、库位/VLG 限制、客户规则、商品 UOM、批次效期、优先库位和是否重建。比如有些客户只能从指定库区拣货，有些商品要按效期先出，有些场景要优先同一 VLG 或指定库位，这些都会影响最终建议。

### 10. 为什么要抽象统一任务模型？

因为 Pick、Pack、Stage、Load、PutAway、Replenishment 等现场作业都有共同生命周期：创建、分配、执行、异常、完成、取消、历史追踪。统一模型可以复用状态机、分配、异常和看板能力，不同任务再保留自己的业务明细。

### 11. 任务状态机怎么设计？

状态流转必须在后端控制。任务一般会有新建、执行中、异常、需要审批、完成、强制关闭、取消等状态。只有新建任务才能开始，只有执行中的任务才能正常完成，完成、强制关闭和取消这类终态不能再重新执行或重新分配。

### 12. 如何避免任务重复执行和越级流转？

第一，状态机校验当前状态和目标状态；第二，必要时用数据库条件更新，确保只有当前状态符合预期才允许修改；第三，库存操作要幂等，重复完成不能重复扣减；第四，异常状态必须先恢复或审批。库存活动里也要带上任务信息，方便后续追踪任务和库存变化是否一致。

### 13. 定时任务在集群环境下如何防止重复执行？

用 Redis 分布式锁 + 任务状态 + 业务唯一键。分布式锁防止多个节点同一时间执行同一个任务；任务状态记录当前是待执行、执行中、完成还是失败；业务唯一键防止锁失效后重复处理同一个文件、订单或报表请求。对于文件导入，还可以先落 staging，启动时恢复卡住的任务。

### 14. 异步报表导出怎么设计？

用户提交任务后返回 taskId，后台分页或流式生成文件，任务状态记录待执行、执行中、完成、失败，成功保存文件地址，失败保存错误原因。大数据量不要同步 HTTP 导出，还要限制单次数据量、导出范围和并发数。

### 15. Caffeine 本地缓存解决了什么问题？

解决高频配置查询的网络和数据库开销。项目里 `ConfigurationMapCacheUtil` 用 5 分钟 TTL、最大 10000 缓存配置 map；`OnPremConfigService` 用 10 分钟 TTL、最大 100 缓存 SFTP/API 配置，并把 facilityId 放进 cache key。适合缓存客户配置、库位规则、作业策略，不适合缓存库存数量和订单状态。

### 16. Caffeine 多节点不一致怎么处理？

短 TTL 控制不一致窗口，配置变更时主动 `clearCache(key)`，需要更实时可以做 Redis pub/sub 或 MQ 失效广播。即使广播丢了，TTL 也会兜底。面试时要强调：本地缓存用于可短暂不一致的配置，不用于强一致业务数据。

### 17. 你做过哪些慢 SQL 或接口性能优化？

可以讲报表链路：限制时间范围和 pageSize，避免无边界查询；根据条件选择简单查询或聚合查询；分页结果和汇总数据并行查询；把 itemIds 批量收集，一次性查询锁定数量和预计入库，避免 N+1。

### 18. BFF 聚合接口的职责边界是什么？

BFF 负责页面聚合、字段适配、分页统一和异常包装，不负责库存扣减、任务状态机这种核心业务规则。库存一致性仍然应该放在 Java 后端和数据库事务里保证。如果某段逻辑被多个页面复用，或者涉及状态变更，就应该下沉后端，而不是留在 BFF。

### 19. AI Agent 工程化里 Tool Calling 和权限控制怎么设计？

工具需要注册名称、参数 schema、权限等级、是否审批、超时和审计字段；模型只能提出工具调用，后端校验后执行。高风险工具要审批，执行过程要审计。Agent 项目里 `ApprovalGrant` 有 scope 和过期时间，`AuditEvent` 记录工具和参数 hash；MySQL provider 只允许 `USAGE/SELECT/SHOW VIEW`；DB batching guardrail 会阻止模型重复单值查询，要求改批量查询。

### 20. 你认为项目中技术难度最高的地方是什么？

我会讲库存一致性。难点不是一个 SQL，而是多层一致：订单锁定不能重复、任务执行不能重复、库存扣减不能负数、UOM 换算不能产生非法数量、主表和流水要同事务、事务后消息不能提前发、异常后要能通过流水和活动恢复。回答时我会把它拆成业务层可用库存计算、数据库层条件扣减、事务内流水追踪、事务后事件通知和异常补偿几个点来讲。
