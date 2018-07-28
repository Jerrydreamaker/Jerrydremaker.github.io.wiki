在[《手写简易的 Tomcat 服务器》](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/wiki/%E6%89%8B%E5%86%99%E7%AE%80%E6%98%93%E7%9A%84-Tomcat-%E6%9C%8D%E5%8A%A1%E5%99%A8)的基础上，介绍 Spring 的实现原理。
# 1. Spring AOP 的使用方法
## 1.1 PointCut Execution 部分
## 1.2 各种 designators（指示器） 的区别
## 1.3 5种 Advice 以及参数和结果的绑定
# 2. Spring AOP 的实现原理解析
## 2.1 概述
### 2.1.2 织入的时机
* 编译时织入（AspectJ）
* 类加载时织入（AspectJ 5+）
* 运行时织入（Spirng AOP）
## 2.2 设计模式
### 2.2.1 代理模式
* 静态代理模式

* 动态代理模式

### 2.2.2 责任链模式

## 2.3 实现
### 2.3.1 基于 JDK 的实现
### 2.3.2 基于 Cglib 的实现
# 3. Spring AOP经典代码解读
## 3.1 事务控制 @Transactional
## 3.2 安全校验 @PreAuthorize
url 被指定的用户访问。
## 3.3 缓存管理 @Cacheable

# 参考资料
[揭秘 Spring AOP](https://www.imooc.com/learn/869)
