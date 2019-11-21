## RDD的概念
RDD：（Resilient Distributed Dataset） 弹性分布式数据集，是spark中最基础的逻辑抽象，在代码中是一个抽象类，代表一个可分区、不可变、元素可并行计算的集合。

不可变：一个rdd数据内容不可变
可分区：用于发送到多个excutor计算
可并行：多个excutor同时并行计算

## RDD的属性
RDD有以下几个属性
1. 一组分区：即数据集的基本组成单位
2. 一个计算每个分区的函数
3. RDD之间的依赖关系
4. 一个Patitioner,即RDD的分片函数
5. 一个列表：存储存取每个Partition的优先位置


## RDD 的创建
在spark中，创建RDD的方式有3种，1. 从集合中创建，2.从外部数据创建，3.从其它RDD创建

### 从集合中创建RDD
* makeRDD

`val rdd1=spark.sparkContext.makeRDD(List(1,2,3,4,5))`

* parallelize

`val rdd2=spark.sparkContext.parallelize(Array(1,2,3,4,5))`
