Fast and convenient [mapping](https://en.wikipedia.org/wiki/Map_(higher-order_function)) is a fundamental thing to vectorized objects, and likely the biggest reason why you would want to use one in the first place. The `Matrix` class provides three wrappers of the built-in [`map()`](https://docs.python.org/3/library/functions.html#map) function that vary by what they iterate over, or by what they produce as a result.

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

`map()` is a slight variation of `flat_map()`, where, instead of iterating over the elements, it iterates over the rows or columns (dependent on a given `Rule` member):

```python
>>> c = a.map(lambda r, s: (r[0], s[1], r[2]), b, by=Rule.ROW)  # Row-rule is the default
>>> print(c)
|          1         -2          3 |
|          4         -5          6 |
|          7         -8          9 |
(3 × 3)
```

The mapping function must return a `Sequence` type whose length is equal to the given dimension's inverse, or in other words, the length of any vector that is passed to the mapping function. Operand matrices must be equivalent in the dimension that's specified. So matrices of shapes $5 \times 1$, $5 \times 10$ and $5 \times 97$ can all be mapped with one another if done over the rows, for instance.

Lastly, there's `collapse()`, which is a slight variation of `map()`. It iterates over the rows or columns, just as `map()` does, but instead produces a vector containing the results of each call to the mapping function:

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

This is helpful in scenarios where you wish to keep arguments of the mapping function "constant", without embedding those constant values within the mapping function itself (in many scenarios, you may be outright unable to because of outside dependencies or a C extension).