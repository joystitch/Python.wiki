enumerate() 函数用于将一个可遍历的数据对象(如列表、元组或字符串)组合为一个索引序列，同时列出数据和数据下标，一般用在 for 循环当中。

### 语法  
`enumerate(sequence, [start=0])`  

### 参数  
sequence -- 一个序列、迭代器或其他支持迭代对象。
start -- 下标起始位置。  

### 返回值  
返回 enumerate(枚举) 对象。  

### Examples:  
- 1 
```
weekday  = ['Mon','Tue','Wed','Thur','Fri']
weekend = ['Sat','Sun']
weekday.extend(weekend)
# =============================================================================
# a = 1
# for item in weekday:
#     print(a,' ', item)
#     a += 1
# =============================================================================
for i,j in enumerate(weekday):
    print(i+1, j)
```
- 2  
```
>>> season = ['Spring','Summer','Autumn','Winter']
>>> list(enumerate(season))
[(0, 'Spring'), (1, 'Summer'), (2, 'Autumn'), (3, 'Winter')]
>>> list(enumerate(season, start=2))
[(2, 'Spring'), (3, 'Summer'), (4, 'Autumn'), (5, 'Winter')]
```