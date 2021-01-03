# Simple example to use kaskade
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