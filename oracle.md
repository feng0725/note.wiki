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
## 主键约束
1. 在创建表时设置主键约束
    1. 语法  
    ``` CREATE TABLE table_name (column_name datatype PRIMARY KEY,...); ```
    2. 例子 新建表并给id设置一个主键约束  
    ``` create table userinfo_p (id number(6,0) primary key, username varchar2(20), userpwd varchar2(20)); ```

2. 联合主键
    1. 语法  
    ``` CONSTRAINT constraint_name PRIMARY KEY (column_name1,...); ```
    2. 例子 新建表时 设置id和username为联合主键  
    ``` create table userinfo_p1 (id number(6,0), username varchar2(20), userpwd varchar2(20), constraint pk_id_username primary key(id, username)); ```

3. 修改表时添加主键约束  
    1. 语法
    ``` ADD CONSTRAINT constraint_name PRIMARY KEY(column_name1,...); ```
    2. 例子: 

4. 更改约束名称  
    1. 语法  
    ``` RENAME CONSTRAINT old_name TO new_name; ```  
    2. 更改userinfo表的主键名为new_pk_id  
    ```  alter table userinfo rename constraint pk_id to new_pk_id; ```

5. 禁用约束  
    1. 语法  
    ``` DISABLE|ENABLE CONSTRAINT constraint_name ; ```  
    2. 例子 禁用userinfo的new_pk_id 约束;  
    ``` alter table userinfo disable constraint new_pk_id; ```
    3. 语法  
    ``` DROP CONSTAINT constraint_name; ```
    4. 例子, dorp表  
    ``` alter table userinfo drop constraint new_pk_id; ```
    5. 语法  
    ``` DROP PRIMARY KEY[CASCADE] ```
    6. 例子  
    ``` alter table userinfo_p drop primary key; ```

## 外键约束

## 查询
1. 语法
    ``` SELECT [DISTINCT] column_name1,... | * FROM table_name [WHERE conditions]; ```
2. 设置别名
    1. 语法  
    ``` SELECT column_name AS new_name,... FROM table_name; ``` PS: AS可以省略.用空格隔开新旧字段即可  
    2. 例子  
    ``` select id as 编号 ,username as  用户名, salary  工资 from users;  ```  
    3. 例子  
    ``` select distinct username as 用户名 from users; ``` distinct 去除重复  
## 运算符和表达式
  1. 算术运算符  
  ```  select id,username,salary +200 from users; ``` salary 结果+200 
  2. 比较运算符  
  ``` select username from users where salary > 800; ``` 值大于800的显示   
  ``` select username from users where salary > 800 AND salary <> 1500; ``` ``` <> ```不等于

## 模糊查询  
  1. 通配符(_,%)  
    _代表一个字符,%可以代表0到多个任意字符;  

  2. 例子 开头字母为a的  
    ``` select * from users where username like 'a%'; ```
  3. 例子 查询第二字字母为a的  
    ``` select username from users where username like '_a%'; ```
  4. 例子 包含a的  
    ``` select username from users where username like '%a%'; ```

## 范围查询
  1. 语法  
    ``` BETWEEN ... AND ``` 
  2. 例子  800-2000的值  
    ``` select * from users where salary between 800 and 2000;  ```
  3. 例子  查询用户名为aaa或bbb的
    ``` select * from users where username in ('aaa','dfe'); ``` 

## 排序
  1. 语法 DESC 升序 ASC 降序  
    ```SELECT ... FROM ... [WHERE...] ORDER BY column1 DESC/ASC,... ```
  2. 例子  
    ``` select * from users  ORDER BY salary ASC ,id desc; ```

## case ... when 语句
  1. 语法  
    ``` CASE column_name WHEN value1 THEN result1,... [ELSE result] END ``` 
  2. 例子  
    ``` select username ,case username when 'aaa' then '计算机部门' when 'dfe' then '市场部门' else '其他部门' end as 部门 from users; ```
  3. 语法  
   ``` CASE WHEN column_name = value1 THEN result1,...[ELSE result] END ``` 
  4. 例子  
    ``` select username , case when username='aaa' then '计算机部门' when username='efd' then '市场部' else '其他部门' end as 部门 from users; ``` 
  5. 例子  
    ``` select username ,case when salary < 800 then '工资低' when salary > 5000 then '工资高' end as 工资水品 from users; ```

## decode 函数的使用
  1. 语法  
    ``` decode(column_name,value1,result1,...,defaultvalue); ```
  2. 例子  aaa-计算机部门  bbb-市场部门  
    ``` select username ,decode(username, 'aaa','计算机部门' ,'bbb', '市场部门','其他') as 部门 from users; ``` 