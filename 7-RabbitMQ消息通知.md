---
tags:
  - RabbitMQ
  - Outbox
  - 消息队列
  - 分布式一致性
  - 幂等
  - safety-loop
---
# RabbitMQ 消息通知：加了 MQ，消息就一定不丢吗？

> 如果用户提交一条隐患后，系统有给相关人员发通知等需求该怎么办？最直接的做法是在同一个接口里把通知也写完——**可要是业务存成功了、通知发失败了呢？**
> 这篇是我在 SafetyLoop 里把这条链路做出来之后的复盘。交换机是什么、Outbox 表有哪些字段、Relay 为什么要租约、Confirm 和 Return 差在哪、幂等键为什么不能只用 eventId。

## 一、通知能不能直接写在业务接口里？

推一遍就出问题了：

| 步骤 | 发生了什么 |
|---|---|
| 1 | 用户提交隐患，数据库保存成功 |
| 2 | 接口继续跑通知逻辑 |
| 3 | 通知逻辑抛异常 |
| 4 | 用户看到接口报错，可隐患其实已经存进去了 |

结果就是：业务状态和用户感知不一致；用户以为失败又点一次，还可能产生重复数据。

还有个反向的坑：如果先发通知、再存库，事务回滚后通知已经发出去了，别人收到的是一条不存在的隐患。

**所以主业务和通知必须解耦。** 但"解耦"只是第一步，真正麻烦的是：分开了，怎么保证通知一定发得出去。

## 二、解耦之后，链路长什么样

先看真实的一套：

```text
HazardServiceImpl（业务事务内）
      └─ 插一行 outbox_event          ← 只写 MySQL，不发 MQ
                ↓  OutboxRelay 定时扫（每 5s）
      claimBatch：领一批 → 置 PROCESSING + 租约 120s
                ↓
      convertAndSend(safetyloop.hazard.exchange, routingKey = eventType)
                ↓  等 Publisher Confirm（超时 8s）+ 查 Return
      markSent → status = 1
                ↓
      notification.queue（绑定 hazard.#）
                ↓  @RabbitListener
      NotificationService.handleEvent → 写 notify_record
                ↓  消费失败重试 3 次
      仍失败 → default-requeue-rejected=false → safetyloop.dlx → notification.dlq
```

| 组件 | 项目里的名字 | 干什么 |
|---|---|---|
| 业务交换机 | `safetyloop.hazard.exchange`（Topic） | 按事件类型路由 |
| 通知队列 | `notification.queue` | 绑定 `hazard.#`，五种事件都进来 |
| 死信交换机 | `safetyloop.dlx`（Direct） | 收尸 |
| 死信队列 | `notification.dlq`，routing key `notification.dead` | 人工排查的地方 |
| 消息转换器 | `Jackson2JsonMessageConverter(ObjectMapper)` | JSON 收发，和项目统一的 Jackson 配置一致 |

用 JSON 而不是 Java 序列化，就一个理由：**出问题时能用眼睛看。** 在管理台点开消息，看到的是能读的 JSON，不是一串乱码。

## 三、为什么不是"存完库就直接发消息"

这是这类功能最容易踩的一脚：数据库和 MQ 是两套系统，**没有共同的事务**。

| 做法 | 出问题的时候 |
|---|---|
| 先存库、再发 MQ | 存库成功、发消息失败 → 数据有，通知永远没有 |
| 先发 MQ、再存库 | 消息已发出、事务回滚 → 通知指向一条不存在的隐患 |
| 想用同一个事务包住两边 | 包不住，MQ 不在你的数据库事务里 |

**Transactional Outbox 的思路：把"要发消息"这件事先当成一条数据，和业务数据写进同一个 MySQL 事务。**

```text
BEGIN
  ├─ 保存 hazard（状态、乐观锁 version）
  ├─ 写 hazard_flow / inspect_record / audit_log
  └─ 插一行 outbox_event（payload 是完整事件的 JSON）
COMMIT
```

事务提交 → 业务数据和事件都在；事务回滚 → 一起没。**"想发但没记下来"这种状态，从根上就不存在了。**

### 3.1 那个 `MANDATORY` 不是随便写的

```java
@Transactional(propagation = Propagation.MANDATORY, rollbackFor = Exception.class)
public void append(HazardEvent event) { ... }
```

`MANDATORY` 的意思是：**必须已经有一个事务，我要加入它**。没有外层事务就直接抛异常。

为什么定这么死：

