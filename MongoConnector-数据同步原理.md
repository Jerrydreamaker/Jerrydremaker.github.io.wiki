1、猜想
使用 oplog.timestamp 记录同步本次，每次查询 oplog 的最新数据写入 oplog.timestamp，批量同步时，oplog.timestamp 中的时间戳不改变，所以失败后不能续传，connector 不适合批量同步数据。 
# 参考资料
[python实现MongoDB数据同步到Elasticsearch](https://blog.csdn.net/zwq912318834/article/details/78647580?locationNum=2&fps=1)
 