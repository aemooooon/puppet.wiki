```python
print([i*2 for i in range(10) if i%2==1])

list_x = [1,3,5]
list_y=[2,4,6]
print(list(map(lambda x,y: x*y,list_x,list_y))) # list comprehensions


items=[1,2,3,4,5]
print(list(map(lambda x:x**2, items))) # map
print(list(filter(lambda x:x>=3,items))) # filter
from functools import reduce
print(reduce((lambda x,y: x*10+y),items)) # reduce
```