# 1. RDD 的创建
|函数|功能|
|------|------|
|sc.textFile(path)|从文件系统中，比如本地文件系统或 HDFS 文件,得到 MapPartitions|RDD|
|sc.sequenceFile()|加载 HDFS sequenceFile 文件|
|sc.parallelize(Seq(1,2,3))|从内存中已经存在的序列列表（Seq、List、Array）中,得到 ParallelCollectionRDD|
|rdd.collect rdd.glom.cloect|转为序列列表|
|sc.range|创建 ，得到 MapPartitionsRDD，collect 返回 Array|
|makeRDD(Seq(1,2))|parallelize 别名|
# 2. 依赖
## 2.1 窄依赖
父亲 RDD 的一个分区数据只能被子 RDD 的一个分区消费,子 RDD 的一个分区可以对应父 RDD 的多个分区。
* OneToOneDependency:map、filter
* RangeDependency:union
* 本地性，一个父分区计算完，子分区计算。
* 失败后计算失败分区。
* 和父亲 RDD 的 Partitioner 相同，并且关联属性是分区键，则不发生 shuffle。
## 2.2 宽依赖
父亲 RDD 的一个分区数据被子 RDD 的多个分区消费。
* ShuffleDependency:reduceByKey
# 3. Partitioner
给这个RDD数据进行分区的分区器。
* 从存储系统创建的 RDD 不需要分区，HDFS 有多少数据块，就有多少分区。
* 非 key-value 结构没必要分区。
* key-value 结构需要分区，分区对象为 key。
## 3.1 实现
### 3.1.1 HashPartitioner
* 不支持 Array 类型的 key。
* 可能导致数据倾斜。
* 分区后的数据不会排序。
```
# 相当于 Reduce 数为 1。
val counts=wordCount.reduceByKey(new HashPartitioner(2),(x,y)=>x+y)
wordCount.partitionBy(new HashPartitioner(2))
```
### 3.1.2 预分区
* 对 RDD 预分区能提高性能。
* 是否保留父 RDD 的分区器。
### 3.1.3 RangePartitioner
将可以排序的 key 分到几个大概相等的范围分区内的一个分区中。
* 不支持不能排序的 Key。
* 可以解决分区数据倾斜的问题。
* 分区后分区之间的数据是有序的。
### 3.1.3 coalesce

## 3.1 Transformations
|方法|功能|
|------|------|
|map|接收函数，将函数应用到 RDD 中到每一个元素，返回新的 RDD。|
|mapPartitionsWithIndex|接收函数，将函数应用到 RDD 中到每一个分区，返回新的 RDD。|
|flatMap|对每个输入元素，可以输出多个元素。|
|filter|接收函数，返回只包含满足 filter 函数的元素的新 RDD。|
|distinct|
|repartition|
|coalesce|

## 3.2 Actions
|方法|功能|例子|结果|
|------|------|------|------|
|collect|返回 RDD 的所有元素。|rdd.collect()|{1,2,3,3}|
|count|计数。|rdd.count()|4|
|countByValue|返回一个 Map，表示唯一元素出现的次数。|rdd.countByValue()|{(1,1),(2,1),(3,2)}|
|take|返回几个元素。|返回几个元素|rdd.take(2)|{1,2}|
|top|返回前几个元素。|rdd.top(2)|{3,3}|
|takeOrdered|返回基于提供的排序算法前几个元素。|rdd.takeOrdered(2)(myOrdering)|{3,3}|
|takeSample(withReplacement,num,[seed])|取样例|rdd.takeSample(false,1)|不确定。|
|reduce|合并 RDD 中的元素|rdd.reduce(_+_)|9|
|fold|与 reduce 相似，提供 zero value|rdd.flod(0)(_+_)|9|
|aggregate()||
|foreach()|遍历 rdd 中的每个元素。|val accum = sc.longAccumulator("My Accumulator");sc.parallelize(Array(1, 2, 3, 4)).foreach(x => accum.add(x));print(accum.value)|10|
## 3.3 KeyValue 对 RDD
|函数|功能|
|------|------|
|combinerByKey||
|aggregateByKey||
|reduceByKey||
|distinct|
|foldByKey||
|groupByKey||
|groupBy|
## 3.4 Spark 特性
|transform|将流转换为 RDD 进行运算。|
|registerTempTable|将 RDD 注册成临时表。|
|forEachRDD|
```
scala> val lines=sc.parallelize(Array("hello","spark","hello","world"),4)
scala> val line2=lines.map(word=>(word,1))
scala> line2.foreach(println)
```
```
val line3=lines.filter(word=>word.contains("hello"))
```
```
val lines=sc.textFile("/Users/dreamaker/Downloads/spark-2.3.2-bin-hadoop2.6/helloSpark.txt")
val words=lines.flatMap(line=>line.split(" "))
words.foreach(println)
```
```
val rdd1=sc.parallelize(Array("coffee","coffee","panda","monkey","tea"))
val rdd2=sc.parallelize(Array("coffee","monkey","kitty"))
# 去重
val rdd_distinct=rdd1.distinct()
rdd_distinct.foreach
# union
val rdd_union=rdd1.union(rdd2)
rdd_union.foreach(println)
# 交集
var rdd_inter=rdd1.intersection(rdd2)
rdd_inter.foreach(println)
# 差集
var rdd_sub=rdd1.subtract(rdd2)
rdd_sub.foreach(println)
```
# key-value 类型 RDD 操作 API
## key-value 类型 RDD 生成方法
* 自定义  

## 集成 Spark SQL 
```
# 获取 SparkSession 对象。
SparkSession spark = SparkSession.builder().config(rdd.sparkContext().getConf()).getOrCreate();
# 将 RDD 转为 DataFrame
DataFrame wordsDataFrame = spark.createDataFrame(rowRDD, JavaRow.class);
# 根据 DataFrame 创建临时表。
wordsDataFrame.createOrReplaceTempView("words");
# 使用 DataFrame 接收查询结果、
DataFrame wordCountsDataFrame = spark.sql("select word, count(*) as total from words group by word");
```

## MapPartitionsRDD
* 将自定义的函数应用到父亲 RDD 一个分区到输出数据中去。
* 有且仅有一个窄依赖，即只依赖一个父亲 RDD。
* 分区器：可以选择是否保留父亲 RDD 的分区器。
* 计算分区列表：继承父亲 RDD 的分区列表。