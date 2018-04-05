```
x = tempdf.groupby['month'].count()
```
```
quotesdf.groupby('month').count()
Out[20]: 
       close  high  low  open  volume
month                                
1         21    21   21    21      21
2         19    19   19    19      19
3         21    21   21    21      21
4         19    19   19    19      19
5         22    22   22    22      22
6         22    22   22    22      22
7         20    20   20    20      20
8         23    23   23    23      23
9         20    20   20    20      20
10        22    22   22    22      22
11        21    21   21    21      21
12        20    20   20    20      20
```
## 统计近一年每个月的总成交量
```
tempdf.groupby['month'].sum().volume
mean()
min()m
max()
```
```quotesdf.groupby('month').sum().volume
Out[22]: 
month
1     81900600
2     88312400
3     78495700
4     81920800
5     66075700
6     77467900
7     71355200
8     66388800
9     64969800
10    77019400
11    61227900
12    65046400
Name: volume, dtype: int64
```
## 如果更高效统计近一年每个月的总成交量  
```
a = quotesdf.groupby('month').volume.sum()

a
Out[31]: 
month
1     81900600
2     88312400
3     78495700
4     81920800
5     66075700
6     77467900
7     71355200
8     66388800
9     64969800
10    77019400
11    61227900
12    65046400
Name: volume, dtype: int64
```