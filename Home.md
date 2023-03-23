#  说明
**一个postgreSql的Cli工具**
[![imi License](https://img.shields.io/badge/license-MIT-green)](https://github.com/xuejiazhi/pgii/blob/main/LICENSE)

pgii 是一个PostgreSql cli的工具,对PostgreSql 在CMD或者,采用Golang进行开发,可以多平台下面编译使用：

- **跨平台**： 可以在多平台下编译，跨平台使用；

- **零学习成本**：类似于MySQL Cli的指令,对熟悉mysql操作的人上手快；

- **互动 Console**: 通过命令行 console。 

# 一、登录
## 1.1 命令说明
**cmd**: 
```bash
  ./pgii [-h|--host] [-u|--user] [-p|--password] [-d|--db] [--port]
      [-h|--host] postgresql 数据库地址  # eg: -h localhost | --host=localhost
      [-u|--user] 数据库用户名  # eg: -u postgres | --user=postgres
      [-p|--password]  数据库密码  # eg: -p postgres | --password=postgres
      [-d|--db] 选择的数据库 默认为postgres # eg: -d postgres | --db=postgres
      [--port] 指定的端口 # eg: --port=5432
```
## 1.2 命令示例
![image](https://user-images.githubusercontent.com/16795993/227181548-f3a29f40-5e38-4673-9fd2-c8ff63033915.png)

# 二、指令说明
## 2.1 use 指令
**use <db|database>**
```bash
   功能：用于选择数据库,选中数据后，可以使用show db 或 show selectdb 查看当前选中的数据库
```
## 2.2 use指令示例
![image](https://user-images.githubusercontent.com/16795993/227183871-702ab1b8-c629-4241-820b-4bea6854af3c.png)
