### 创建字典的方式  
- 1  
`ainfo = {'Wangdachun':3000, 'Niuyun':2000, 'Linling':4500, 'Tianqi':8000}`  
- 2
```
>>> info = [('Wangdachui',3000),('Niuyun',200), ('Liuling', 4000)]
>>> binfo = dict(info)
>>> binfo
{'Wangdachui': 3000, 'Niuyun': 200, 'Liuling': 4000}
```  
- 3  
```
>>> cinfo = dict([['Joy', 2000],['Alina', 3000], ['Bruce',4000]])
>>> cinfo
{'Joy': 2000, 'Alina': 3000, 'Bruce': 4000}
```  
- 4
```
>>> dinfo = dict(Joy = 3000, Alina = 4000, Bruce = 5000)
>>> dinfo
{'Joy': 3000, 'Alina': 4000, 'Bruce': 5000}
```  
### 创建列表时设置默认值  
```
>>> aDict = {}.fromkeys(('A','B','C'),3000)
>>> aDict
{'A': 3000, 'B': 3000, 'C': 3000}  
>>> sorted(aDict)
['A', 'B', 'C']
```  
##  生成字典  
```
>>> name = ['Joy','Alina','Bruce']
>>> salaries = [200,300,230]
>>> dict(zip(name, salaries))
{'Joy': 200, 'Alina': 300, 'Bruce': 230}
```
## 字典的基本操作  
```
>>> ainfo = {'A':200, 'B':300, 'C':400}
>>> ainfo['A']
200
>>> ainfo['A'] = 9999
>>> ainfo
{'A': 9999, 'B': 300, 'C': 400}
>>> ainfo['D']= 1000
>>> ainfo
{'A': 9999, 'B': 300, 'C': 400, 'D': 1000}
>>> 'E' in ainfo
False
>>> 'A'in ainfo
True
>>> ainfo
{'A': 9999, 'B': 300, 'C': 400, 'D': 1000}
>>> del ainfo['D']
>>> ainfo
{'A': 9999, 'B': 300, 'C': 400}
```  
## 字典相关使用小案例  
```

import requests
kw = {'q': 'Python dict'}
r = requests.get('https://www.bing.com/search',params = kw)
print(r.url)
print(r.text)
```
## 可变长关键字参数（字典）
```
def func(arg1,*argt, **argd):
    print(arg1)
    print(argt)
    print(argd)

func('Hello','A','B','C',a1=1, a2=2, a3=3)
Hello
('A', 'B', 'C')
{'a1': 1, 'a2': 2, 'a3': 3}
```