```python
import numpy as np

a = np.array([10, 30, 40, 50, 100])
print("Array:", a)

b = np.linspace(1, 10, 6)
print("Linspace:", b)

c = np.arange(10)
print("Arange:", c)


e = np.arange(10, 1, -1)
print("Arange with step:", e)

f = np.zeros(5)
print("Zeros:", f)


print("First three elements:", a[0:3])
print("Elements from index 2:", a[2:])

print("Sorted array:", np.sort(a))
