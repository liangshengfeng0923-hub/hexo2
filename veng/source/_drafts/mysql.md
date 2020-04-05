### create 指令

#### 创建表

```shell
create table [database_name.]table_name (column_name column_type ,...,primary key(column_name,...));
```

### select 指令

#### 查询某表指定列数据

```shell
select column_name,...  from [database_name.]table_name;
```

#### 查询某表全部列数据

```shell
select * from [database_name.]table_name;
```

### alter 指令

#### 修改列的类型

```shell
alter table [database.]table_name modify column_name column_type;
```

示例：修改字符串长度

![1584093057251](mysql/assets/1584093057251.png)

#### 修改列名以及类型

```shell
alter table [database.]table_name change column_name new_column_name column_type;
```

#### 修改表名

```shell
alter table [database.]table_name rename to new_table_name;
```

#### 添加列

```shell
alter table [database.]table_name add column_name column_type;
```

#### 删除主键

```shell
alter table [database.]table_name drop primary key;
```

#### 添加主键

```shell
alter table [database.]table_name add primary key(column_name,...);
```

### 修改表结构(添加索引)

```shell
alter table [database.]table_name add index index_name(column_name,...);
```

### desc 指令

#### 查看表的信息概况

```shell
desc [database.]table_name;
```

示例：

![1584092085053](mysql/assets/1584092085053.png)

### truncate 指令

#### 清空某表

```shell
truncate table [database.]table_name;
```

### show 指令

#### 查看所有数据库.

```shell
show databases;
```

#### 查看表的创建信息

```shell
show create table [database.]table_name;
```

示例：

![1584091951728](mysql/assets/1584091951728.png)

会显示表的创建`sql`语句。

#### 显示索引信息

```shell
show index from [database.]table_name;
```

