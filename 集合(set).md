## 什么是集合  
- 一个无序不重复的元素的组合  
- 可变集合（set）
- 不可变集合（frozenset） 
```
>>> aSet = set('hello')
>>> aSet
{'e', 'o', 'l', 'h'}
>>> bSet = frozenset('hello')
>>> bSet
frozenset({'e', 'o', 'l', 'h'})
>>> type(aSet)
<class 'set'>
>>> type(bSet)
<class 'frozenset'>  
```

## 集合比较
```
>>> aSet = set('sunrise')
>>> bSet = set('sunset')
>>> 'u' in aSet
True
>>> aSet == bSet
False
>>> aSet < bSet  ##集合中的'<'表示的事集合中元素是否包含于另一个集合
False
>>> set('sun') < aSet  
True
```  

## 集合关系运算
```
>>> aSet = set('sunrise')
>>> bSet = set('sunset')
>>> aSet & bSet
{'s', 'e', 'n', 'u'}
>>> aSet | bSet
{'e', 'r', 't', 's', 'i', 'n', 'u'}
>>> aSet - bSet
{'i', 'r'}
>>> aSet ^ bSet  ##对称差分，就是只属于A，但不属于B。与只属于B，但不属于A的元素和。
{'i', 'r', 't'}
>>> aSet -= set('sun')
>>> aSet
{'e', 'r', 'i'}
>>>
```
运算符可以符合  
&= |= -= ^=

## 集合内建函数
- 面向所有集合
```
aSet = set('sunrise')

bSet = set('sunset')

aSet.issubset(bSet)
Out[41]: False

aSet.intersection(bSet)
Out[42]: {'e', 'n', 's', 'u'}

aSet.difference(bSet)
Out[43]: {'i', 'r'}

cset = aSet.copy()

cset
Out[46]: {'e', 'i', 'n', 'r', 's', 'u'}
```
- 面向可变集合
```

aSet = set('sunrise')

aSet.add('l')

aSet
Out[49]: {'e', 'i', 'l', 'n', 'r', 's', 'u'}

aSet.remove('l')

aSet
Out[51]: {'e', 'i', 'n', 'r', 's', 'u'}

aSet.update('Yeah')

aSet
Out[53]: {'Y', 'a', 'e', 'h', 'i', 'n', 'r', 's', 'u'}

aSet.clear()

aSet
Out[55]: set()
```