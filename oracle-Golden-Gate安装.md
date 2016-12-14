## 软件准备

   [Golden Gate for Big Data Adapters - 12.2.0.1.1 for windows 64bit](http://download.oracle.com/otn/goldengate/122011/122011_ggs_Adapters_Linux_x64.zip)

   [Oracle GoldenGate 12.2.0.1.1 for Oracle on Windows (64 bit)](http://download.oracle.com/otn/goldengate/122011/ggs_Windows_x64_shiphome.zip)

   [MongoDB Java Driver - 3.2.2](https://oss.sonatype.org/content/repositories/releases/org/mongodb/mongo-java-driver/3.2.2/mongo-java-driver-3.2.2.jar)

   [Golden Gate for MongoDB Adapter - v1.0](https://java.net/projects/oracledi/downloads/directory/GoldenGate/Oracle%20GoldenGate%20Adapter%20for%20MongoDB)

## oracle GoldenGate安装

源端数据在oracle，系统为windows 64bit，目标端数据存放在mongodb，系统为Ubuntu14.04.需要在两个系统中分别安装ogg

### windows下安装ogg for oracle

windows下安装比较简单，解压下载包，点击setup安装即可

### Ubuntu下安装ogg for bigdata

* 安装jdk1.7+（建议安装jdk1.8）

	 `mkdir /home/java && cd /home/java`  
	 `tar zxvf jdk.1.8.tar.gz`  

* 设置jdk1.8环境变量
    
     `export JAVA_HOME=/home/jenkins/java`
     `export PATH=${JAVA_HOME}/bin:/home/mongoclient/mongodb-linux-x86_64-ubuntu1404-3.2.10/bin:$PATH`
     `export CLASSPATH=$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar`

* 安装ogg for bigdata

	 `mkdir -p /home/ogg &&　cd /home/ogg`  
     `unzip 122011_ggs_Adapters_Linux_x64-for-bigdata.zip`  
	 `export OGGDB=/home/ogg`

* 安装MongoDB Adapter for Oracle Golden Gate到目录$OGGDB

     `cd $OGGDB && mkdir mongo`  
	 `unzip -q /u01/distr/OGG_for_mongodb_adapter_v1.0.zip -d mongo/`

* 安装mongo-java-driver的jar包

     `mkdir lib && cd lib`  
	 `wget https://oss.sonatype.org/content/repositories/releases/org/mongodb/mongo-java-driver/3.2.2/mongo-java-driver-3.2.2.jar`  


## Reference

[wondows下安装ogg](http://www.cnblogs.com/lanston/p/ogg_instrAndInstall.html)

[ubuntu下安装ogg](https://www.pythian.com/blog/goldengate-12-2-big-data-adapters-part-5-mongodb/)
