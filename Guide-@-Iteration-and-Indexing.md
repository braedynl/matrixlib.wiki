Default iteration through a matrix instance (that is, calling its `__iter__()`) will give you back the elements in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order):

```python
>>> a = Matrix([
...     1, 2, 3,
...     4, 5, 6,
... ], nrows=2, ncols=3)
>>>
>>> print(a)
|          1          2          3 |
|          4          5          6 |
(2 × 3)
```

```python
>>> for x in a:
...     print(x)
... 
1   
2   
3   
4   
5   
6
```

Traditional indexing by integer is accepted and works how you would imagine:

```python
>>> for i in range(len(a)):
...     print(a[i])
... 
1
2
3
4
5
6
```

Consequently, this means that calling `__len__()` will return the matrix's *size* (its number of rows multiplied by its number of columns). You can access this size through a property, `size`, and specific dimensions through `nrows` and `ncols`.

Slicing is accepted as well - returning a [shallow copy](https://docs.python.org/3/library/copy.html) of the matrix as shape $1 \times N$, where $N$ is the length of the slice's range. This has a neat consequence of making the empty slice a quick and easy way to retrieve a flattened copy of any matrix:

```python
>>> print(a[:])
|          1          2          3          4          5          6 |
(1 × 6)
```

The slicing boundaries function as you would expect in this regard:

```python
>>> print(a[1:4])
|          2          3          4 |
(1 × 3)
```

Indexing via an integer or slice is commonly referred to as "1D indexing" in some parts of the documentation. It's the fastest way to index a matrix, as 2D indexing (coming up next) has to go through further type checks and boundary validation. Calculating a 2D index's 1D equivalent and passing that to `__getitem__()` is significantly faster than using the 2D indexing syntax:

```python
>>> from timeit import timeit
>>>
>>> timeit("a[1 * a.ncols + 2]", globals=globals())
0.8590438002720475
>>>
>>> timeit("a[1, 2]", globals=globals())
1.6809672000817955
```

Though, 2D indexing is much safer, and a lot easier to look at:

```python
>>> a[0 * a.ncols + 4]  # Out of bounds, but it'll "wrap" to the next row
5
>>>
>>> a[0, 4]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "C:\Home\matrices-py\matrices\matrices.py", line 237, in __getitem__
    j = h.resolve_index(colkey, by=Rule.COL)
  File "C:\Home\matrices-py\matrices\shape.py", line 126, in resolve_index
    raise IndexError(f"there are {n} {by.handle}s but index is {key}")
IndexError: there are 3 columns but index is 4
```

Fast, iterative access to each row or column is exposed through `slices()` - it returns an iterator that yields shallow copies of the data over a specified direction:

```python
>>> print(a)
|          1          2          3 |
|          4          5          6 |
(2 × 3)
```

```python
>>> for row in a.slices(by=Rule.ROW):  # Row-rule is the default
...     print(row)
... 
|          1          2          3 |
(1 × 3)
|          4          5          6 |
(1 × 3)
```

```python
>>> for col in a.slices(by=Rule.COL):
...     print(col)
... 
|          1 |
|          4 |
(2 × 1)       
|          2 |
|          5 |
(2 × 1)       
|          3 |
|          6 |
(2 × 1)
```

There is, of course, a way to achieve the same effect using 2D indexing, which shares a lot of similarities with indexing a NumPy `ndarray`:

```python
>>> for i in range(a.nrows):
...     print(a[i, :])
... 
|          1          2          3 |
(1 × 3)
|          4          5          6 |
(1 × 3)
```

```python
>>> for j in range(a.ncols):
...     print(a[:, j])
... 
|          1 |
|          4 |
(2 × 1)
|          2 |
|          5 |
(2 × 1)
|          3 |
|          6 |
(2 × 1)
```

More concretely stated, the first index is applied to the rows, while the second index is applied to the columns. A tuple of two integers `i, j`, for example, will return the element at row `i`, column `j`:

```python
>>> print(a)
|          1          2          3 |
|          4          5          6 |
(2 × 3)
```

```python
>>> print(a[1, 1])
5
```

All other tuple variations return a new sub-matrix of shape $M \times N$, where $M$ is the length of the first slice's range, and $N$ is the length of the second slice's range - integers are treated as length 1 slices if mixed with at least one other slice.

```python
>>> print(a[0, :])
|          1          2          3 |
(1 × 3)
>>>
>>> print(a[0, 1:])
|          2          3 |
(1 × 2)
```

```python
>>> print(a[:, 0])
|          1 |
|          4 |
(2 × 1)
>>>
>>> print(a[1:, 0])
|          4 |
(1 × 1)
```

```python
>>> print(a[:, :])
|          1          2          3 |
|          4          5          6 |
(2 × 3)
>>>
>>> print(a[1:, :])
|          4          5          6 |
(1 × 3)
>>>
>>> print(a[:, 1:])
|          2          3 |
|          5          6 |
(2 × 2)
```

For iteration by row or column, using `slices()` is recommended, as it employs a fast-path to skip a lot of the overhead involved in `__getitem__()`. Combining it with `enumerate()` is a common pattern:

```python
>>> import math
>>>
>>> def norm(a: RealMatrixLike[float]) -> float:
...     return sum(a * a) ** 0.5
...
>>> a = RealMatrix[float]([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,
... ], nrows=3, ncols=3)
>>>
>>> for i, row in enumerate(a.slices()):
...     a[i, :] = row / norm(row)
... 
>>> print(a)
| 0.2672612… 0.5345224… 0.8017837… |
| 0.4558423… 0.5698028… 0.6837634… |
| 0.5025707… 0.5743665… 0.6461623… |
(3 × 3)
>>>
>>> assert all(map(lambda row: math.isclose(norm(row), 1), a.slices()))
```

## Past Versions

<details><summary>Version 0.1.0</summary>

Default iteration through a matrix instance (that is, calling its `__iter__()`) will give you back the elements in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order):

