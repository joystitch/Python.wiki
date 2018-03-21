- 1
```
print('There are %d punctuation marks.' %(count))
```
format_string %(argument_to_convert)

**Example:**
```
s1 = 'Hello, World!'
s2 = s1[:7] + 'Python!'
j = 0
for i in s2[:]:
    if i in [',','!','?','.']:
        j += 1
print(s2)
print('There are %d punctuation marks.' %(j))
```

- 2
```
print('There are {0:d} punctuation marks.'.format(count))  #{0:d}其中数字表示参数对应的序号，d是格式说明符
```
format_string.format(argument_to_convert)  

**Example:** 
```
s1 = 'Hello, World!'
s2 = s1[:7] + 'Python!'
j = 0
for i in s2[:]:
    if i in [',','!','?','.']:
        j += 1
print(s2)
print('There are {0:d} punctuation marks.'.format(j))
```
- 3 类型说明符  

|字符|描述|  
|:---|:---|  
|b|二进制，以2为基础输出数字|
|o|八进制，以8为基数输出数字|
|x|十六进制，以16为基数输出数字，9以上的数字用小写字母（类型符为x时用大写字母）表示|
|c|字符，将整数转换成对应的Unicode字符输出|
|d|十进制整数，以10为基数输出数字|
|f|浮点数，以浮点为基数输出数字|
|e|指数记法，以科学计数法输出数字，用e（类型符是E时用大写E）表示幂
|+m.nf|输出带符号（若整数输出“+”号）的数，保留n位小数，整数输出占m列（若实际宽度超多m则突破m的限制）|
|<|左对齐，默认用空格填充右边|
|0>5d|右对齐，用0填充左边，宽度为5|
|^|居中对齐|
|{{}}|输出一个{}|

[对齐说明符][符号说明符][最小宽度说明][.精度说明符][类型说明符]  

**Examples:**  
```
print("Age:{0:<5d}, Height:{1:5.2f}".format(age,height))
Age:21   , Height: 1.76
```
