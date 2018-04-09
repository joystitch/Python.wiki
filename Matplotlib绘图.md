## Matplotlib绘图  - 最著名的Python绘图库,主要用于二维绘图  
- 画图质量高
- 方便快捷的绘图模块（1）绘图API - pyplot模块  （2）集成库 - pylab模块  

### NumPy数组也可以作为Matplotlib的参数  
#### 折线图，散点图
```
import numpy as np

import matplotlib.pyplot as plt

t = np.arange(0.,4.,0.1)

plt.plot(t,t,t,t+2,t,t**2)

plt.plot(t,t,'*', t,t+2,'*',t,t**2,'o')
```
