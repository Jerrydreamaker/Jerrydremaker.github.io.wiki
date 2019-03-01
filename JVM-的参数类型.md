# -X 参数
|参数|概念|
|------|------|
|-Xint|解释执行，运行时将 class 翻译成机器码。|
|-Xcomp|编译执行，第一次使用时，以方法为单位，将热点代码翻译成机器码，保存在 JVM 中。|
|-Xmixed|混合||

# -XX 参数
* Boolean 类型
-XX:[+-]\<name\>

* 非 Boolean 类型
-XX:\<name\>=\<value\>

# 命令
* jps
* jinfo
* jstack
* jmap
