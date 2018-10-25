![JVM 内存结构.PNG](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/JVM%20内存结构.PNG)
堆区：
非堆区：
* Class、Package、Method、Field、字节码、常量池、符号引用。
* CCS : 32 位指针的 Class
* CodeCache : JIT 编译后的本地代码、JNI 使用的 C 代码。
![gc 输出结果.PNG](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/gc%20%E8%BE%93%E5%87%BA%E7%BB%93%E6%9E%9C.PNG)

|参数|概念|
|------|------|
|-Xms|最小堆大小|
|-Xmx|最大堆大小|
|-XX:NewSize|新生代大小。|
|-XX:MaxNewSize|新生代最大大小。|
|-XX:NewRatio|新生代占堆内存的比例。|
|-XX:SurvivorRatio||
|-XX:MetaspaceSize||
|-XX:MaxMetaspaceSize||
|-XX:+UseCompressedClassPointers||
|-XX:CompressedClassSpaceSize||
|-XX:InitialCodeCacheSize||
|-XX:ReservedCodeCacheSize||




