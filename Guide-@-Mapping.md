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
|         -1         -2         -3 |
|         -4         -5         -6 |
|         -7         -8         -9 |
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
|          3          2          1 |
|          6          5          4 |
|          9          8          7 |
(3 × 3)
>>>
>>> # Matrix.infer() can also be used for this, but its resultant
>>> # shape can be unclear
>>>
>>> values = map(Matrix.reverse, a.slices())
>>>
>>> c = Matrix.infer(values)
>>> print(c)
|          3          2          1 |
|          6          5          4 |
|          9          8          7 |
(3 × 3)
```

```python
>>> import statistics as stats
>>>
>>> # For scalar returns, the default constructor can be used
>>>
>>> d = Matrix(map(stats.mean, a.slices()), nrows=a.nrows, ncols=1)
>>> print(d)
|          2 |
|          5 |
|          8 |
(3 × 1)
```

Of course, the results emitted by `map()` can be redirected to other things beyond new `Matrix` instances - this is simply to show some common mapping patterns for scenarios where a new `Matrix` instance is desired.

## Past Versions

<details><summary>Version 0.1.0</summary>

Fast and convenient [mapping](https://en.wikipedia.org/wiki/Map_(higher-order_function)) is a fundamental thing to vectorized sequences, and likely the biggest reason why you would want to use one in the first place. The `Matrix` class provides three wrappers of the built-in [`map()`](https://docs.python.org/3/library/functions.html#map) function that vary by what they iterate over, or by what they produce as a result.

For both unary and binary operations alike the following:

```python
>>> a = Matrix([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,
... ], nrows=3, ncols=3)
>>>
>>> b = -a
>>> print(b)
|         -1         -2         -3 |
|         -4         -5         -6 |
|         -7         -8         -9 |
(3 × 3)
>>>
>>> c = a + b
>>> print(c)
|          0          0          0 |
|          0          0          0 |
|          0          0          0 |
(3 × 3)
```

...there is a direct call to one of these wrappers: `flat_map()`. It takes a variable number of matrices and iterates over their elements in parallel, passing each set of elements to the mapping function:

```python
>>> c = a.flat_map(lambda x, y: x + y, b)  # Equivalent to `c = a + b`
>>> print(c)
|          0          0          0 |
|          0          0          0 |
|          0          0          0 |
(3 × 3)
```

`flat_map()` will check that the operand matrices have equivalent sizes, but not equivalent shapes. Meaning that matrices of shapes $2 \times 2$, $1 \times 4$, and $4 \times 1$ can all be mapped with one another, for instance. The shape of the operating matrix (i.e., the matrix that would be internally bound to `self`) is always used as the shape of the output matrix.

`map()` is a variation of `flat_map()`, where, instead of iterating over the elements, it iterates over the rows or columns (dependent on a given `Rule` member):

```python
>>> c = a.map(lambda r, s: (r[0], s[1], r[2]), b, by=Rule.ROW)  # Row-rule is the default
>>> print(c)
|          1         -2          3 |
|          4         -5          6 |
|          7         -8          9 |
(3 × 3)
```

Operand matrices must be equivalent in the dimension that's specified. So matrices of shapes $5 \times 1$, $5 \times 29$ and $5 \times 97$ can all be mapped with one another if done over the rows, for instance. The mapping function must return a `Sequence` type whose length is equal to the inverse dimension of the operating matrix.

Lastly, there's `collapse()`, which is a variation of `map()`. It iterates over the rows or columns, but instead produces a vector containing the results of each call to the mapping function:

```python
>>> c = a.collapse(lambda r, s: sum(r + -s), b, by=Rule.ROW)  # Row-rule is the default
>>> print(c)
|         12 |
|         30 |
|         48 |
(3 × 1)
```

The idea being that the mapping function produces a single value, as opposed to a new row or column. There are no restrictions on the mapping function's output, and like `map()`, operand matrices must be equivalent in the dimension that's specified.

## Mapping Non-Matrix Operands

All of the above methods were shown with a second matrix operand, but it's also possible to map with non-matrix operands. If an operand is not an instance of `Matrix`, the object is [repeated](https://docs.python.org/3/library/itertools.html#itertools.repeat) for each call to the mapping function:

```python
>>> c = a.flat_map(lambda x, y: x + y, 1)  # Equivalent to `c = a + 1` or  `c = a.flat_map(lambda x: x + 1)`
>>> print(c)
|          2          3          4 |
|          5          6          7 |
|          8          9         10 |
(3 × 3)
```

This is helpful in scenarios where you wish to keep arguments of the mapping function "constant", without embedding those constant values within the mapping function itself (in many scenarios, you may be outright unable to because of dependencies or a C extension).

</details>