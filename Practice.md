## 实时迁移方案

![方案设计图](https://github.com/geneseeq/data-migration/blob/master/Table%20Mapping/%E5%9B%BE%E7%89%871.png)

## 测试环境准备

oracle都安装在windows下，使用版本为oracle11.2.0.4, mongodb使用3.2.11版本。具体的安装参考：[安装指导](https://github.com/geneseeq/data-migration/wiki/Prepare)

## lims环境准备

lims系统是典型的java web工程，所有就是war包的部署，war依赖于tomcat，且需要设置tomact启动的内存大小，然后配置使用的oracle即可

具体参考[BioLIMS安装指导书]()

## 数据准备

测试oracle机器中原始数据准备

需要从源oracle数据库中迁移原始数据，使用imp/exp工具导入导出，需要提供的测试用户拥有bda权限

imp.exe ggtest/welcome1@$oracle-ip:$oracle-port/orcl file=E:\data\20161124.DMP full=y;

## 开始

### oracle归档日志模式

源端数据库需要开启归档日志模式（因为实时迁移使用的日志记录数据的变化）






## 备注

推荐oracle工具：plsql和navicat