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