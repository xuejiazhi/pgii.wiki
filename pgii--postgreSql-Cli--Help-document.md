# Description

**A postgreSql Cli tool**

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

### 2.1.1 use db | database

#### Function Description

```bash
Function: Used to select a database. After data is selected, you can run show db 
          or show selectdb to view the selected database
Usage:    use  db|database <dbName>;
          <dbName>   Data name
```
#### Instruction example
> ![image](https://user-images.githubusercontent.com/16795993/227183871-702ab1b8-c629-4241-820b-4bea6854af3c.png) <br />
> Run the preceding command to select the database and run the "show db" command. You can view the currently selected database <br/> 
> ![image](https://user-images.githubusercontent.com/16795993/227184971-27d98067-fbaa-4f83-9a17-7ff5a18a3bc9.png)
> Run the "show selectdb" command to select the database. You can view the currently selected database <br/> 
> ![image](https://user-images.githubusercontent.com/16795993/227186853-d1f2488f-283c-40f8-bc9d-5d5056743d1a.png)

### 2.1.2 use sc|schema
#### Function Description
```bash
Function: This command is used to select a database schema. After selecting a database schema, 
          run the show sc or show schema command to view the selected schema
Usage:    use sc|schema <schemaName>
          schemaName Schema name
```
####instruction Example 

> ! [image](https://user-images.githubusercontent.com/16795993/227189726-8c134521-ca75-40e9-8d3b-8ef6ae30684d.png)<br />
>  Run the preceding command to select the database mode and run the show sc command. You can view the currently selected database schema <br />
> ! [image](https://user-images.githubusercontent.com/16795993/227190033-0062755a-a237-47df-8c54-b8d270956ba5.png)<br />
> Run the show selectdb command to select the database mode. You can view the currently selected database schema <br />
> ! [image](https://user-images.githubusercontent.com/16795993/227190241-1608d059-0d1c-4cfb-a642-18b53aaa1366.png)