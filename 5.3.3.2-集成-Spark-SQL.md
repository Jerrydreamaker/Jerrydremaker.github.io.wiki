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