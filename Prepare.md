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

    [Golden Gate for Big Data Adapters - 12.2.0.1.1 for windows 64bit](http://download.oracle.com/otn/goldengate/122011/122011_ggs_Adapters_Linux_x64.zip)

    [MongoDB Server - 3.2.11 (3 node replica set)](https://www.mongodb.com/download-center#previous)

    [MongoDB Java Driver - 3.2.2](https://oss.sonatype.org/content/repositories/releases/org/mongodb/mongo-java-driver/3.2.2/mongo-java-driver-3.2.2.jar)

    [Golden Gate for MongoDB Adapter - v1.0](https://java.net/projects/oracledi/downloads/directory/GoldenGate/Oracle%20GoldenGate%20Adapter%20for%20MongoDB)

    [ORACLE 11.2.0.4 wondows 64bit](http://download.csdn.net/detail/xjg/8894379)

    [Oracle GoldenGate 12.2.0.1.1 for Oracle on Windows (64 bit)](http://download.oracle.com/otn/goldengate/122011/ggs_Windows_x64_shiphome.zip)

* 软件安装

    [oracle 11.2.0.4安装](oracle安装)

    [mongodb 3.2.11安装](mongodb安装)

    [oracle Golden Gate 12.2.0.1安装](oracle Golden Gate安装)




