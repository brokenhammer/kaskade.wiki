# Simple example to use field and grid API
```python
from kaskade.field.grid import Grid, meshgrid
from kaskade.field.field import make_coord_field, _eval, sin
from kaskade.field.global_ctx import _init
import numpy as np

_init()
grid_x = Grid([[1,2,3,4,5]])
grid_y = Grid([[2,4,6,8,10]])
grid_xy = meshgrid(grid_x, grid_y)

(coord_x,) = make_coord_field(grid_x)
(coord_y,) = make_coord_field(grid_y)

ff = coord_x + sin(coord_y)
_eval([ff])
print(ff.data)

np_x = np.array([1,2,3,4,5])
np_y = np.array([2,4,6,8,10])
x2d, y2d = np.meshgrid(np_x, np_y)
np_xy = x2d + np.sin(y2d)
print(np_xy)
```
Outpus:
```
[1.90929743 2.90929743 3.90929743 4.90929743 5.90929743 0.2431975
 1.2431975  2.2431975  3.2431975  4.2431975  0.7205845  1.7205845
 2.7205845  3.7205845  4.7205845  1.98935825 2.98935825 3.98935825
 4.98935825 5.98935825 0.45597889 1.45597889 2.45597889 3.45597889
 4.45597889]
[[1.90929743 2.90929743 3.90929743 4.90929743 5.90929743]
 [0.2431975  1.2431975  2.2431975  3.2431975  4.2431975 ]
 [0.7205845  1.7205845  2.7205845  3.7205845  4.7205845 ]
 [1.98935825 2.98935825 3.98935825 4.98935825 5.98935825]
 [0.45597889 1.45597889 2.45597889 3.45597889 4.45597889]]
```

# Simple example to use lower level node API
```python
from kaskade.pyir.graph import Graph
from kaskade.pyir.typing import DType
gg = Graph()

x = gg.new(5, "x", DType.Double)
x[1] = x[2] + 3
y = -x + 0.1
x[:] = -x + 0.1
y[4] = 5.5
z = gg.add_node("z", x+y)
out = gg.compile_and_run(outputs=[x,y,z], inputs={x:list(range(5))})

print(out[0])
print(out[1])
print(out[2])
```
ouputs
```
[ 0.1 -4.9 -1.9 -2.9 -3.9]
[ 0.1 -4.9 -1.9 -2.9  5.5]
[ 0.2 -9.8 -3.8 -5.8  1.6]
```