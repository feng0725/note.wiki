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