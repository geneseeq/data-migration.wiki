## 准备

测试oracle机器中原始数据准备

需要从源oracle数据库中迁移原始数据，使用imp/exp工具导入导出，需要提供的测试用户拥有bda权限

imp.exe ggtest/welcome1@<oracle-ip>:<oracle-port>/orcl file=E:\data\20161124.DMP full=y;






## 备注

推荐oracle工具：plsql和navicat