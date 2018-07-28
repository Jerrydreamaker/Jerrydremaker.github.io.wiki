在上文 Tomcat 实现 根据 web.xml 文件配置和浏览器请求，生成对应的 Servlet 响应请求的基础上，本文主要思考的问题是 Spring 中的对象依赖关系管理（IoC）如何实现。 
# 1. 实现功能

# 2. 实现原理
| 方法 | 类型 |功能 |  
| ------ | ------ | ------ |
| BeanFactory | 接口 | 主要定义了作为容器具备的基本功能。 | 
| XmlBeanFactory | 接口 | 主要是 |
| ApplicationContext | 接口 |  |
| FileSystemXmlApplicationContext | 类 |  |


##  2.1 BeanFactory
![BeanFactory定义的功能](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/BeanFactory定义的功能.PNG)  

</br>

| 方法 |功能 |  
| ------ | ------ |
| Object getBean(String name) |根据 bean 名称获取注册的 bean 对象| 
| <T> T getBean(String name,Class<T> requireType) |根据 bean 名称和Type属性 获取注册的 bean 对象|
| Object getBean(String name,Object... args)| 根据 bean 名称和参数 获取注册的 bean 对象|
| boolean containsBean(String name)| 根据 bean 名称判断 bean 对象是否已注册。|
| boolean isSinggleton(String name)| 根据 bean 名称判断 bean 对象是否为单例。|
| boolean isPrototype(String name)| 根据 bean 名称判断 bean 对象是否为多例。|
| boolean isTypeMatch(String name,Class targetType)| 根据 bean 名称判断 bean 对象是否为给定类型。|
| Class getType(String name)| 根据 bean 名称查询 bean 对象的类型。|
| String[] getAliases(String name)| 根据 bean 名称查询 bean 对象的别名。|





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

# 参考资料
Spring Framework 的核心：IoC 容器的实现


