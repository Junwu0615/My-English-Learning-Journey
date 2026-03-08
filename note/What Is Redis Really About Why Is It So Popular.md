<a href='https://github.com/Junwu0615/My-English-Learning-Journey'><img alt='GitHub Views' src='https://views.whatilearened.today/views/github/Junwu0615/My-English-Learning-Journey.svg'>

### *Note Content*
- #### *Author: [ByteByteGo](https://www.youtube.com/@ByteByteGo)*
- #### *Content: [What Is Redis Really About? Why Is It So Popular?](https://www.youtube.com/watch?v=z_NbVtbgBJw)*

<br>

### *Vocabulary & Sentences*
| English | Chinese |
| -- | -- |
| why does it show up in so many system design problems | 为什么它出现在这么多系统设计问题中 |
| show up | 出现 |
| why do | 为什么 |
| and why do so many teams rely on it in production | 为什么这么多团队在生产环境中依赖它 |
| redis is versatile | redis 是多功能的 |
| worth | 值得 |
| it's worth the time to learn it well | 花時間好好學習它是值得的 |
| executes | 執行 |
| commands | 命令 |
| executes commands | 執行命令 |
| only handle strings | 只能處理字串 |
| persists data | 持久化資料 |
| how it stores and persists data | 它是如何存储和持久化数据的 |
| and how people use it in real system | 以及人们如何在实际系统中使用它 |
| let's start with what redis is | 讓我們從 redis 是什麼開始 |
| in-memory | 内存中的 |
| disk | 硬碟 |
| redis is a single threaded in-memory data structure server | redis 是一个單執行緒的内存数据结构服务器 |
| short description | 短描述 |
| highs three important design choices | 高亮三个重要的设计选择 |
| first, single thread execution | 首先，單執行緒执行 |
| process commands one | 处理命令一次 |
| at a time | 一次 |
| redis processes commands one at a time in a single thread | redis 在單執行緒中一次處理一個命令 |
| strictly speaking | 嚴格來說 |
| actual | 实际的 ( 發音: 愛笑 #台語 ) |
| but the actual command logic still runs sequentially | 但实际的命令逻辑仍然是顺序执行的 |
| the order is predicable | 顺序是可预测的 |
| request in | 請求進來 |
| the first requests in is the first request processed | 先進先出 |
| concurrent | 並行 |
| reason about | 理由/考慮 |
| there are no locks to reason about and no concurrent writes to the same key | 没有锁需要考虑，也没有对同一键的并发写入 |
| if one command blocks, every other command waits behind it | 如果一個命令阻塞，其他所有命令都在它後面等待 |
| might | 可能 |
| you might ask | 你可能會問 |
| if redis uses only one thread to run commands | 如果 redis 只使用一個線程來運行命令 |
| how does it stay fast | 它是如何保持快速的 |
| redis hides latency with batching | redis 使用批处理隐藏延迟 |
| bundle | 捆绑 |
| bundle commands | 捆绑命令 |
| transaction | 事务 |
| rep set of commands | 命令集 |
| clients can bundle commands with pipelining while rep set of commands in the transaction | 客户端可以使用管道捆绑命令，同时在事务中使用命令集 |
| one network round trip now carries many commands | 现在一个网络往返携带许多命令 |
| instead of | 而不是 |
| pair | 对 |
| request response pair | 请求响应对 |
| the single thread still executes command in order, but the socket stays busy. instead of waiting for each request response pair. | 單线程仍然按顺序执行命令，但套接字保持忙碌，而不是等待每个请求响应对。 |
| second, redis keeps data in ram | 第二，redis 将数据保存在内存中 |
| upside | 优点 |
| the upside is very low latency | 优点是非常低的延迟 |
| redis can response in sub millisecond time even when we send hundreds of commands per second | 即使我们每秒发送数百个命令，redis 也能在不到毫秒级的时间内响应 |
| downside | 缺点 |
| the downside is durability | 缺点是耐久性 |
| configure | 配置 |
| if the machine dies, the data in memory is gone unless we configure persistence carefully | 如果机器死了，内存中的数据就会消失，除非我们仔细配置持久化 |
| unless | 除非 |
| trade-off | 权衡/取捨 |
| central | 核心 |
| this trade-off is central to how teams use redis | 这种取捨是团队使用 redis 的核心 / 這種取捨是很核心 對於團隊使用 redis |
| we'll come back to this | 我们稍后再回来讨论这个问题 |
| expose | 暴露 |
| directly | 直接地 |
| third, redis is a key value store that exposes data structures directly | 第三，redis 是一个直接暴露数据结构的键值存储 |
| a value in redis can be many things | redis 中的一个值可以是很多东西 |
| it's can be a string | 它可以是一个字符串 |
| a list, a hash | 一个列表，一个哈希 |
| a set, a sort of set, or a stream | 一个集合，一个排序集合，或一个流 |
| protocol | 協定 |
| provides | 提供 |
| specialized | 专门的 |
| the protocal is small and simple, but redis provides many specialized commands for each data structure | 协议小而简单，但 redis 为每个数据结构提供了许多专门的命令 |
| here's simple example of a counter | 这是一个计数器的简单示例 |
| increment | 增加 |
| bump | 增加 |
| atomically | 原子地 |
| each command acts on a key | 每个命令作用于一个键 |
| atomicity matters when multiple clients touch the same key | 当多个客户端触摸同一个键时，原子性很重要 |
| atomic | 原子 |
| because redis runs commands one at a time, increment completes as s single atomic step | 因为 redis 一次运行一个命令，所以增量完成作为一个单一的原子步骤 |
| interfere | 干扰 |
| multiple clients incrementing the same counter won't interfere with each other | 多个客户端增加同一个计数器不会相互干扰 |
| move on | 继续 |
| durability | 耐久性 |
| now let's move on to persistent and durability | 现在让我们继续讨论持久性和耐久性 |
| crash | 崩溃 |
| because redis lives in memory, we need to plan for crashes | 因为 redis 生活在内存中，我们需要為崩溃做準備 |
| different teams make different choices | 不同的团队做出不同的选择 |
| turn off | 关闭 |
| pure | 纯粹的 |
| many teams run redis as a pure cache with persistence turned off | 许多团队将 redis 作为纯缓存运行，并关闭持久化 |
| the database is the source of truth | 数据库是事实的来源 |
| rights go to the database | 权利归数据库所有 |
| redis only stores cached results | redis 只存储缓存结果 |
| if redis crashes in this setup, we lose the cache | 如果 redis 在这种设置中崩溃，我们就会失去缓存 |
| demand | 需求 |
| the application rebuilds it on demand by quering the database | 应用程序通过查询数据库來重建它 |
| treated | 对待 |
| no important data is lost because we never treated redis as the source of truth | 没有重要数据丢失，因为我们从未将 redis 视为事实的来源 |
| replicas | 副本 |
| some teams skip this persistence but add replicas | 一些团队跳过这个持久化但添加了副本 |
| primary | 基本的 |
| the primary note handle all rights | 主要註釋所有權利 |
| traffic | 流量 |
| replicas handle read traffic | 副本处理读流量 |
| if the primary dies, a replica is promoted to replace it | 如果主节点死了，一个副本被提升来替换它 |
| failover | 故障转移 |
| in this case, we may lose availability for a few second during failover | 在这种情况下，我们可能会在故障转移期间失去几秒钟的可用性 | 
| but we preserve most of the cache data in memory on the replicas | 但我们在副本上保留了内存中的大部分缓存数据 |
| overhand | 开销 |
| trace | 跟踪 |
| this trace this io overhead for memory overhand | 这种跟踪这种 io 开销的内存开销 |
| footprint | 占用 |
| each replica roughly doubles the memory footpint | 每个副本大约翻倍内存占用 |
| option | 选项 |
| enable | 启用 |
| disable | 禁用 |
| another option is to enable RDB snapshots | 另一个选项是启用 RDB 快照 |
| we configure redis to take snapshots every few minutes | 我们配置 redis 每隔几分钟拍摄快照 |
| on restart, redis loads the snapshot into memory | 重启时，redis 将快照加载到内存中 |
| empty | 空的 |
| this allows redis to come back with warm data instead of an empty cache | 这允许 redis 带着热数据回来，而不是一个空缓存 |
| we accept losing the rights that happened after the last snapshot | 我们接受在最后一个快照之后发生的权利丢失 |
| for a cache workload, this is usually a reasonable trade-off because the cache warms up quite quickly | 对于缓存工作负载来说，这通常是一个合理的权衡，因为缓存会很快变热 |
| afford | 承受 |
| when redis holds data we can't afford to lose, we turn on that "Penon file". | 当 redis 持有我们无法承受丢失的数据时，我们打开那个 "Penon file"。 |
| common | 常见的 |
| a common configuration is a pen only | 一个常见的配置是一个 pen only |
| f-sync | ??? |
| with append f-sync every sack | 每次 sack 都使用 append f-sync # ??? |
| redis appends each write to a log on disk | redis 将每次写入追加到磁盘上的日志中 |
| buffer | 缓冲区 |
| flush | 刷新 |
| roughly | 大约 |
| the operating system flushes buffer right to disk roughly once per second | 操作系统大约每秒将缓冲区刷新到磁盘一次 |
| at most | 最多 |
| in a crash, we lost at most 1 second of data | 在崩溃中，我们最多丢失 1 秒的数据 |
| stronger | 更强的 |
| sync | 同步 |
| ability | 能力 |
| we can configure f-sync after every command for a stronger durability | 我们可以配置每个命令之后的 f-sync 以获得更强的耐久性 |
| impact | 影响 |
| throughput | 吞吐量 |
| but that is much slower and has a big impact on throughput | 但那要慢得多，并且对吞吐量有很大影响 |
| avoid | 避免 |
| not critical | 不关键 | 
| datasets | 数据集 |
| most teams avoid that unless the datasets is small and latency is not critical | 大多数团队避免这种情况，除非数据集很小且延迟不关键 |
| in practice | 实际上 |
| whether | 是否 |
| rather | 相当 |
| whether rather | 是否相当 |
| whether rather or whether | 是否相当或是否 |
| at all | 完全 |
| in practice, the real question is whether rather should hold critical state at all | 实际上，真正的问题是是否应该持有关键状态 |
| or whether it should just be used as a cache | 或者它是否应该仅用作缓存 |
| ephemeral | 短暂的 |
| rely on | 依赖于 |
| mainly for | 主要用于 |
| many teams keep critical data in durable database and rely on redis mainly for caching and ephemeral state | 许多团队将关键数据保存在持久数据库中，并主要依赖 redis 进行缓存和临时状态 |
| that cover persistence | 這涵盖了持久性 |
| scale | 扩展 |
| next, let's talk about scaling redis | 接下来，让我们谈谈扩展 redis |
| most teams start with a single redis instance | 大多数团队从一个单一的 redis 实例开始 |
| decent | 不错的 |
| workloads | 工作负载 |
| on decent hardware, a single nook can handle a large number of operations per second for many workloads | 在不错的硬件上，单个节点可以处理每秒大量的操作，适用于许多工作负载 |
| bottle | 瓶子 |
| neck | 脖子 |
| bottleneck | 瓶颈 |
| when read become the bottleneck, the first scaling step is to add replicas | 当读取成为瓶颈时，第一个扩展步骤是添加副本 |
| ... | ... |
| because of this | 因此 |
| sharding | 分片 |
| side | 方面 |
| client side | 客户端方面 |
| because of this, many teams prefer simple client side sharding for cache workloads | 因此，许多团队更喜欢简单的客户端分片来处理缓存工作负载 |
| adopt | 采用 |
| specific | 特定的 |
| guarantees | 保证 |
| and only adopt redis cluster when they needed specific guarantees | 并且只有在需要特定保证时才采用 redis 集群 |
| now let's review some common redis workloads | 现在让我们回顾一些常见的 redis 工作负载 |
| classic | 经典的 |
| classic use case is caching | 经典的用例是缓存 |
| a service checks redis before hitting the database | 服务在访问数据库之前检查 redis |
| if there's a cache hit, we returns the value immediately | 如果有缓存命中，我们立即返回值 |
| if there's a cache miss, we query the database, store the result in redis, and response to the client | 如果有缓存未命中，我们查询数据库，将结果存储在 redis 中，并响应客户端 |
| strategy | 策略 |
| over time, the cash fills up, we need a cleanup strategy | 随着时间的推移，现金填满了，我们需要一个清理策略 |
| one approach is to set a time to live on each key | 一种方法是在每个键上设置生存时间 |
| expire | 过期 |
| cleaned up | 清理 |
| after the ttl expires, the key stops being returned and is cleaned up lazily | ttl 过期后，键不再被返回，并且被懒惰地清理 |
| approach | 方法 |
| eviction | 驱逐 |
| policy | 策略 |
| anther approach is to configure a memery limit and eviction policy | 另一种方法是配置内存限制和驱逐策略 |
| evicts | 驱逐 |
| recently | 最近 |
| least | 最少 |
| so that redis evicts keys, for example, the least recently used one when memery is full | 以便当内存满时，redis 驱逐键，例如，最近最少使用的键 |
| multiple | 多个 |
| multiple service instances can share counters through redis | 多个服务实例可以通过 redis 共享计数器 |
| represent | 代表 |
| present | 呈现 |
| we use atomic increment commands on keys that represent a user, an ip, or an api token. | 我们在代表用户、ip 或 api 令牌的键上使用原子增量命令。 |
| lure | 诱饵 |
| implement | 实现 |
| algorithms | 算法 |
| combined with ttls or lure scripts, we can implement various ray limiting algorithms | 结合 ttls 或 lure 脚本，我们可以实现各种射线限制算法 |
| separate | 分开 |
| coordination | 协调 |
| separate coordination service | 单独的协调服务 |
| without adding a separate coordination service | 而不添加单独的协调服务 |
| distributed | 分布式 |
| nuances | 细微之处 |
| dedicate | 专门的 |
| entire | 整个的 |
| entire video | 整个视频 |
| there are many nuances here, so we dedicate an entire video to this topic | 这里有很多细微之处，所以我们专门为这个话题制作了一个完整的视频 |
| so far | 到目前为止 |
| so far, redis looks like a fast key value store | 到目前为止，redis 看起来像一个快速的键值存储 |
| the data structure server part becomes powerful when we look at features like sort | 当我们查看诸如排序之类的功能时，数据结构服务器部分变得强大 |
| leaderboard | 排行榜 |
| leaderboard are a common example | 排行榜是一个常见的例子 |
| maintains | 维护 |
| order by | 通过...排序 |
| a sort of set maintains items order by score | 一种集合通过分数维护项目顺序 |
| we can insert a player with a score, update a score when it changes, query the top players, or look up a player's rank | 我们可以插入一个带有分数的玩家，在分数更改时更新分数，查询顶级玩家，或查看玩家的排名 |
| this operation typically run in algorithmic time relative to the size of the set. | 这个操作通常相对于集合的大小运行在算法时间内。 |
| this pattern generalizes well. | 这个模式很好地概括了。 |
| we can build treading post lists, most active users, top sellers, and many other top end ranking problems on top of sort of set. | 我们可以在排序集合的基础上构建 treading post 列表、最活跃用户、顶级卖家和许多其他顶级排名问题。 |
| wrap | 包裹 |
| wrap up | 总结 |
| let's wrap up | 让我们总结一下 |
| redis is fast, predictable, and versatile. | redis 是快速、可预测和多功能的。 |
| behavior | 行为 |
| storage | 存储 |
| delivers | 提供 |
| single thread execution keeps behavior simple to reason about inmemory storage delivers very low latency | 单线程执行使行为简单易于理解，内存存储提供非常低的延迟 |
| native | 原生的 |
| native data | 原生数据 |
| raw data | 原始数据 |
| native data structure such as hashes and sort of sets | 原生数据结构，如哈希和排序集合 |
| solve problems that would br clunky to implement in relational database | 解决在关系数据库中实现起来笨拙的问题 |
| traffic | 流量 |
| most teams start with a single instance at replicas for read traffic and availability | 大多数团队从一个单实例开始，在副本上处理读流量和可用性 |
| then use client side sharding when they need more right throughput | 然后在需要更多权利吞吐量时使用客户端分片 |
| fit | 适合 |
| when we understand these trade-off around execution, persistence and data structure, redis fits cleanly into our system designs. | 当我们理解了围绕执行、持久性和数据结构的这些权衡时，redis 就能干净地融入我们的系统设计中。 |