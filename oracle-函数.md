## 四舍五入
  1. 语法  
    ``` ROUND(n[,m]) ```    n表时进行四舍五入的值    m表时保留小数点后几位或前几位  
  2. 例子  
    ``` SELECT round(23.4),round(23.45,1),round(23.45,-1) from dual; ```  

## 取整函数
  1. CEIL()  
  2. floor()
  3. 例子  
    ``` select ceil(23,45), floor(23.45) from dual; ``` 

## 绝对值
  1. abs()  
  2. 例子  
    ``` select abs(23.45),abs(-23),abs(0) from dual; ```  
## 取余
  1. MOD()  
  2. 例子  
    ``` select mod(5,2) from dual; ```  
## M的N次幂  
  1. POWER(m,n)  
  2. 例子  
    ``` select power(2.3), power(null,2) from dual; ```  
## 平方根
  1. SQRT()
  2. 例子:  
    ``` select sqrt(16) from dual; ``` 

##  三角函数
  1. SIN(n)  ASIN(n)  COS(n)  ACOS(N) TAN(n) ATAN(n)  n 为弧度  
  2. 例子  
    ``` select sin(3.124) from dual; ```  

## 大小写转换函数
  1. UPPER(char) 转换成大写
  2. LOWER(char) 转换成小写
  3. INITCAP(char) 首字母大写
    ``` select upper('adde'),lower('ADe'),initcap('asd') from dual;

## 获取子字符串函数
  1. SUBSTR(char,[m,[n]]) m 开始位置 n几个字符可省略  
    ``` SUBSTR('abcde',2,3) // bdc ``` 
    ``` select substr('abcde',2,3) ,substr('abcde',2) ,substr('abcde',-2,1) from dual; ```  
## 获取长度函数
  1. LENGTH(char)
    ``` select length('abc') from dual; ``` 

##  字符串连接函数 
  1. CONCAT(char1,char2) 与|| 操作符的作用一样  
    ``` select concat('ab','cb') from dual; ```
    ``` select 'ab' || 'cd' from dual; ```

## 去除子串函数 
  1. TRIM(c2 FROM c1)  从字符串c1中去除字符串c2  
    ``` select trim('a' from 'abcde') from dual; // bcde ```
  2. LTRIM(c1[,c2]) 从c1当中去除c2 从头开始去掉一个  
    ``` select ltrim('ababaa','a') from dual; ```
  3. RTRIM(c1[,c2]) 从c1的尾部开始去除  
    ``` select rtrim('ababaa', 'a') from dual; ``` 
  4. TRIM(c1) 去除首尾空格  
    ``` select trim(' abc ') from dual; ``` 

## 替换函数
  1. REPLACE(char,s_string[,r_string])  
    ``` select replace('abcaaade' , 'a', 'A') from dual; ``` 

## 系统时间
  1. SYSDATE 默认格式: DD-MON-RR  
    ``` select sysdate from dua; ``` 
  2. ADD_MONTHS(data,i) 返回在指定日期上添加的月份  
    ``` select add_months(sysdate,3),add_months(sysdate,-3) from dual; ``` 
  3. NEXT_DAY(date,char)  如何char是'星期一',返回date指定日期的下周一是哪天  
    ``` select next_day(sysdate,'星期一') from dual; ``` 
  4. LAST_DAY(date) 
    ``` select last_day(sysdate) from dual; ```
  5. MONTH_BETWEEN(date1, date2)  两个日期之间的相隔的月份  
    ``` select months_between('20-5月-15','10-1月-15') from dual; ```  
  6. EXTRACT(date FROM datetime) 
    ``` select extract((year|| month || day) from sysdate) from dual; ``` 

## 转换函数 
  1. 日期转换成字符的函数
    ``` 例子:  TO_CHAR(date[,fmt[,params]])  date将要转化的日期, fmt:转换的格式  ``` 
    ``` select to_char(sysdate, 'YYYY-MM-DD HH24:MI:SS') from dual; ```
  2. 字符转换成日期的函数  
    ``` TO_DATE(char[,fmt[,params]]) params: 用于指定日期的语言  
    ``` select to_date('2015-05-22','YYYY-MM-DD') from dual; ``` 
## 数字转换成字符的函数  
    TO_CHAR(number[,fmt]) 
        1. 9: 显示数字并忽略前面的0
        2. 0: 显示数字,位数不足,用0补齐
        3. .或D: 显示小数点
        4. ,或G: 显示千分符 
        5. $: 美元符号
        6. S:加正负号(前后都可以)
    ``` select "TO_CHAR"(12345.123123,'$99,999.999') from dual; ```  
  
## 字符转换成数字的函数 
  1. TO_NUMBER(char[,fmt]) fmt 是转换的格式,可以省略  
    ``` select to_number('$1,000','$9999') from dual; // 我试了报错 ``` 

## 查询中使用函数
  1. 在查询中使用字符函数  
    ``` select substr(cardid,7,8) from users; ```  截取
    ``` select replace(salary,'0','信息技术') from users; ```  替换 
    ``` select mod(salary,10) from users; ``` 取余
  2. 在查询中使用日期函数  
    ``` select EXTRACT(year FROM regdate) from users; ``` 获取年份
    ``` select * from users where extract(month from regdate) = 5; ``` 月份为5的数据 