## 色彩和样式  
|符号|颜色|
|----|----|
|b|blue|
|g|green|
|r|red|
|c|cyan|
|m|magenta|
|y|yellow|
|k|black|
|w|white|


|线型|描述|
|---|----|
|'-'|solid|
|'--'|dashed|
|'-.'|dash_dot|
|':'|dotted|
|'None'|draw nothing|
|' '|draw nothing|
|''|draw nothing| 

|标记|描述|
|----|----|
|"o"|circle|
|"v"|triangle_down|
|"s"|square|
|"p"|pentagon|
|"*"|star|
|"h"|hexagon1|
|"+"|plus|
|"D"|diamond|

```

import pylab as pl
import numpy as np

pl.figure(figsize=(8,6), dpi=100)
t = np.arange(0, 4, 0.1)
pl.plot(t,t, color = 'red', linestyle = '-', linewidth = 3, label = 'Line 1')
pl.plot(t, t+2, color = 'green', linestyle = '', marker = '*', linewidth = 3, label = 'Line 2')
pl.plot(t, t**2,color = 'blue', linestyle = '', marker = '+', linewidth = 3, label = 'Line 3' )
pl.legend(loc = 'upper left')
```
