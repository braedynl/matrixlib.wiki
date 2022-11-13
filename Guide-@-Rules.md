In NumPy, there's the concept of [axes](https://numpy.org/doc/stable/glossary.html#term-axis), which is essentially just a number that corresponds to an array's dimension (e.g., for two dimensions, 0 corresponds to the rows and 1 corresponds to the columns).

Matrices have a similar system, but are instead called *rules*. They come packaged inside an [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum) of just two members:

```python
class Rule(IntEnum):
    ROW = 0
    COL = 1
```

Due to their `int` mix-in, members are usable as an index that retrieves its corresponding dimension from a matrix shape (or any collection that supports indexing, and follows indexing convention). In some cases, you may see documentation and code reference the rule's "inverse", which is simply the rule corresponding to the other dimension - equivalent to `Rule(not rule)`.

Typically, a method that can be interpreted for either dimension will have a keyword argument, `by`, that takes a `Rule` member - emphasizing to the reader that you're doing some matrix operation *by* row or column:

```python
>>> a = Matrix([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,
... ], nrows=3, ncols=3)
>>>
>>> a.flip(by=Rule.ROW)  # Row-rule is the default for all methods that use rules
>>> print(a)
|        7        8        9 |
|        4        5        6 |
|        1        2        3 |
(3 × 3)
>>>
>>> a.flip(by=Rule.COL)
>>> print(a)
|        9        8        7 |
|        6        5        4 |
|        3        2        1 |
(3 × 3)
```

Rules are not accepted as arguments to all methods, but its usage as terminology may appear in some error messages, even when rules are seemingly uninvolved. Members of the `Rule` enum support equality with their integer values, but this *does not* mean that integers may be passed to the `by` keyword argument in all cases.
