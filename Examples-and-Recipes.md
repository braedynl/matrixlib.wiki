## Element, Row, and Column-Wise Operations

The basic `Matrix` class provides a limited set of vectorized operations that are type-agnostic:

```python
>>> a = Matrix([
...     0, -4,  0,
...     0,  1,  1,
...     3,  4,  0,
... ], nrows=3, ncols=3)
>>> 
>>> b = ~a  # Element-wise logical NOT
>>> print(b)
|       True      False       True |
|       True      False      False |
|      False      False       True |
(3 × 3)
>>>
>>> c = a | b  # Element-wise logical OR
>>> print(c)
|       True       True       True |
|       True       True       True |
|       True       True       True |
(3 × 3)
```

Other arithmetic operators are implemented by sub-classes of `Matrix` - there are three "built-in" ones that are specifically made to handle numeric types:

```python
>>> a = ComplexMatrix([
...     1j, 2j, 3j,
...     4j, 5j, 6j,
...     7j, 8j, 9j,
... ], nrows=3, ncols=3)
>>> 
>>> b = IntegralMatrix([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,
... ], nrows=3, ncols=3)
>>>
>>> c = -a
>>> print(c)
|    (-0-1j)    (-0-2j)    (-0-3j) |
|    (-0-4j)    (-0-5j)    (-0-6j) |
|    (-0-7j)    (-0-8j)    (-0-9j) |
(3 × 3)
>>>
>>> d = a + b
>>> print(d)
|     (1+1j)     (2+2j)     (3+3j) |
|     (4+4j)     (5+5j)     (6+6j) |
|     (7+7j)     (8+8j)     (9+9j) |
(3 × 3)
```

Matrices are a type of `Sequence[T]`, meaning that most functions that accept an `Iterable[T]` or `Sequence[T]` can perform an element-wise operation on a `Matrix` instance without invoking a method explicitly:

```python
>>> a = Matrix([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,
... ], nrows=3, ncols=3)
>>>
>>> sum(a)
45
```

Iteration through a `Matrix` is always performed in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) - the above matrix (just a listing from 1 to 9) is used in most parts of the documentation to reinforce this idea.

