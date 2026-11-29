![image.png](assets/Kafka设计原理-1.png)

# 1.**Kafka核心总控制器Controller**

在Kafka集群中会有一个或者多个broker，其中有一个broker会被选举为控制器（Kafka Controller），它负责管理整个集群中所有分区和副本的状态。

## **1.1 Controller选举机制**

在kafka集群启动的时候，会自动选举一台broker作为controller来管理整个集群，选举的过程是集群中每个broker都会尝试在zookeeper上创建一个 **/controller 临时节点**，zookeeper会保证有且仅有一个broker能创建成功，这个broker就会成为集群的总控器controller。

当这个controller角色的broker宕机了，此时zookeeper临时节点会消失，集群里其他broker会一直监听这个临时节点，发现临时节点消失了，就竞争再次创建临时节点，就是我们上面说的选举机制，zookeeper又会保证有一个broker成为新的controller。

核心控制器的选举过程通常是分布式的，集群中的节点会竞争成为新的核心控制器。

这个机制有助于Kafka集群的高可用性和容错性，因为即使核心控制器节点发生故障，集群也可以迅速恢复，并确保消息传递服务的连续性。

---

具备控制器身份的broker需要比其他普通的broker多一份职责，具体细节如下：

1.  **领导者选举**：核心控制器负责监控每个分区的领导者（leader）的状态，并在领导者失效时触发新的领导者选举。这确保了每个分区都有一个活跃的领导者，可以处理读写请求。
2.  **分区分配和再平衡**：当新的消费者加入或离开消费者组时，核心控制器负责协调和执行分区的重新分配（rebalancing）。这确保了每个消费者获得一些分区以处理数据，同时负载在消费者之间均衡分布。
3.  **元数据管理**：核心控制器维护Kafka集群的元数据信息，包括主题（topics）、分区、副本（replicas）等。这些元数据对于客户端和其他Kafka组件的正常运行至关重要。
4.  **集群健康监控**：核心控制器负责监控Kafka集群的健康状态。它检测到分区领导者的失效、副本同步的延迟或不一致以及其他潜在的问题，并采取相应的措施来恢复集群的正常运行。
5.  **故障恢复**：如果核心控制器本身出现故障或不可用，它的职责还包括自我恢复。这可能涉及到重新选举新的核心控制器，以确保集群的连续性运行。

总之，核心控制器是Kafka集群中一个非常重要的组件，它负责协调和管理集群的各个方面，包括分区的领导者选举、分配、元数据管理、健康监控和故障恢复。它的职责是确保Kafka集群的高可用性、稳定性和一致性，以提供可靠的消息传递服务。

​  

# 2.**Partition(分区)副本**

## 2.1 **Partition副本选举Leader机制**

controller感知到分区leader所在的broker挂了(controller监听了很多zk节点可以感知到broker存活)，controller会从ISR列表(参数unclean.leader.election.enable=false的前提下)里挑第一个broker作为leader(第一个broker最先放进ISR列表，可能是同步数据最多的副本)，如果参数unclean.leader.election.enable为true，代表在ISR列表里所有副本都挂了的时候可以在ISR列表以外的副本中选leader，这种设置，可以提高可用性，但是选出的新leader有可能数据少很多。

副本进入ISR列表有两个条件：

1.  副本节点不能产生网络分区，必须能与zookeeper保持会话以及跟leader副本网络连通
2.  副本能复制leader上的所有写操作，并且不能落后太多。(与leader副本同步滞后的副本，是由 replica.lag.time.max.ms 配置决定的，超过这个时间都没有跟leader同步过的一次的副本会被移出ISR列表)

## **2.2 消费者消费消息的offset记录机制**

每个consumer会定期将自己消费分区的offset提交给kafka内部topic：**\_\_consumer\_offsets**，提交过去的时候，**key是consumerGroupId+topic+分区号，value就是当前offset的值**，kafka会定期清理topic里的消息，最后就保留最新的那条数据

因为\_\_consumer\_offsets可能会接收高并发的请求，kafka默认给其**分配50个分区**(可以通过offsets.topic.num.partitions设置)，这样可以通过加机器的方式抗大并发。

通过如下公式可以选出consumer消费的offset要提交到\_\_consumer\_offsets的哪个分区

公式：**hash(consumerGroupId) % \_\_consumer\_offsets主题的分区数**

  

## 2.3 **消费者Rebalance机制**

rebalance就是说如果消费组里的消费者数量有变化或消费的分区数有变化，kafka会重新分配消费者消费分区的关系。比如consumer group中某个消费者挂了，此时会自动把分配给他的分区交给其他的消费者，如果他又重启了，那么又会把一些分区重新交还给他。