| 如果改成 | 会发生什么 |
|---|---|
| `REQUIRED`（默认） | 在事务外被调用时，它自己开一个新事务并提交 → 业务回滚了，事件还在，通知照发 |
| `REQUIRES_NEW` | 更糟，强制独立提交 |

所以这一行注解是在替我做守卫：**谁想在业务事务外面偷写一条事件，运行期直接炸。**

### 3.2 `outbox_event` 的每个字段都是为某个问题准备的

| 字段 | 为什么需要 |
|---|---|
| `event_id`（唯一索引） | 同一件事只产生一条事件；同时拿去做 RabbitMQ 的 `messageId`，排查时能从 MQ 追回业务 |
| `status` 0/1/2/3 | 0 待发送、1 已发送、2 失败终止、3 处理中 |
| `retry_count` + `next_retry_at` | 退避重试：没到时间的记录不许被扫走 |
| `locked_until` | 租约，防止两个 Relay 同时发同一条 |
| `last_error` | 出事了要看得到原因，不能只留一个"失败" |
| `idx_outbox_poll(status, next_retry_at, id)` | 扫描走索引，不用全表扫着锁 |
| `idx_outbox_lease(status, locked_until)` | 回收过期租约时也走索引 |

**表设计不是"够用就行"，是每个字段都能对着一个失败场景讲一句。**

## 四、Relay 为什么要租约？多实例会不会重发？

Relay 是 `@Scheduled(fixedDelay = poll-interval-ms)` 的轮询任务，一次领 `batch-size` 条。

领取那一步在**一个短事务**里干完：

```sql
SELECT * FROM outbox_event
WHERE (status = 0 AND next_retry_at <= NOW())
   OR (status = 3 AND (locked_until IS NULL OR locked_until < NOW()))
ORDER BY id LIMIT #{limit}
FOR UPDATE SKIP LOCKED
```

```java
// 同一事务内紧接着把状态推成 PROCESSING，并写租约
int updated = mapper.markProcessing(ids, now.plusSeconds(leaseSeconds));
if (updated != ids.size()) throw new IllegalStateException("Outbox 批量领取失败");  // 一条不对就整体回滚
```

| 场景 | 没有租约会怎样 | 有租约怎样 |
|---|---|---|
| 两个 Relay 同时扫 | 同一条被发两次 | `SKIP LOCKED` 跳过别人锁着的行 |
| Relay 发到一半被 kill | 那条永远停在"处理中"，再也没人管 | 租约到期后被当成可领取，自动接上 |
| 连"标记失败"都写不进库 | 状态和事实对不上 | 保持 PROCESSING，等租约回收 |

> **租约不是锁死，是"我占用一段时间，超时就当我不存在"。** 崩溃自愈靠的就是这句。

## 五、发出去了就算成功吗？Confirm 和 Return 是两件事

| 机制 | 回答的问题 | 项目里怎么开 |
|---|---|---|
| Publisher Confirm | Broker 到底收没收到 | `publisher-confirm-type: correlated` |
| Publisher Return | 收下了，但有没有路由到队列 | `publisher-returns: true` + `template.mandatory: true` |

代码里的判断顺序（`OutboxRelay.publishAndConfirm`）：

```java
CorrelationData cd = new CorrelationData(event.eventId());   // 拿 eventId 做关联
rabbitTemplate.convertAndSend(HAZARD_EXCHANGE, event.eventType(), event,
        msg -> { msg.getMessageProperties().setDeliveryMode(PERSISTENT);
                 msg.getMessageProperties().setMessageId(event.eventId()); return msg; }, cd);

Confirm confirm = cd.getFuture().get(confirmTimeoutMs, MILLISECONDS);
if (!confirm.isAck()) throw new IllegalStateException("RabbitMQ NACK: " + confirm.getReason());
if (cd.getReturned() != null) throw new IllegalStateException("RabbitMQ 消息未成功路由...");
// 只有 ACK=true 且 Return=null，才 markSent
```

**关键点：ACK 只代表 Broker 接了，不代表有队列收。** routing key 写错时，Confirm 照样 ACK——对 Broker 来说它确实收到了一条消息，只是没地方送。没有 `mandatory` + Return，这条消息就静悄悄没了，而你的表上写着"已发送"。

## 六、失败之后：退避、上限、死信

