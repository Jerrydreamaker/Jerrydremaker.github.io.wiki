（1）mapred-site.xml
```
<property>
 <name>mapreduce.framework.name</name>
 <value>yarn</value>
</property>
```
（2）yarn-site.xml
```
<property>
    <name>yarn.nodemanager.aux-services</name>
	<value>mapreduce_shuffle</value>
 </property>

<property>
	<name>yarn.log.aggregation-enable</name>
	<value>true</value> 
</property> 
```
![Active ResourceManager.PNG](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/Active%20ResourceManager.PNG)
# 参考资料
* [yarn-site.xml.ha](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/yarn-site.xml.ha)