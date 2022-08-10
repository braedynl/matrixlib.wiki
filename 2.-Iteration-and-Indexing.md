There is one, fundamental idea to the entirety of the matrix API:

> `Matrix` is a type of `Sequence[T]`, not a type of `Sequence[Sequence[T]]`. It only "fakes" being two-dimensional.

In the section below, we'll walk through some of the ways to iterate and index a matrix.

Default iteration through a matrix instance (that is, calling its `__iter__()`) will, somewhat unintuitively, give you back the elements in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order):

```python
>>> from matrixlib import Matrix
>>>
>>> m = Matrix([  # This matrix will be used throughout this section
...     1, 2, 3,
...     4, 5, 6,
... ], nrows=2, ncols=3)
>>>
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

This also means that traditional indexing by a single integer is accepted and works how you would imagine:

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

As you could probably deduce from the snippet above, calling `__len__()` will return the matrix's *size* (that is, its number of rows multiplied by its number of columns). You can also access the size through an attribute, `size`, and specific dimensions with `nrows` or `ncols`.

Convenient, iterative access to each row and column is exposed through the `rows()` and `cols()` methods - they return iterators that yield [shallow copies](https://docs.python.org/3/library/copy.html) of the data over specific slices of the matrix.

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

Since only two-dimensional structures are valid, shapes like `(3,)`, `(2, 3, 5)`, etc. are impossible to produce, but can be "faked" with dimensions of 1. This has some convenience, however, as you are *guaranteed* a shape of two dimensions at all times - demotion to a one-dimensional shape, or promotion to a higher-dimensional shape is impossible.

There is, of course, a way to achieve the same effect as the above using a matrix's `__getitem__()` method, which shares a lot of similarities with indexing a NumPy `ndarray`:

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

Though, using `rows()` and `cols()` is recommended for iterative access like this, both for enhanced readability and efficiency (they use faster paths to skip type-checking overhead that would normally come from using `__getitem__()`). Combining them with `enumerate()` makes for much more readable row or column-wise operations:

```python
>>> from math import isclose
>>> from matrixlib.algebra import norm  # More on this module later
>>>
>>> for i, row in enumerate(m.rows()):  # Mutating the rows or columns is often where
...     m[i, :] = (row / norm(row))     # you'll need the index
...
>>> 
>>> print(m)
| 0.2672612… 0.5345224… 0.8017837… |
| 0.4558423… 0.5698028… 0.6837634… |
(2 × 3)
>>> all(isclose(1, norm(row)) for row in m.rows())
True
```

Single-slice indexing is accepted by matrices, but it has an unusual effect that many may not be used to at first because, again, matrices are a type of `Sequence[T]`. Slicing will return a new flattened matrix that begins and ends at the provided slice boundaries - the boundaries being treated like single-indices accessing the data in row-major order.

This makes the empty slice a quick and easy way to retrieve a flattened, shallow copy of any matrix:

```python
>>> print(m[:])  # Using the matrix from before the above snippet
|          1          2          3          4          5          6 |
(1 × 6)
```

The slice parameters function as you would expect in this regard:

```python
>>> print(m[1:4])
|          2          3          4 |
(1 × 3)
```

Slicing in this manner will always return a new matrix of the shape `(1, N)`, where `N` is the size of the slice selection. Other shapes are never returned - a lot of overhead would be involved if slicing were to infer an appropriate shape. Singular slices have the potential to select a size that is prime, meaning that the only representable shape would either be `(1, N)` or `(N, 1)`. Re-shaping is, thus, left up to the user if the returned shape is not desirable.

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

The above snippet shows the presumed common case, and the long-winded reason why matrices return copies as opposed to views. If memory is a concern, use [NumPy](https://numpy.org/doc/stable/index.html). If memory is a *massive* concern, use a different programming language.