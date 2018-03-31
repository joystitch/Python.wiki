### ndarray的创建
```
import numpy as np

aArray = np.array([1,2,3])

aArray
Out[3]: array([1, 2, 3])

bArray = np.array([(1,2,3),(4,5,6)])

bArray
Out[6]: 
array([[1, 2, 3],
       [4, 5, 6]])


np.arange(1,5,0.5)
Out[7]: array([1. , 1.5, 2. , 2.5, 3. , 3.5, 4. , 4.5])

np.random.random((2,2))  #随机去2x2的随机数(0~1)
Out[8]: 
array([[0.21518987, 0.02651701],
       [0.3403081 , 0.52769803]])

np.linspace(1,2,10,endpoint=False)  #取1~2之前的等差数列10个，不包括最后一个数
Out[9]: array([1. , 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9])

np.ones([2,3])
Out[20]: 
array([[1., 1., 1.],
       [1., 1., 1.]])

np.zeros([2,2])
Out[21]: 
array([[0., 0.],
       [0., 0.]])

np.fromfunction(lambda i,j:(i+1)*(j+1),(9,9))
Out[23]: 
array([[ 1.,  2.,  3.,  4.,  5.,  6.,  7.,  8.,  9.],
       [ 2.,  4.,  6.,  8., 10., 12., 14., 16., 18.],
       [ 3.,  6.,  9., 12., 15., 18., 21., 24., 27.],
       [ 4.,  8., 12., 16., 20., 24., 28., 32., 36.],
       [ 5., 10., 15., 20., 25., 30., 35., 40., 45.],
       [ 6., 12., 18., 24., 30., 36., 42., 48., 54.],
       [ 7., 14., 21., 28., 35., 42., 49., 56., 63.],
       [ 8., 16., 24., 32., 40., 48., 56., 64., 72.],
       [ 9., 18., 27., 36., 45., 54., 63., 72., 81.]])
```

## ndarray数组属性
- 维度（dimension）称为轴（axis）,轴的个数成为秩（rank）
- 基本属性  
 1.ndarray.ndim(秩)  - 有几条轴
 2.ndarray.shape(维度)  
 3.ndarray.size(元素总个数)  
 4.ndarray.dtype（元素类型）  
 5.ndarray.itemsize(元素字节大小)  
```
x = np.array([(1,2,3),(4,5,6)])

x
Out[25]: 
array([[1, 2, 3],
       [4, 5, 6]])

x.ndim
Out[26]: 2

x.shape
Out[27]: (2, 3)

x.size
Out[28]: 6

y = np.arange(1,10,0.5)

y
Out[30]: 
array([1. , 1.5, 2. , 2.5, 3. , 3.5, 4. , 4.5, 5. , 5.5, 6. , 6.5, 7. ,
       7.5, 8. , 8.5, 9. , 9.5])

y.ndim
Out[31]: 1

y.shape
Out[32]: (18,)

y.size
Out[33]: 18
```

## ndarray的操作
```
print(aArray[1])
[4 5 6]

print(aArray[0:2])
[[1 2 3]
 [4 5 6]]

print(aArray[:,[0,1]])
[[1 2]
 [4 5]]

print(aArray[1,[0,1]])
[4 5]

for row in aArray:
    print(row)
    
[1 2 3]
[4 5 6]

bArray = aArray.reshape(3,2)

print(bArray)
[[1 2]
 [3 4]
 [5 6]]

aArray
Out[57]: 
array([[1, 2, 3],
       [4, 5, 6]])

aArray.resize(3,2)

aArray
Out[60]: 
array([[1, 2],
       [3, 4],
       [5, 6]])

bArray = np.array([1,3,7])

cArray = np.array([3,5,8])

np.vstack((bArray,cArray))
Out[64]: 
array([[1, 3, 7],
       [3, 5, 8]])

np.hstack((bArray,cArray))
Out[65]: array([1, 3, 7, 3, 5, 8])

```