```python
>>> from matrices import Matrix, Rule
>>>
>>> m = Matrix([
...     1, 2, 3,
...     4, 5, 6,
... ], nrows=2, ncols=3)
>>>
>>> print(m)
|          1          2          3 |
|          4          5          6 |
(2 × 3)
```

```python
>>> for x in m:
...     print(x)
...
1   
2   
3   
4   
5   
6   
```

Traditional indexing by integer is accepted and works how you would imagine:

```python
>>> for i in range(len(m)):
...     print(m[i])
...
1
2
3
4
5
6
```

Consequently, this means that calling `__len__()` will return the matrix's *size* (its number of rows multiplied by its number of columns). You can access this size through a property, `size`, and specific dimensions through `nrows` and `ncols`.

Slicing is accepted as well - returning a [shallow copy](https://docs.python.org/3/library/copy.html) of the matrix as shape $1 \times N$, where $N$ is the length of the slice's range. This has a neat consequence of making the empty slice a quick and easy way to retrieve a flattened copy of any matrix:

```python
>>> print(m[:])
|          1          2          3          4          5          6 |
(1 × 6)
```

The slicing boundaries function as you would expect in this regard:

```python
>>> print(m[1:4])
|          2          3          4 |
(1 × 3)
```

Indexing via an integer or slice is commonly referred to as "1D indexing" in some parts of the documentation. It's the fastest way to index a matrix, as 2D indexing (coming up next) has to go through further type checks and boundary validation. Calculating a 2D index's 1D equivalent and passing that to `__getitem__()` is significantly faster than using the 2D indexing syntax:

```python
>>> from timeit import timeit  # Results may vary
>>>
>>> timeit("m[1 * m.ncols + 2]", globals=globals())
0.490677300025709
>>>
>>> timeit("m[1, 2]", globals=globals())
1.7211231000255793
```

Though, 2D indexing is much safer, and a lot easier to look at:

```python
>>> m[0 * m.ncols + 4]  # Technically out of bounds, but it'll "wrap"
5
>>>
>>> m[0, 4]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "C:\Home\matrices-py\matrices\__init__.py", line 484, in __getitem__
    j = shape.resolve_index(colkey, by=Rule.COL)
  File "C:\Home\matrices-py\matrices\__init__.py", line 218, in resolve_index
    raise IndexError(f"there are {n} {name}s but index is {key}")
IndexError: there are 3 columns but index is 4
```

Fast, iterative access to each row or column is exposed through `slices()` - it returns an iterator that yields shallow copies of the data over a specified direction:

```python
>>> print(m)
|          1          2          3 |
|          4          5          6 |
(2 × 3)
```

```python
>>> for row in m.slices(by=Rule.ROW):  # Row-rule is the default
...     print(row)
... 
|          1          2          3 |
(1 × 3)
|          4          5          6 |
(1 × 3)
```

```python
>>> for col in m.slices(by=Rule.COL):
...     print(col)
... 
|          1 |
|          4 |
(2 × 1)       
|          2 |
|          5 |
(2 × 1)       
|          3 |
|          6 |
(2 × 1)
```

There is, of course, a way to achieve the same effect using 2D indexing, which shares a lot of similarities with indexing a NumPy `ndarray`:

```python
>>> for i in range(m.nrows):
...     row = m[i, :]
...     print(row)
... 
|          1          2          3 |
(1 × 3)
|          4          5          6 |
(1 × 3)
```

```python
>>> for j in range(m.ncols):
...     col = m[:, j]
...     print(col)
... 
|          1 |
|          4 |
(2 × 1)
|          2 |
|          5 |
(2 × 1)
|          3 |
|          6 |
(2 × 1)
```

More concretely stated, the first index is applied to the rows, while the second index is applied to the columns. A tuple of two integers `i, j`, for example, will return the element at row `i`, column `j`:

```python
>>> print(m)
|          1          2          3 |
|          4          5          6 |
(2 × 3)
```

```python
>>> print(m[1, 1])
5
```

All other tuple variations return a new sub-matrix of shape $M \times N$, where $M$ is the length of the first slice's range, and $N$ is the length of the second slice's range - integers are treated as length 1 slices if mixed with at least one other slice.

```python
>>> print(m[0, :])
|          1          2          3 |
(1 × 3)
>>>
>>> print(m[0, 1:])
|          2          3 |
(1 × 2)
```

```python
>>> print(m[:, 0])
|          1 |
|          4 |
(2 × 1)
>>>
>>> print(m[1:, 0])
|          4 |
(1 × 1)
```

```python
>>> print(m[:, :])
|          1          2          3 |
|          4          5          6 |
(2 × 3)
>>>
>>> print(m[1:, :])
|          4          5          6 |
(1 × 3)
>>>
>>> print(m[:, 1:])
|          2          3 |
|          5          6 |
(2 × 2)
```

For iteration by row or column, using `slices()` is recommended, as it employs a fast-path to skip a lot of the overhead involved in `__getitem__()`. Combining it with `enumerate()` is a common pattern:

```python
>>> import math
>>>
>>> def norm(a: Matrix[float]) -> float:
...     return math.sqrt(math.fsum(a * a))
...
>>> for i, row in enumerate(m.slices()):
...     m[i, :] = row / norm(row)
... 
>>> print(m)
| 0.2672612… 0.5345224… 0.8017837… |
| 0.4558423… 0.5698028… 0.6837634… |
(2 × 3)
>>>
>>> assert all(math.isclose(norm(row), 1) for row in m.slices())
```

Even something like the above can be more compactly stated, however, by using some of the mapping functions that come packaged with the `Matrix` type.

</details>