| 环节 | 配置 | 行为 |
|---|---|---|
| Outbox 重试 | `max-attempts: 10`，退避 2/4/8/16/32/60 秒（封顶 60） | 到 10 次 → `status=2` 失败终止，等人看 |
| 消费端重试 | `retry.max-attempts: 3`，1s 起、×2.0、上限 10s | 3 次仍失败 |
| 拒绝后是否回原队列 | `default-requeue-rejected: false` | 不回去，走 DLX |
| 死信 | `x-dead-letter-exchange=safetyloop.dlx`，routing key `notification.dead` | 落 `notification.dlq` |

`default-requeue-rejected: false` 这条很关键：设成 `true` 的话，一条永远处理不了的消息会在队列里原地打转，CPU 全花在重试同一条坏消息上，真正的消息排在后面。

**重试不是越多越好，是要分清"等一等会好"和"再等也不会好"。**

## 七、重复消费：幂等键不能只写 eventId

重复是必然的，不是意外：

| 步骤 | 发生什么 |
|---|---|
| 1 | 消费者写完数据库 |
| 2 | 还没来得及 ACK，进程挂了 |
| 3 | Broker 发现没确认，重新投递 |
| 4 | 同一条消息被处理第二次 |

我在三个层次上各放了一道闸：

| 层次 | 键 | 防什么 |
|---|---|---|
| Outbox | `outbox_event.event_id` 唯一索引 | 一次业务不产生两条事件 |
| MQ | `messageId = eventId` | 排查时能从消息追回业务记录 |
| 通知落库 | `notify_record.biz_key` 唯一索引 | 同一事件、同一个人只收一条通知 |

`biz_key` 的取值是 `eventId + ":" + receiverId`，插入用 `INSERT ... ON DUPLICATE KEY UPDATE`。

**为什么必须带 receiverId**：一条隐患派发事件要通知好几个人（项目经理、班组长、上报人）。只用 eventId 去重，结果是第一个人收到通知，后面几个人全被"去重"掉了——**消息没丢，人丢了**。

## 八、消费端其实很短，但有两个讲究

```java
@RabbitListener(queues = RabbitMQConfig.NOTIFICATION_QUEUE)
public void consume(HazardEvent event) {
    notificationService.handleEvent(event);   // 不 catch，不吞异常
}
```

1. **不 catch 吞异常。** 吞了就等于告诉 Broker"我处理好了"，消息直接删掉，而通知根本没发出去。
2. **业务判断全在 Service 里。** 五种事件（`hazard.dispatched` / `rectified` / `rejected` / `closed` / `overdue`）各自决定：通知谁、标题写什么、点进去跳哪条隐患。

`handleEvent` 自己也是 `@Transactional` 的：通知记录和"这次处理完了"在同一个事务里，不会出现"记了通知但没处理完"。

## 九、这一块踩过 / 差点踩的坑

| 现象                             | 原因                               | 处理                              |
| ------------------------------ | -------------------------------- | ------------------------------- |
| 在业务事务外调 `append` 直接抛异常         | `MANDATORY` 不给开新事务               | 这是设计意图；改回 `REQUIRED` 就会漏事件      |
| `markSent` 更新了 0 行并抛错          | SQL 限定 `AND status = 3`，状态已被租约回收 | 逼着我看状态机，而不是静默写入                 |
| 一批里有一条 `eventId` 和 payload 对不上 | MQ 消息和库里事件不一致                    | Relay 里显式比对，不一致直接拒绝，不带着错数据往下走   |
| 点通知没跳到对应隐患                     | 后端给的跳转地址和前端路由没对上                 | 通知 `type` 要映射到具体路由，不能只存个文案      |
| 前端通知中心的接口导出、组件引用对不上            | 加了新接口没同步                         | 以 `docs/04-接口契约.md` 为准，先改契约再改代码 |

## 十、这次真正改变的认知

| 以前以为 | 现在知道 |
|---|---|
| 用 MQ 就是"把消息发出去" | 是"保证一件事最终被正确的人处理，且只处理一次" |
| 开了 Confirm 就安全了 | Confirm 管到达、Return 管路由、ACK 管消费、biz_key 管重复，四件事各管一段 |
| 失败就重试，一直重试总能好 | 永久失败要终止、要落 DLQ、要有人看 |
| Outbox 是 MQ 的替代品 | Outbox 只是补"数据库和 MQ 之间那道缝"，MQ 该有的问题它一个都替不了 |

> **复习口诀：事务保证事件有记录 → Relay 负责转发 → Confirm 确认 Broker 到达 → Return 关注路由失败 → 消费重试有上限 → DLQ 收尸 → biz_key 防重复。**


**如果 RabbitMQ 挂 30 分钟再起来，你的系统会丢消息吗？** 

