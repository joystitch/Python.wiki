eval(): 将字符串string对象转化为有效的表达式参与求值运算返回计算结果。  
**Syntax**  
`eval(expr, globals=None, locals=None)`  
**Discripton**  
_**expr:**_ (required)expr can be any valid Python expression  
_**globals:**_ (optional) Global namespace to use while executing the source. It must be a dictionary. If not provided then the current global namespace will be used.  
_**local:**_(optional) Local namespace to use while executing the source. It can be any mapping. If omitted, it defaults to globals dictionary.
```
>>> eval("[1,2,3,]")
[1, 2, 3]
>>> eval("{1:'a',2:'b',3:'c'}")
{1: 'a', 2: 'b', 3: 'c'}
>>> 
```