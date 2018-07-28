在上文 Tomcat 实现 根据 web.xml 文件配置和浏览器请求，生成对应的 Servlet 响应请求的基础上，本文主要思考的问题是 Spring 中的对象依赖关系管理（IoC）如何实现。
# 1. 实现功能

# 2. 实现原理
##  2.1 BeanFactory
![BeanFactory定义的功能](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/BeanFactory定义的功能.PNG)  
</br>主要定义了作为容器具备的基本功能。

</br>

| 方法 |功能 |  
| ------ | ------ |
| Object getBean(String name) |Kafka Write| 
| <T> T getBean(String name,Class<T> requireType) |ParseBolt|
| Object getBean(String name,Object... args)| MatchTargetBolt|
| boolean containsBean(String name)| RegionJudgeBolt|
| boolean isSinggleton(String name)| RegionJudgeBolt|
| boolean isPrototype(String name)| RegionJudgeBolt|
| boolean isTypeMatch(String name,Class targetType)| RegionJudgeBolt|
| Class getType(String name)| RegionJudgeBolt|
| String[] getAliases(String name)| RegionJudgeBolt|





## 2.2 XmlBeanFactory 的初始化
* 调用 成员变量 reader 的loadBeanDefinitions(resource) 方法根据 resource 对象生成 Definition 对象。
## 2.3 ApplicationContext 接口
## 2.4 FileSystemXmlApplicationContext 实现
## 2.5 IoC 容器的初始化过程
## 2.5.1 BeanDefinition 的 Resource 定位
#### FileSystemResource
#### ClassPathResource
### 2.5.2 BeanDefinition 的载入和解析
把用户定义好的 Bean 表示成 IoC 容器的内部数据结构（BeanDefinition）。
BeanDefinition 是 POJO（Controller、Service、Dao） 对象在 IoC 容器中的抽象。
# 6. FileSystemApplicationContext

