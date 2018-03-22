 - ### 元组用（）表示，列表用[]表示  
**Examples:**
```
>>> 2014,
(2014,)
>>> Tuple1  = (['Monday',1],2,3)
>>> Tuple1
(['Monday', 1], 2, 3)
>>> Tuple1[0][1]
1
>>> len(Tuple1)
3
>>> Tuple1[1:]
(2, 3)
```  
- ### 列表元素可以改变，元组元素不可以改变    
```
>>> alist = ['AXP', 'BA', 'CAT']
>>> btuple = ('AXP', 'BA', 'CAT')
>>> alist[0] = 'HA'
>>> alist
['HA', 'BA', 'CAT']
>>> btuple[0] = 'HA'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment
```

- ### 元组与列表虽然相似，但是使用的方法和函数也会有所区别，因为元组不可变  
```
>>> a = (4,234,5,2)
>>> sorted(a)
[2, 4, 5, 234]
>>>
>>> a
(4, 234, 5, 2)
>>> a.sort()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'tuple' object has no attribute 'sort'
```

- ### 元组的作用
1. 在映射类型中当作键使用
2. 函数的特殊类型参数
3. 作为函数的特殊返回值  

**可变长位置参数（元组）**  
```
def foo(args1, *argst):
    print(args1)
    print(argst)
foo('hello','a','b','c')
hello
('a', 'b', 'c')
```
**元组作为函数特殊返回类型** 
```
def foo():
    return 1,2,3
foo()
Out[175]: (1, 2, 3)
```


