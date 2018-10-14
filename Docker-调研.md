# 1. Docker 的架构和底层技术
## 1.1 定义
* Docker 开发、打包、运行 APP 的平台。
* 把 APP 和底层设备隔离开来。
## 1.2 架构
![Docker Engine.PNG](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/Docker%20Engine.PNG)
![Docker Architecture.PNG](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/Docker%20Architecture.PNG)
### 1.2.1 重要概念
#### 1.2.1.1 Image
![Image.PNG](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/Image.PNG)
* 文件和 meta data 的集合(root filesystem)。
* 分层，每层可以添加删除修改文件，成为一个新的 image。
* 不同的 image 可以共享相同的 layer。
* image 本身是一个 read-only 的。
##### 1.2.1.1.1 常用命令
* 查看 image
```
docker image ls 
```
* 从 DockerFile 获取 Image

![从 DockerFile 获取 Image.PNG](https://github.com/Jerrydreamaker/Jerrydremaker.github.io/blob/master/从%20DockerFile%20获取%20Image.PNG)
* 从 Registry 拉取 Image
```
docker pull ubuntu
```
默认从 [docker hub](https://hub.docker.com) 上拉取 Image
#### 1.2.1.2 Registry 
镜像仓库
### 1.2.2 底层技术
* NameSpaces:做隔离 pid,net,ipc,mnt,uts。
* Control groups:资源限制。
* Union file systems:做 Container 和 image 的分层。
# 容器的资源限制
* 容器
* 镜像
* 网络
* 存储