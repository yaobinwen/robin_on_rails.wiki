---

```python
def gen():
    print "Before yielding..."
    for i in [1, 2, 3]:
      yield i
    print "After yielding..."

g = gen()
for i in range(0, 4):
    print "x[{i}] = {x}".format(i=i, x=g.next())
```

Output:

```
Before yielding...
x[0] = 1
x[1] = 2
x[2] = 3
After yielding...
Traceback (most recent call last):
  File "y.py", line 10, in <module>
    print "x[{i}] = {x}".format(i=i, x=g.next())
StopIteration
```
