# 1. 添加 es 脚本
首先在 /etc/init.d 目录下添加 es 脚本（可执行），
```
#!/bin/bash
su es -c "/elasticsearch-2.3.5/bin/elasticsearch -d"
```
# 2. 查看系统启动级别
```
[root@slave02 init.d]# runlevel
N 5
```
# 3. 在 /etc/rc5.d 下建立软链
```
ln -s S70es /etc/init.d/es
```