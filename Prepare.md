## 现状与问题

### 现状

原始数据来自线上数据，需要保持业务不中断。使用ogg for mongodb方案是使用oracle redo log和Archive Log机制实现数据迁移的增量实时同步

要求LIMS系统oracle主备机备份，备机可以专门用来做数据迁移

### 准备

* 测试环境准备

windows7 64

ubuntu14.04 

* 正式环境准备

windows server 64

ubuntu14.04

* 环境安装需要软件

Golden Gate for Big Data Adapters - 12.2.0.1.0

MongoDB Server - 3.2.6 (3 node replica set)

MongoDB Java Driver - 3.2.2

Golden Gate for MongoDB Adapter - v1.0

ORACLE11.2.0.4

Oracle GoldenGate 12.2.0.1.1 for Oracle on Windows (64 bit)









