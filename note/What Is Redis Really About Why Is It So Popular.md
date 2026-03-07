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



