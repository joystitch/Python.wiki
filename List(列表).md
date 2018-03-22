### 可扩展的容器对象

```
>>> alist = list("Hello")
>>> alist
['H', 'e', 'l', 'l', 'o']
>>> alist = list("hello")
>>> alist
['h', 'e', 'l', 'l', 'o']
>>> alist[0]
'h'
>>> alist
['h', 'e', 'l', 'l', 'o']
>>> alist[0] = 'H'
>>> alist
['H', 'e', 'l', 'l', 'o']
```

### 包含不同类型对象  
`>>> blist= [1,2,'a',3,5]`  

### 序列自带的函数  
sorted()
append()
extend()
pop()  
```
>>> numList = [3,11,5,8,16,1]
>>> fruitlist = ['apple','pear','peach','pineapple']
>>> numList.sort(reverse = True)
>>> numList
[16, 11, 8, 5, 3, 1]
>>> fruitlist.sort(key=len)
>>> fruitlist
['pear', 'apple', 'peach', 'pineapple']
```

### 列表解析  
--- 常用于修改列表

```
[ expression for expr in sequence1
             for expr2 in sequence2
             for exprN in sequenceN
             if condition]

```
**Examples** 
```
>>> [x for x in range(10)]
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
>>> [x**2 for x in range(10)]
[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
>>> [x**2 for x in range(10) if x <3]
[0, 1, 4]
>>> [x**2 for x in range(10) if x**2 < 50]
[0, 1, 4, 9, 16, 25, 36, 49]
>>> [(x+1,y+1) for x in range(2) for y in range(2)]
[(1, 1), (1, 2), (2, 1), (2, 2)]
```
 ### 通过圆括号来创建生成器表达式  
--- 动态创建列表，简单灵活有用
```
>>> sum(x for x in range(10))
45
```