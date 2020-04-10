---
date: 2020-04-08 18:22:04
title: mysql
category:
- 后台
tags:
- mysql
---

### create 指令

#### 创建表

```sql
create table [database_name.]table_name (column_name column_type ,...,primary key(column_name,...));
```

### select 指令

#### 查询某表指定列数据

```sql
select column_name,...  from [database_name.]table_name;
```
<!-- more -->
#### 查询某表全部列数据

```sql
select * from [database_name.]table_name;
```

### update 指令

#### 修改某表的数据符合条件的数据

```sql
update [database_name.]table_name set column_name=new_value,... [where clause]
```

### delete 指令

#### 删除表中符合条件的数据

```sql
delete from [database_name.]table_name [where clause]
```

> 如果没有指定条件[where clause],那么表中所有的数据都会删除.

### alter 指令

#### 修改列的类型

```sql
alter table [database.]table_name modify column_name column_type;
```

示例：修改字符串长度

![1584093057251](mysql/assets/1584093057251.png)

#### 修改列名以及类型

```sql
alter table [database.]table_name change column_name new_column_name column_type;
```

#### 修改表名

```sql
alter table [database.]table_name rename to new_table_name;
```

#### 添加列

```sql
alter table [database.]table_name add column_name column_type;
```

#### 删除主键

```sql
alter table [database.]table_name drop primary key;
```

#### 添加主键

```sql
alter table [database.]table_name add primary key(column_name,...);
```

### 修改表结构(添加索引)

```sql
alter table [database.]table_name add index index_name(column_name,...);
```

### desc 指令

#### 查看表的信息概况

```sql
desc [database.]table_name;
```

示例：

![1584092085053](mysql/assets/1584092085053.png)

### truncate 指令

#### 清空某表

```sql
truncate table [database.]table_name;
```

### show 指令

#### 查看所有数据库.

```sql
show databases;
```

#### 查看表的创建信息

```sql
show create table [database.]table_name;
```

示例：

![1584091951728](mysql/assets/1584091951728.png)

会显示表的创建`sql`语句。

#### 显示索引信息

```sql
show index from [database.]table_name;
```

