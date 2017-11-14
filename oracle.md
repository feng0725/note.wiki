## showuser
查看当前登录的用户
## dba_users
用户信息表

## 操作表
```
create table table_name(column_name datatype,...); 创建表
alter table table_name add/modify column_name datatypes;增加字段/修改字段数据类型

alter table table_name drop column column_name ;删除字段

alter table table_name rename column colume_name to new_column_name 修改字段名

rename table_name to new_table_name ;修改表名
truncate table table_name ;  表截断
drop table table_name; 删除表
```

1. 建表时复制
    1. 语法  
    ``` create table table_new as select column1,...|*   from table_old; ```

    2. 例子:复制所有到新表  
    ``` create table userinfo_new as select * from userinfo;  ```

    3.  列子:复制部门字段  
    ``` create table userinfo_new1 as select id,usernmae from us 1. rinfo;  ```

## 操作数据
1. 插入所有字段

```
insert into talbe_name values(colum_value,....);插入数据values里面写入所有字段的值;
列子:insert into  username values(1,'xxx','123');  字符串用单引号包起来
```
2. 插入指定字段
```
insert into table_name(key_name,key_name...) values(value,value...); 插入指定字段的值,第一个括号内写字段名,第二个括号内写字段值;
例子: 往username的表里插入id,username,userpwd
insert into userinfo(id,username,userpwd) values(2,'yyy','123');
```

## 查询
1. 查询一个表内的所有数据
```
select * from table_name;
```
2. 查询指定字段
```
select username,userpwd from userinfo;
```