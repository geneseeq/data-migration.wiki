## 准备



- oracle用户准备
  
 ##### 创建ogg用户

    `create user ogg identified by welcome1 default tablespace users temporary tablespace temp;`  
    `grant connect, dba to ogg;`
    `commit;`

##### 创建测试用户

    `create tablespace ggtest; -- optional step`
    `create user ggtest identified by welcome1 default tablespace ggtest temporary tablespace temp;`
    `grant connect, resource to ggtest;`
    `commit;`
	
    *创建表空间如果报错ORA-02199: 缺失 DATAFILE/TEMPFILE 子句，解决办法*

    `show parameter db_create_file_d`  
    `alter system set db_create_file_dest='E:\app\test\product\12.1.0\dbhome_1\oradata\FJFZHB';`  

- oracle测试数据准备

##### 测试表创建

    `create table TEST ( id varchar(10) not null,username varchar(20) default '' not null , contents varchar(150)default '' not null , primary key (id) ) ;`

##### 测试数据

    `insert into TEST values('10011','test','jkjjk');`  
    `update TEST set contents='update' where id='10011';`  
    `delete from ggtest.gys where id='10021';`

- oracle archivelog

    `sqlplus "/as sysdba" --系统用户连接oracle`  
    `shutdown immediate; --关闭数据库`  
    `startup mount; --启动数据库到mount状态`  
    `alter database archivelog; --启用归档模式`  
    `alter database open;alter database add supplemental log data;alter database force logging; --ogg需要`  
    `archive log list; --查看修改的归档模式`  
    `SELECT supplemental_log_data_min, force_logging FROM v$database;`

## example

测试需要两台机器，源端安装oracle和ogg for oracle，目标端安装mongodb和ogg for bigdata



## 说明

- 停用oracle archivelog

    `sqlplus "/as sysdba" --系统用户连接oracle`  
    `shutdown immediate; --关闭数据库`  
    `startup mount; --启动数据库到mount状态`  
    `alter database noarchivelog; --启用归档模式`    
    `archive log list; --查看修改的归档模式`  
    `SELECT supplemental_log_data_min, force_logging FROM v$database;`

- 清理归档日志

    `sqlplus "/as sysdba" --系统用户连接oracle`  
    `show parameter db_recovery; --如果TYEP为string，VALUE为空，只需手工删除归档日志即可，否则需要使用RMAN命令删除`  
    `切换rman命令，使用sys/passwd登录`  
    `手动删除E:\app\Administrator\fast_recovery_area\orcl\ARCHIVELOG下文件`  
    `输入crosscheck archivelog all;检验一次`
    `delete expired archivelog all `

- 删除oracle用户

    `sqlplus "/as sysdba`  
    `drop user test cascade;`  

- 删除oracle表和表空间

    `sqlplus "/as sysdba`  
    `DROP TABLESPACE tablespace_name INCLUDING CONTENTS AND DATAFILES;` 


## Reference

[oracle开启archivelog](http://www.eygle.com/archives/2004/10/oracle_howtoeci.html)

[ubuntu下安装ogg](https://www.pythian.com/blog/goldengate-12-2-big-data-adapters-part-5-mongodb/)
