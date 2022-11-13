In version 0.1.0, the `Matrix` class provided three variations of a [mapping function](https://en.wikipedia.org/wiki/Map_(higher-order_function)) in the form of instance methods - these no longer exist in any new matrix class due to better inheritance support started under version 0.2.0.

Why does better inheritance support inhibit these features? It comes down to return types - all of the methods would either be forced to return a generic `Matrix` instance to allow the inner mapping function the freedom to return anything, or the methods would be forced to constrain the inner mapping function's return type, so that the resultant `Matrix` instance may be narrowed to a more appropriate sub-class.

The solution to this problem, as decided in 0.2.0, is to not provide mapping functions at all - the built-in [`map()`](https://docs.python.org/3/library/functions.html#map) function allows its inner function to return anything by being a free-standing iterator, and this iterator can be unpacked by any matrix class of the user's choice. This better integrates matrices with Python, and solves our dilemma entirely - the only downfall is that certain mapping expressions are a bit harder to describe.

For element-wise mapping, recall that `Matrix` instances perform element-wise iteration by default (in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order)):

```python
>>> a = Matrix([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,
... ], nrows=3, ncols=3)
```

```python
>>> b = Matrix(map(lambda x: -x, a), *a.shape)
>>> print(b)
|       -1       -2       -3 |
|       -4       -5       -6 |
|       -7       -8       -9 |
(3 × 3)
```

For row or column-wise mapping, the `slices()` method can be used:

```python
>>> import itertools
>>>
>>> # For iterable returns, the default constructor can be used if
>>> # the iterator is flattened
>>>
>>> values = map(Matrix.reverse, a.slices())
>>>
>>> c = Matrix(itertools.chain.from_iterable(values), *a.shape)
>>> print(c)
|        3        2        1 |
|        6        5        4 |
|        9        8        7 |
(3 × 3)
>>>
>>> # Matrix.infer() can also be used for this, but its resultant
>>> # shape can be unclear
>>>
>>> values = map(Matrix.reverse, a.slices())
>>>
>>> c = Matrix.infer(values)
>>> print(c)
|        3        2        1 |
|        6        5        4 |
|        9        8        7 |
(3 × 3)
```

```python
>>> import statistics as stats
>>>
>>> # For scalar returns, the default constructor can be used
>>>
>>> d = Matrix(map(stats.mean, a.slices()), a.nrows)
>>> print(d)
|        2 |
|        5 |
|        8 |
(3 × 1)
```

Of course, the results emitted by `map()` can be redirected to other things beyond new `Matrix` instances - this is simply to show some common mapping patterns for scenarios where a new `Matrix` instance is desired.
