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
```