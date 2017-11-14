## showuser
查看当前登录的用户
## dba_users
用户信息表

## 操作表
1. 创建表  
    ```create table table_name(column_name datatype,...); ```

2. 增加字段/修改字段数据类型   
    ``` alter table table_name add/modify column_name datatypes; ```

3. 删除字段  
    ``` alter table table_name drop column column_name ; ```

4. 修改字段名  
    ``` alter table table_name rename column colume_name to new_column_name;  ``` 

5.  修改表名
  ``` rename table_name to new_table_name ; ```

6. 表截断   
  ``` truncate table table_name ;  ```

7. 删除表  
  ``` drop table table_name; ```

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
insert into table_name(key_name,key_name...) values(value,value...);   插入指定字段的值,第一个括号内写字段名,第二个括号内写字段值;
例子: 往username的表里插入id,username,userpwd
insert into userinfo(id,username,userpwd) values(2,'yyy','123');
```
3. 在添加时复制
    1. 语法  
    ``` insert into table_new [(column1,...)] select column1,... | *  from table_old; ```
    2. 例子: 插入所有  
    ``` insert into uesrinfo_new select * from userinfo; ```
    3. 例子: 插入字段  
    ``` insert into userinfo_new(id,username) select id,username from userinfo; ```

## 查询
1. 查询一个表内的所有数据  
  ``` select * from table_name; ```

2. 查询指定字段  
  ```select username,userpwd from userinfo; ```

## update语句
1. 语法  
  ``` update table_name set column1 = value1,... [where conditions]; ```
2. 例子: 修改字段的所有值为'111111'  
  ``` update userinfo set userpwd = '111111'; ```
3. 例子: 修改多个字段值  
  ``` update userinfo set userpwd = '111', email ='111@126.com'; ```
4. 例子: 只更新username为'xxx'的密码为'123456'  
  ``` update userinfo set userpwd = '123456' where username = 'xxx'; ```
## delete 删除语句
1. 语法  
  ``` delete from table_name [where conditions]; ```  
2. 列子: 删除所有  
  ``` delete from userinfo; ```
3. 列子: 删除特定  
  ``` delete from userinfo where username ='yyy'; ```

## 非空约束
1. 在创建表是设置非空约束  
  ``` create table table_name(column_name datatype not null,...) ; ```   

    1. 例子: 为username和userpwd 设置非空约束  
    ``` create table userinfo_1 (id number(6,0) , username varchar2(20) not null, userpwd varchar2(20) not null); ```

2. 在修改表示添加非空约束   
    ``` ALTER TABLE table_name MODIFY column_name datatype NOT NULL; ``` 

    1. 例子: 修改 userinfo表中的username字段改为非空约束  
    ``` alter table userinfo modify username varchar2(20) not null; ```

3. 修改表时 去除非空约束  
  ``` ALTER TABLE table_name MODIFY column_name datatype NULL; ```

    1. 例子 清除userinfo 表中的username的非空约束  
    ``` alter table userinfo modify usernamevarchar2(20) null; ```
