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

