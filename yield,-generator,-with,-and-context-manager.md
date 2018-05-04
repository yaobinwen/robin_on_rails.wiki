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

---

See the [Specification: The 'with' Statement](https://www.python.org/dev/peps/pep-0343/#id38):

> A new statement is proposed with the syntax:
>
> ```python
> with EXPR as VAR:
>     BLOCK
> ```
>
> Here, 'with' and 'as' are new keywords; EXPR is an arbitrary expression (but not an expression-list) and VAR is a single assignment target. It can not be a comma-separated sequence of variables, but it can be a parenthesized comma-separated sequence of variables. (This restriction makes a future extension possible of the syntax to have multiple comma-separated resources, each with its own optional as-clause.)
>
> The "as VAR" part is optional.
>
> The translation of the above statement is:
> ```python
> mgr = (EXPR)
> exit = type(mgr).__exit__  # Not calling it yet
> value = type(mgr).__enter__(mgr)
> exc = True
> try:
>     try:
>         VAR = value  # Only if "as VAR" is present
>         BLOCK
>     except:
>         # The exceptional case is handled here
>         exc = False
>         if not exit(mgr, *sys.exc_info()):
>             raise
>         # The exception is swallowed if exit() returns true
> finally:
>     # The normal and non-local-goto cases are handled here
>     if exc:
>         exit(mgr, None, None, None)
