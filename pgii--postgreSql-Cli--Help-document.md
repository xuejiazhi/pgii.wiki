# Description

** A postgreSql Cli tool **

[![imi License](https://img.shields.io/badge/license-MIT-green)](https://github.com/xuejiazhi/pgii/blob/main/LICENSE)

pgii is a PostgreSql cli tool. PostgreSql can be developed in CMD or Golang.
- ** Cross-platform ** : can be compiled under multiple platforms, cross-platform use;
- ** Zero learning cost ** : similar to MySQL Cli instructions, familiar with mysql operations on the quick hand;
- ** Interactive Console**: console through the command line.
- ** Like to point a star**.

# 1. Log in
## 1.1 Command description
**cmd**:
```bash
./pgii [-h|--host] [-u|--user] [-p|--password] [-d|--db] [--port]
  -  [- h | -- host] postgresql database address # eg: -h localhost | - host = localhost
  -  [-u | - user] database username # eg: -u postgres | - user = postgres
  -  [-p | -- password] database password # eg: -p postgres | - password = postgres
  -  [-d | - db] choose the default database for postgres # eg: -d postgres | - db = postgres
  -  [--port] Specifies port # eg: --port=5432
```
## 1.2 Command example
> ![image](https://user-images.githubusercontent.com/16795993/227181548-f3a29f40-5e38-4673-9fd2-c8ff63033915.png)

2. Instruction description

## 2.1 use instruction

# # # 2.1.1 use db | database

#### Function Description

```bash
Function: Used to select a database. After data is selected, you can run show db 
          or show selectdb to view the selected database
Usage:    use  db|database <dbName>;
          <dbName>   Data name
```