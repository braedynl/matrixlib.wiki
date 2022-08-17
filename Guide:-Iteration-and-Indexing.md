Default iteration through a matrix instance (that is, calling its `__iter__()`) will, somewhat unintuitively, give you back the elements in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order):

```python
>>> from matrixlib import Matrix
>>>
>>> m = Matrix([  # This matrix will be used throughout this section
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

Consequently, this means that calling `__len__()` will return the matrix's *size* (that is, its number of rows multiplied by its number of columns) to comply with its `Sequence[T]` type. You can access this size through a property, `size`, and specific dimensions through `nrows` and `ncols`.

Slicing is accepted as well - returning a [shallow copy](https://docs.python.org/3/library/copy.html) of the matrix as shape `(1, N)`, where `N` is the length of the slice's range. This has a neat consequence of making the empty slice a quick and easy way to retrieve a flattened copy of any matrix:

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

Indexing via an integer or slice is commonly referred to as "1D indexing" in many parts of the documentation. It's the fastest way to index a matrix, as 2D indexing (coming up next) has to go through further type checks and boundary validation. Calculating a 2D index's 1D equivalent and passing that to `__getitem__()` is significantly faster than using the 2D indexing syntax:

```python
>>> from timeit import timeit
>>>
>>> timeit("m[1 * m.ncols + 2]", globals=globals())
0.490677300025709
>>>
>>> timeit("m[1, 2]", globals=globals())
1.7211231000255793
```

Though 2D indexing is much safer, and a lot easier to look at:

```python
>>> m[0 * m.ncols + 4]  # Technically out of bounds, but it'll "wrap"
5
>>>
>>> m[0, 4]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "C:\Home\matrixlib\matrixlib\__init__.py", line 385, in __getitem__
    (mi, ix), (mj, jx) = indices(key, nrows, ncols)
  File "C:\Home\matrixlib\matrixlib\__init__.py", line 154, in indices
    raise IndexError(f"column index out of range: there are {ncols} columns but index was {colkey}") from None
IndexError: column index out of range: there are 3 columns but index was 4
```

Fast, iterative access to each row or column is exposed through `rows()` and `cols()` - they return iterators that yield shallow copies of the data over specific pieces of the matrix:

```python
>>> print(m)
|          1          2          3 |
|          4          5          6 |
(2 × 3)
```

```python
>>> for row in m.rows():
...     print(row)
... 
|          1          2          3 |
(1 × 3)
|          4          5          6 |
(1 × 3)
```

```python
>>> for col in m.cols():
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

There is, of course, a way to achieve the same effect as the above using 2D indexing, which shares a lot of similarities with indexing a NumPy `ndarray`:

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

More concretely stated, the first index is applied to the rows, while the second index is applied to the columns. A tuple of two integers `(i, j)`, for example, will return the element at row `i`, column `j`:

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

All other tuple variations return a new sub-matrix of shape `(M, N)`, where `M` is the length of the first slice's range, and `N` is the length of the second slice's range - either just becomes 1 if an integer.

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
>>> print(m[:, 1]) 
|          2 |
|          5 |
(2 × 1)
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

For iteration by row or column, using `rows()` and `cols()` is recommended, as they use fast-paths to skip a lot of the overhead involved in `__getitem__()`. Combining them with `enumerate()` is a common pattern:

```python
>>> import math
>>>
>>> def norm(a: Matrix[float]) -> float:
...     return math.sqrt(sum(a * a))
...
>>> for i, row in enumerate(m.rows()):
...     m[i, :] = row / norm(row)
... 
>>> print(m)
| 0.2672612… 0.5345224… 0.8017837… |
| 0.4558423… 0.5698028… 0.6837634… |
(2 × 3)
>>>
>>> assert all(math.isclose(norm(row), 1) for row in m.rows())
```

## Copies vs. Views

During development, views were a large consideration for handling slices. [Views are returned by most indexing operations on NumPy arrays](https://numpy.org/doc/stable/user/basics.indexing.html#slicing-and-striding), and so it felt like a natural thing to implement for matrices - in fact, it *was* implemented for a time, but ultimately scrapped.

Trouble with views arise when considering how indexing should work. A viewing class instance must take each incoming index, and calculate where that index would be relative to the target class instance (i.e., the instance that is being viewed). The overhead of this calculation can be significant in pure Python, especially when `__getitem__()` is expected to also deduce the type of the index (either a `slice`, `int` or `tuple`). This also impacts iteration - while you could create a fast path for `__iter__()` that doesn't rely on `__getitem__()`, you're still required to calculate the relative indices into the target instance, and there's no point in extracting a row or column if it were not going to be operated on.

NumPy arrays have the benefit of being written almost entirely in C - meaning that calculating a relative index is pretty much nothing. Since this library is attempting to keep everything in Python, it's often more time-efficient to shallow copy items into a new matrix so that `list.__iter__()` can take over for C-speed iteration through the copy.

In most circumstances, slices through a matrix are likely to be used in the context of a loop. The most common of which would be to obtain each row or column. This is the motive behind `rows()` and `cols()`:

```python
for i, row in enumerate(m.rows()):
    m[i, :] = f(row)  # Some row-wise operation

for j, col in enumerate(m.cols()):
    m[:, j] = g(col)  # Some column-wise operation
```

Assuming `f()` and `g()` don't keep strong references to their inputs (preventing the rows and columns from being garbage-collected), there is only the memory cost of a single row and column by the end of this snippet (since the variables `row` and `col` are left in scope after their respective for-loops) - memory cost being the primary reason why you would want a viewing system in the first place.

The above snippet shows the presumed common case, and the long-winded reason why matrices return copies as opposed to views. If memory is a concern, use [NumPy](https://numpy.org/doc/stable/index.html) (or a different language altogether - Python isn't very "compact").