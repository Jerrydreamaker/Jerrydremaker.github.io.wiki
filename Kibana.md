# 参考资料
|关键字|功能|
|------|------|
|terms|枚举型。|
```
{
  "size": 0,
  #返回值个数不限
  "query": {
    "query_string": {
      "query": "*",
      "analyze_wildcard": true
    }
  },
  #全量查询
  "aggs": {
    "2": {
      "histogram": {
        "field": "created_at_ts",
        "interval": 1000
      }
    }
  }
  #
}
```
*[Kibana基本使用](https://blog.csdn.net/ronmy/article/details/70158357)