## shuffle 的机制
* ### shuffle 的过程中如何进行 partition ？  
* ### shuffle fetch 的时候是在 shuffleMapTasks 执行完 or 边执行边 fetch ？
* ### fetch 数据存放位置？

***
* shuffle 的过程类似于 mapPartition, 只是依据 fetch data to partition
* 是在执行完一个 shuffleMapTask 之后就 fetch ，然后进行 hash aggerate
* 定义一个缓冲区, 一般是 32kb , 满了直接写入文件

***
### shuffle 存在两个过程
1. shuffle write   --->    将 map 的数据 partition ，并且持久化
2. shuffle read    --->    依照存储的 key 为索引的文件进行 fetch 来计算

**shuffle write 的过程写入文件，需要的文件大小是 m*R ，m 为 reducer 的大小，R 为任务数目**



* 对于一次触发 shuffle 的算子，都得进行 shuffle write 和 shuffle read 过程，为了协同不同机器间的数据，然后根据 key 来进行计算，当然不同的 key 也放在下一次不同的分区上。
* 所谓触发的算子就有 reduceByKey , sortByKey ... 需要进行全量数据聚合操作 