**注意：**rebalance只针对subscribe这种不指定分区消费的情况，如果通过assign这种消费方式指定了分区，kafka不会进行rebanlance。

如下情况可能会触发消费者rebalance

1.  消费组里的consumer增加或减少了
2.  动态给topic增加了分区
3.  消费组订阅了更多的topic

rebalance过程中，消费者无法从kafka消费消息，这对kafka的TPS会有影响，如果kafka集群内节点较多，比如数百个，那重平衡可能会耗时极多，所以应尽量避免在系统高峰期的重平衡发生。

​  

## 2.4 **消费者Rebalance分区分配策略：**

主要有三种rebalance的策略：range、round-robin、sticky。

Kafka 提供了消费者客户端参数partition.assignment.strategy 来设置消费者与订阅主题之间的分区分配策略。**默认情况为range分配策略**。

假设一个主题有10个分区(0-9)，现在有三个consumer消费：

**range策略**就是按照分区序号排序，假设 n＝分区数／消费者数量 = 3， m＝分区数%消费者数量 = 1，那么前 m 个消费者每个分配 n+1 个分区，后面的（消费者数量－m ）个消费者每个分配 n 个分区。

比如分区0~3给一个consumer，分区4~6给一个consumer，分区7~9给一个consumer。

**round-robin策略**就是轮询分配，比如分区0、3、6、9给一个consumer，分区1、4、7给一个consumer，分区2、5、8给一个consumer

**sticky策略**初始时分配策略与round-robin类似，但是在rebalance的时候，需要保证如下两个原则。

1）分区的分配要尽可能均匀 。

2）分区的分配尽可能与上次分配的保持相同。

当两者发生冲突时，第一个目标优先于第二个目标 。这样可以最大程度维持原来的分区分配的策略。

比如对于第一种range情况的分配，如果第三个consumer挂了，那么重新用sticky策略分配的结果如下：

consumer1除了原有的0~3，会再分配一个7

consumer2除了原有的4~6，会再分配8和9

​  

**Rebalance过程如下**

当有消费者加入消费组时，消费者、消费组及组协调器之间会经历以下几个阶段。

![image.png](assets/Kafka设计原理-2.png)

**第一阶段：选择组协调器**

**组协调器GroupCoordinator**：每个consumer group都会选择一个broker作为自己的组协调器coordinator，负责监控这个消费组里的所有消费者的心跳，以及判断是否宕机，然后开启消费者rebalance。

consumer group中的每个consumer启动时会向kafka集群中的某个节点发送 FindCoordinatorRequest 请求来查找对应的组协调器GroupCoordinator，并跟其建立网络连接。

**组协调器选择方式**：

consumer消费的offset要提交到\_\_consumer\_offsets的哪个分区，这个分区leader对应的broker就是这个consumer group的coordinator

**第二阶段：加入消费组****JOIN GROUP**

在成功找到消费组所对应的 GroupCoordinator 之后就进入加入消费组的阶段，在此阶段的消费者会向 GroupCoordinator 发送 JoinGroupRequest 请求，并处理响应。然后GroupCoordinator 从一个consumer group中选择第一个加入group的consumer作为leader(**消费组协调器**)，把consumer group情况发送给这个leader，接着这个leader会负责制定分区方案。

**第三阶段（ SYNC GROUP)**

consumer leader通过给GroupCoordinator发送SyncGroupRequest，接着GroupCoordinator就把分区方案下发给各个consumer，他们会根据指定分区的leader broker进行网络连接以及消息消费。

​  

# 3.生产者消息发布机制

**1、写入方式**

producer 采用 push 模式将消息发布到 broker，每条消息都被 append 到 patition 中，属于顺序写磁盘（顺序写磁盘效率比随机写内存要高，保障 kafka 吞吐率）。

**2、消息路由**

producer 发送消息到 broker 时，会根据分区算法选择将其存储到哪一个 partition。其路由机制为：

1\. 指定了 patition，则直接使用； 2. 未指定 patition 但指定 key，通过对 key 的 value 进行hash 选出一个 patition 3. patition 和 key 都未指定，使用轮询选出一个 patition。

**3、写入流程**

![image.png](assets/Kafka设计原理-3.png)

1.  producer 先从 zookeeper 的 "/brokers/.../state" 节点找到该 partition 的 leader
2.  producer 将消息发送给该 leader
3.  leader 将消息写入本地 log
4.  followers 从 leader pull 消息，写入本地 log 后 向leader 发送 ACK
5.  leader 收到所有 ISR 中的 replica 的 ACK 后，增加 HW（high watermark，最后 commit 的 offset） 并向 producer 发送 ACK

