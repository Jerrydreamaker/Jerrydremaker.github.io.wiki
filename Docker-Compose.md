# 背景
解决多容器的 APP 部署问题。
* 要从 Dockerfile build image 或从 Dockerhub 拉取或从 Tar export iamge。
* 要创建多个 container。
* 要管理多个 container。(启动停止删除)
# 介绍
Docker Compose 通过一个 yml 文件定义多容器的 docker 应用，通过一条命令就可以根据 yml 文件的定义去创建或管理这些容器。
批处理