Row and column-wise operations can be done [imperatively](https://en.wikipedia.org/wiki/Imperative_programming) with the `slices()` method:

```python
>>> b = Matrix(sum(row) for row in a.slices(by=Rule.ROW), nrows=1, ncols=a.nrows)
>>> print(b)
|          6         15         24 |
(1 × 3)
>>>
>>> b = Matrix(sum(col) for col in a.slices(by=Rule.COL), nrows=1, ncols=a.ncols)
>>> print(b)
|         12         15         18 |
(1 × 3)
```

...or [functionally](https://en.wikipedia.org/wiki/Functional_programming) by combining `slices()` with built-in `map()`:

```python
>>> b = Matrix(map(sum, a.slices(by=Rule.ROW)), nrows=1, ncols=a.nrows)     
>>> print(b)
|          6         15         24 |
(1 × 3)
>>>
>>> b = Matrix(map(sum, a.slices(by=Rule.COL)), nrows=1, ncols=a.ncols)
>>> print(b)
|         12         15         18 |
(1 × 3)
```

Some functions, like built-in `sum()`, can accept matrix slices directly, since they'll internally invoke operators that are overridden by the class (`sum()` internally invokes its objects' `__add__()` overload):

```python
>>> a = IntegralMatrix([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,
... ], nrows=3, ncols=3)
>>> 
>>> b = sum(a.slices(by=Rule.ROW))
>>> print(b)
|         12         15         18 |
(1 × 3)
>>>
>>> b = sum(a.slices(by=Rule.COL))
>>> print(b)
|          6 |
|         15 |
|         24 |
(3 × 1)
```

For more information about operators and mapping, check out the [Guide](Guide).

## Flipping

Fundamental to many matrix operations is the [transpose](https://en.wikipedia.org/wiki/Transpose). `Matrix` transposition is performed in place at $O(MN)$ time (where $M$ is the number of rows, and $N$ is the number of columns):

```python
>>> a = Matrix([
...     1, 2,
...     3, 4,
...     5, 6,
... ], nrows=3, ncols=2)
>>>
>>> a.transpose()
>>> print(a)
|          1          3          5 |
|          2          4          6 |
(2 × 3)
```

This is different from how NumPy handles transposition, as NumPy arrays simply change their [strides](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.strides.html) to "shift" indices to their transposed positions.

Matrices can be flipped left/right or up/down using the `flip()` method, which exchanges the values between rows and columns up to their midpoint:

```python
>>> a.flip(by=Rule.ROW)  # Flip up/down
>>> print(a)
|          2          4          6 |
|          1          3          5 |
(2 × 3)
>>>
>>> a.flip(by=Rule.COL)  # Flip left/right
>>> print(a)
|          6          4          2 |
|          5          3          1 |
(2 × 3)
```

You can specify row and column exchanges using the `swap()` method:

```python
>>> a.swap(0, 1, by=Rule.ROW)
>>> print(a)
|          5          3          1 |
|          6          4          2 |
(2 × 3)
>>>
>>> a.swap(0, -1, by=Rule.COL)
>>> print(a)
|          1          3          5 |
|          2          4          6 |
(2 × 3)
```

## Solving Linear Equations

A Python implementation of the LU decomposition algorithm shown in this [Wikipedia](https://en.wikipedia.org/wiki/LU_decomposition) article (originally in C):

```python
import operator
from fractions import Fraction
from typing import NamedTuple

from matrices import ROW, RealMatrix, RealMatrixLike, Shape


class LUFactorizationResult(NamedTuple):

    lu: RealMatrixLike  # Factorized as L - I + U
    p: list[int]        # Row pivot points


def lu_factor(a: RealMatrixLike) -> LUFactorizationResult:
    m, n = a.shape
    if m != n:
        raise ValueError("cannot factorize non-square matrix")

    lu = RealMatrix(a, *a.shape)
    p  = list(range(n))

    for i in range(n):
        j, x = max(((j, abs(lu[j, i])) for j in range(i, n)), key=operator.itemgetter(1))
        if not x:
            raise ValueError("cannot factorize singular matrix")

        if i != j:
            p[i], p[j] = p[j], p[i]

            # We can use the swap() method here - though note that this is not in
            # constant time since Matrix doesn't store its data as a nested sequence
            lu.swap(i, j, by=ROW)

        for j in range(i + 1, n):
            lu[j, i] /= lu[i, i]

            for k in range(i + 1, n):
                lu[j, k] -= lu[j, i] * lu[i, k]

    return LUFactorizationResult(lu, p)


def lu_solve(res: LUFactorizationResult, b: RealMatrixLike) -> RealMatrix:
    lu, p = res

    n = lu.ncols
    u = Shape(n, 1)

    if b.shape != u:
        raise ValueError(f"matrix b must have shape {u}")

    data = [b[i] for i in p]

    for i in range(n):
        for k in range(i):
            data[i] -= lu[i, k] * data[k]

    for i in reversed(range(n)):
        for k in range(i + 1, n):
            data[i] -= lu[i, k] * data[k]
        data[i] /= lu[i, i]

    return RealMatrix.wrap(data, u)  # Avoids redundant validation


# This algorithm is too numerically unstable for the matrix multiplication to
# check out, but we can make these all Fraction types to fix that

n = 4
a = RealMatrix(map(Fraction, [
    2, 5, 8, 7,
    5, 2, 2, 8,
    7, 5, 6, 6,
    5, 4, 4, 8,
]), nrows=n, ncols=n)

bx = [
    RealMatrix([   1,  1,   1,  1], nrows=n, ncols=1),
    RealMatrix([   1,  2,   2,  0], nrows=n, ncols=1),
    RealMatrix([  -1, -2,  -3, -4], nrows=n, ncols=1),
    RealMatrix([-100,  1, 100,  5], nrows=n, ncols=1),
    RealMatrix([   0,  0,   0,  0], nrows=n, ncols=1),
]

res = lu_factor(a)

for b in bx:
    x = lu_solve(res, b)
    assert a @ x == b
```

Note that this has not been exhaustively tested - just a demonstration of the API.

## Past Versions

<details><summary>Version 0.1.0</summary>

## Element, Row, and Column-Wise Operations

As you would expect for a matrix type, the `Matrix` class' operators are "vectorized":

```python
>>> from matrices import Matrix, Rule
>>>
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

Instances will immediately re-route the special method call to another method, called `flat_map()`. They simply use the corresponding operator function from built-in [`operator`](https://docs.python.org/3/library/operator.html) as their mapping function. See the [operators guide](https://github.com/braedynl/matrices-py/wiki/Guide:-Operators) for more details.

Matrices are a type of `Sequence[T]`, meaning that most functions that accept an `Iterable[T]` or `Sequence[T]` can perform an element-wise operation on a `Matrix` instance without invoking a method explicitly:

```python
>>> sum(a)
45
```

Like most `Matrix` operations, element-wise ordering is always [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order). The above matrix (just a listing from 1 to 9) is used in most parts of the documentation to reinforce this idea.

Row and column-wise operations can be done [imperatively](https://en.wikipedia.org/wiki/Imperative_programming):

```python
>>> from matrices import vector
>>>
>>> b = vector(sum(row) for row in a.slices(by=Rule.ROW))
>>> print(b)
|          6         15         24 |
(1 × 3)
>>>
>>> b = vector(sum(col) for col in a.slices(by=Rule.COL))
>>> print(b)
|         12         15         18 |
(1 × 3)
```

...or [functionally](https://en.wikipedia.org/wiki/Functional_programming):

```python
>>> b = a.collapse(sum, by=Rule.ROW)
>>> print(b)
|          6 |
|         15 |
|         24 |
(3 × 1)
>>>
>>> b = a.collapse(sum, by=Rule.COL)
>>> print(b)
|         12         15         18 |
(1 × 3)
```

Some functions, like built-in `sum()`, can accept matrix slices without the need to wrap, since they internally invoke one of `Matrix`'s vectorized operators (in this case, `__add__()`):

```python
>>> b = sum(a.slices(by=Rule.ROW))
>>> print(b)
|         12         15         18 |
(1 × 3)
>>>
>>> b = sum(a.slices(by=Rule.COL))
>>> print(b)
|          6 |
|         15 |
|         24 |
(3 × 1)
```

You'll notice, however, that the results have been "inverted" with respect to the `collapse()` method. A "collapse" by row or column means to pass each row or column of the matrix to the provided function. An operation performed across the rows, like the above, is equivalently a collapse by column, and vice versa.

More information about X-wise operations can be found in the [mapping guide](https://github.com/braedynl/matrices-py/wiki/Guide:-Mapping).

## Flipping

Fundamental to many matrix operations is the [transpose](https://en.wikipedia.org/wiki/Transpose). `Matrix` transposition is performed in place at $O(MN)$ time (where $M$ is the number of rows, and $N$ is the number of columns):

```python
>>> from matrices import Matrix, Rule
>>>
>>> a = Matrix([
...     1, 2,
...     3, 4,
...     5, 6,
... ], nrows=3, ncols=2)
>>>
>>> a.transpose()
>>> print(a)
|          1          3          5 |
|          2          4          6 |
(2 × 3)
```

This is different from how NumPy handles transposition, as NumPy arrays simply change their [strides](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.strides.html) to "shift" indices to their transposed positions.

Matrices can be flipped left/right or up/down using the `flip()` method, which exchanges the values between rows and columns up to their midpoint:

```python
>>> a.flip(by=Rule.ROW)  # Flip up/down
>>> print(a)
|          2          4          6 |
|          1          3          5 |
(2 × 3)
>>>
>>> a.flip(by=Rule.COL)  # Flip left/right
>>> print(a)
|          6          4          2 |
|          5          3          1 |
(2 × 3)
```

You can specify row and column exchanges using the `swap()` method:

```python
>>> a.swap(0, 1, by=Rule.ROW)
>>> print(a)
|          5          3          1 |
|          6          4          2 |
(2 × 3)
>>>
>>> a.swap(0, -1, by=Rule.COL)
>>> print(a)
|          1          3          5 |
|          2          4          6 |
(2 × 3)
```

## Solving Linear Equations

A Python implementation of the LU decomposition algorithm shown in this [Wikipedia](https://en.wikipedia.org/wiki/LU_decomposition) article (originally in C):

```python
import operator
from fractions import Fraction
from numbers import Real
from typing import NamedTuple

from matrices import Matrix, Rule, Shape, matrix, vector


class LUFactorizationResult(NamedTuple):

    lu: Matrix[Real]  # Factorized as L - I + U
    p: list[int]      # Row pivot points


def lu_factor(a: Matrix[Real]) -> LUFactorizationResult:
    m, n = a.shape
    if m != n:
        raise ValueError("cannot factorize non-square matrix")

    lu = a.copy()
    p = list(range(n))

    for i in range(n):
        j, x = max(((j, abs(lu[j, i])) for j in range(i, n)), key=operator.itemgetter(1))
        if not x:
            raise ValueError("cannot factorize singular matrix")

        if i != j:
            p[i], p[j] = p[j], p[i]

            # We can use the swap() method here - though note that this is not in
            # constant time since Matrix doesn't store its data as a nested sequence
            lu.swap(i, j, by=Rule.ROW)

        for j in range(i + 1, n):
            lu[j, i] /= lu[i, i]

            for k in range(i + 1, n):
                lu[j, k] -= lu[j, i] * lu[i, k]

    return LUFactorizationResult(lu, p)


def lu_solve(res: LUFactorizationResult, b: Matrix[Real]) -> Matrix[Real]:
    lu, p = res
    n = lu.ncols

    if b.shape != Shape(n, 1):
        raise ValueError(f"matrix b must have shape {n} × 1")

    data: list[Real] = []

    for i in range(n):
        data.append(b[p[i]])
        for k in range(i):
            data[i] -= lu[i, k] * data[k]

    for i in reversed(range(n)):
        for k in range(i + 1, n):
            data[i] -= lu[i, k] * data[k]
        data[i] /= lu[i, i]

    x = Matrix.new(data, shape=Shape(n, 1))  # To avoid redundant validation

    return x


a = matrix([
    [2, 5, 8, 7],      # This algorithm is too numerically unstable
    [5, 2, 2, 8],      # for the matrix multiplication to check out,
    [7, 5, 6, 6],      # but we can make these all Fraction types to
    [5, 4, 4, 8],      # fix that
]).flat_map(Fraction)

bx = [
    vector([   1,  1,   1,  1], by=Rule.COL),  # vector(..., by=Rule.COL) means that
    vector([   1,  2,   2,  0], by=Rule.COL),  # these are column vectors (shapes of N by 1)
    vector([  -1, -2,  -3, -4], by=Rule.COL),
    vector([-100,  1, 100,  5], by=Rule.COL),
    vector([   0,  0,   0,  0], by=Rule.COL),
]

res = lu_factor(a)

for b in bx:
    x = lu_solve(res, b)

    # a @ x == b will return a Matrix[bool], but we can reduce that to a single
    # boolean using built-in all()
    assert all(a @ x == b)
```

Note that this has not been exhaustively tested - just a demonstration of the API.

</details>