# 4.**HW与LEO详解**

HW俗称高水位，HighWatermark的缩写，取一个partition对应的**ISR中最小的LEO(****log-end-offset****)作为HW**，consumer最多只能消费到HW所在的位置。另外每个replica都有HW,leader和follower各自负责更新自己的HW的状态。对于leader新写入的消息，consumer不能立刻消费，leader会等待该消息被所有ISR中的replicas同步后更新HW，此时消息才能被consumer消费。这样就保证了如果leader所在的broker失效，该消息仍然可以从新选举的leader中获取。对于来自内部broker的读取请求，没有HW的限制。

下图详细的说明了当producer生产消息至broker后，ISR以及HW和LEO的流转过程：

![image.png](assets/Kafka设计原理-4.png)

由此可见，Kafka的复制机制既不是完全的同步复制，也不是单纯的异步复制。事实上，同步复制要求所有能工作的follower都复制完，这条消息才会被commit，这种复制方式极大的影响了吞吐率。而异步复制方式下，follower异步的从leader复制数据，数据只要被leader写入log就被认为已经commit，这种情况下如果follower都还没有复制完，落后于leader时，突然leader宕机，则会丢失数据。而Kafka的这种使用ISR的方式则很好的均衡了数据不丢失（**消息还是会丢失**）以及吞吐率。再回顾下消息发送端对发出消息持久化机制参数acks的设置，我们结合HW和LEO来看下acks=1的情况

**结合HW和LEO看下 acks=1的情况**

# ![image.png](assets/Kafka设计原理-5.png)

**对于 Kafka 中的 acks 参数和 min.insync.replicas 参数，它们的关系通常是这样的**

**acks** 控制的是需要确认成功的副本数量。

**min.insync.replicas** 控制的是必须在写入成功之前确认写入的最小副本数。

假设你的 Kafka 主题的 **acks** 设置为3，这意味着在写入成功之前需要等待3个副本的确认。同时，**min.insync.replicas** 设置为2，表示必须至少有2个副本在写入成功之前确认。

在这种情况下，为什么只需要2个副本的确认就能成功？

这是因为 Kafka 的 **acks** 参数是一种最低要求，它定义了必须等待多少个确认来确保消息被成功写入。而 **min.insync.replicas** 参数是一种额外的要求，表示必须至少有多少个副本确认写入。

如果 **acks** 要求3个确认，但 **min.insync.replicas** 要求2个副本确认，那么在正常情况下，3个副本都会参与确认写入，但只需要等待其中的2个确认就能成功。因为 **min.insync.replicas** 只是确保必须有2个副本在写入成功前确认，但不会阻止其他副本的确认。

所以，在这种情况下，只需要2个副本的确认就能成功，但系统通常会获得3个副本的确认。这样的设置可以提供一定程度的容错性，即使某些副本因为故障或不可用而不再参与确认，仍然可以保持数据的一致性。

# 5.**日志分段存储**

Kafka 一个分区的消息数据对应存储在一个文件夹下，以topic名称+分区号命名，消息在分区内是分段(segment)存储，每个段的消息都存储在不一样的log文件里，这种特性方便old segment file快速被删除，kafka规定了一个段位的 log 文件最大为 1G，做这个限制目的是为了方便把 log 文件加载到内存去操作：

```shell
# 部分消息的offset索引文件，kafka每次往分区发4K(可配置)消息就会记录一条当前消息的offset到index文件，
# 如果要定位消息的offset会先在这个文件里快速定位，再去log文件里找具体消息
00000000000000000000.index
# 消息存储文件，主要存offset和消息体
00000000000000000000.log
# 消息的发送时间索引文件，kafka每次往分区发4K(可配置)消息就会记录一条当前消息的发送时间戳与对应的offset到timeindex文件，
# 如果需要按照时间来定位消息的offset，会先在这个文件里查找
00000000000000000000.timeindex

00000000000005367851.index
00000000000005367851.log
00000000000005367851.timeindex

00000000000009936472.index
00000000000009936472.log
00000000000009936472.timeindex
```

这个 9936472 之类的数字，就是代表了这个日志段文件里包含的起始 Offset，也就说明这个分区里至少都写入了接近 1000 万条数据了。

Kafka Broker 有一个参数，log.segment.bytes，限定了每个日志段文件的大小，最大就是 1GB。

一个日志段文件满了，就自动开一个新的日志段文件来写入，避免单个文件过大，影响文件的读写性能，这个过程叫做 log rolling，正在被写入的那个日志段文件，叫做 active log segment。

**最后附一张zookeeper节点数据图：**

![image.png](assets/Kafka设计原理-6.png)