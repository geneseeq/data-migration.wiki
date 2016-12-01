### 安装准备

需要准备MongoDB Server - 3.2.11安装包，包括windows版本和Ubuntu14.04版本

### windows 64bit安装mongodb

* 一种方式是将下载的zip包解压即可

* 另一种方式是使用msi包安装

### Ubuntu14.04安装mongodb

将下载的包解压到指定目录即可，可以设置环境变量（可选）

### docker安装mongodb

docker registry仓库上存有mongodb3.2镜像
* docker pull <ip>:<port>/mongodb:3.2
* docker image查看镜像id
* docker run -p 27017:27017 <image-id>

### mongodb集群部署

### mongodb读写分离

### Reference

none