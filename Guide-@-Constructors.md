Throughout this library's documentation, you will have likely seen matrices constructed like this:

```python
>>> a = Matrix([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,
... ], nrows=3, ncols=3)
```

This uses the `Matrix` constructor. It takes an iterable of values (a "flattened" iterable), and the number of rows and columns to interpret it as. Matrices are first and foremost a `Sequence[T]` - *not* a `Sequence[Sequence[T]]` - and this is reflected by the constructor.

Why a flattened iterable, and not a nested one? Two reasons: speed and readability. Speed, because the `Matrix` class stores its data in a one-dimensional container (a `list` instance), and having the user input a one-dimensional iterable means the constructor does not have to bother with flattening it first. And readability, because the arguments `nrows` and `ncols` can be invoked by keyword to notate how many rows and columns the matrix will have (the white-spacing convention that we use helps to reinforce this as well).

There is another, more subtle reason why this constructor is beneficial: it additionally allows for empty matrix representation. When creating a matrix-like `list`, for example...

```python
a = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
]
# Shape: 3 × 3
```

...the user is unable to represent a matrix of shape $0 \times N$, where $N > 0$. Representing an empty matrix of $M \times 0$ is possible, however:

```python
a = [
    [],
    [],
    [],
]
# Shape: 3 × 0
```

By storing matrix data in a one-dimensional container and forcing the user to construct it in a one-dimensional manner, this small edge case is accounted for, as the arguments `nrows` and `ncols` are always valid so long as they match the length of the iterable:

```python
>>> a = Matrix([], nrows=0, ncols=3)  # len([]) == 0 * 3 == 0  ✔ OK
>>> print(a)
Empty matrix (0 × 3)
>>>
>>> b = Matrix([], nrows=3, ncols=0)  # len([]) == 3 * 0 == 0  ✔ OK
>>> print(b)
Empty matrix (3 × 0)
```

In practice, this case does not appear often. But, it's a nice thing to have for completeness sake.

New in version 0.2.0 is dimension inference. When both dimensions are omitted, the default constructor will interpret the iterable as a row vector:

```python
>>> a = Matrix([1, 2, 3])
>>> print(a)
|          1          2          3 |
(1 × 3)
```

When one dimension is given, and the other omitted (or set to `None`), the omitted dimension will be inferred through dividing the matrix's current size by the given dimension:

```python
>>> a = Matrix(range(6), nrows=1)  # 1 × 6 inferred
>>> a = Matrix(range(6), nrows=2)  # 2 × 3 inferred
>>> a = Matrix(range(6), nrows=3)  # 3 × 2 inferred
>>> a = Matrix(range(6), nrows=4)  # Error!
>>> a = Matrix(range(6), nrows=5)  # Error!
>>> a = Matrix(range(6), nrows=6)  # 6 × 1 inferred
```

It's generally recommended to make dimensions explicit by invoking both arguments, however.

## Alternate Constructors

There are two "alternate constructors" in the form of class methods: `Matrix.fill()` and `Matrix.infer()`.

`Matrix.fill()` takes a single value and two dimensions, composing a matrix filled solely by the given value:

```python
>>> a = Matrix.fill(1, nrows=3, ncols=3)
>>> print(a)
|          1          1          1 |
|          1          1          1 |
|          1          1          1 |
(3 × 3)
```

`Matrix.infer()` takes a singly-nested iterable and produces a matrix of shape $M \times N$, where $M$ is the length of the shallowest iterable, and $N$ is the length of the nested iterables, similar to NumPy's [`array()`](https://numpy.org/doc/stable/reference/generated/numpy.array.html) function:

```python
>>> a = Matrix.infer([
...     [1, 2, 3],
...     [4, 5, 6],
...     [7, 8, 9],
... ])
>>> print(a)
|          1          2          3 |
|          4          5          6 |
|          7          8          9 |
(3 × 3)
```

As explained above, this function comes with the caveat that $0 \times N$ shapes cannot be produced in general - the `Matrix` constructor would have to be used in that circumstance.

The `Matrix` API encourages the creation of alternate constructors by providing a class method, `Matrix.wrap()`. The signature is as follows:

```python
@classmethod
def wrap(cls: type[Self], data: list[T], shape: Shape) -> Self: ...
```

This method provides direct, unrestricted access to the `Matrix` internals. It does *not* perform shape validation, and it does *not* copy the incoming data list - it simply takes its arguments and assigns them to their corresponding attribute.

With such freedom, it's important to bear in mind the dangers - this method can easily (and silently) create a matrix that does not function as intended. The properties for a valid instance are:
- `data` must be a flattened `list`. That is, the elements of the matrix must be on the shallowest depth. A nested list would imply a matrix that contains `list` instances.
- `shape` must be a `Shape`, where the product of its dimensions must equal `len(data)`.

Again, these properties are not checked for in this function, as it assumes another function has validated them already (checking would be redundant).

This method is used by most matrix-producing methods for faster construction time. Its usage is encouraged as long as you're aware of the dangers, since it may offer a slight performance benefit.

## Past Versions

<details><summary>Version 0.1.0</summary>

Throughout this library's documentation, you will have likely seen matrices constructed like this:

```python
>>> m = Matrix([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,
... ], nrows=3, ncols=3)
```

This uses the `Matrix` constructor. It takes an iterable of values (a "flattened" iterable), and the number of rows and columns to interpret it as. Matrices are first and foremost a `Sequence[T]` - *not* a `Sequence[Sequence[T]]` - and this is reflected by the constructor.

Why a flattened iterable, and not a nested one? Two reasons: speed and readability. Speed, because the `Matrix` class stores its data in a one-dimensional container (a `list` instance), and having the user input a one-dimensional iterable means the constructor does not have to bother with flattening it first. And readability, because the arguments `nrows` and `ncols` can be invoked by keyword to clearly notate how many rows and columns the matrix will have (the whitespacing helps to reinforce this as well).

There is another, more subtle reason why this constructor is beneficial: it additionally allows for empty matrix representation. When creating a matrix-like `list`, for example...

```python
m = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
]
# Shape: 3 × 3
```

...the user is unable to represent a matrix of shape $0 \times N$, where $N > 0$. Representing an empty matrix of $M \times 0$ is possible, however:

```python
m = [
    [],
    [],
    [],
]
# Shape: 3 × 0
```

By storing matrix data in a one-dimensional container and forcing the user to construct it in a one-dimensional manner, this small edge case is accounted for, as the arguments `nrows` and `ncols` are always valid so long as they match the length of the iterable:

```python
>>> a = Matrix([], nrows=0, ncols=3)  # len([]) == 0 * 3 == 0  ✔ OK
>>> print(a)
Empty matrix (0 × 3)
>>>
>>> b = Matrix([], nrows=3, ncols=0)  # len([]) == 3 * 0 == 0  ✔ OK
>>> print(b)
Empty matrix (3 × 0)
```

In practice, this case does not appear often. But, it's a nice thing to have for completeness sake.

Matrix multiplication *does* account for the empty matrix product, where the operand shapes of $M \times 0$ and $0 \times N$ produce an $M \times N$ matrix. In this particular case, the matrix is filled with `None`.

## Alternate Constructors

There are two "alternate constructors" that come packaged inside the top-level module, `matrix()` and `vector()`. These functions return a new `Matrix` using the dimensions of their iterable argument to deduce its shape, alike NumPy's [`array()`](https://numpy.org/doc/stable/reference/generated/numpy.array.html) function.

`vector()` takes a flattened iterable and produces a matrix of shape $1 \times N$ or $N \times 1$ (if by row or column-rule, respectively), where $N$ is the length of the iterable:

```python
>>> from matrices import vector, Rule
>>>
>>> v = vector([1, 2, 3], by=Rule.ROW)  # Row-rule is the default
>>> print(v)
|          1          2          3 |
(1 × 3)
>>>
>>> v = vector([1, 2, 3], by=Rule.COL)
>>> print(v)
|          1 |
|          2 |
|          3 |
(3 × 1)
```

`matrix()` takes a singly-nested iterable and produces a matrix of shape $M \times N$, where $M$ is the length of the shallowest iterable, and $N$ is the length of the nested iterables (`ValueError` is raised if this length is inconsistent):

```python
>>> from matrices import matrix
>>>
>>> m = matrix([
...     [1, 2, 3],
...     [4, 5, 6],
...     [7, 8, 9],
... ])
>>>
>>> print(m)
|          1          2          3 |
|          4          5          6 |
|          7          8          9 |
(3 × 3)
```

As explained above, this function comes with the caveat that $0 \times N$ shapes cannot be produced in general - the `Matrix` constructor would have to be used in that circumstance.

### Building an Alternate Constructor

The `Matrix` API encourages the creation of alternate constructors by providing a class method, `Matrix.new()`. The signature is as follows:

```python
@classmethod
def new(cls: Type[Matrix], data: list[T], shape: Shape) -> Matrix[T]:
```

This method provides direct, unrestricted access to the `Matrix` internals. It does *not* perform shape validation, and it does *not* copy the incoming data list - it simply takes its arguments and assigns them to their corresponding attribute.

With such freedom, it's important to bear in mind the dangers - this method can easily (and silently) create a matrix that does not function as intended. The properties for a valid instance are:
- `data` must be a flattened `list`. That is, the elements of the matrix must be on the shallowest depth. A nested list would imply a matrix that contains `list` instances.
- `shape` must be a `Shape`, where the product of its dimensions must equal `len(data)`.

Again, these properties are not checked for in this function, as it assumes another function has validated them already (checking would be redundant).

This method is used by most matrix-producing methods for faster construction time. Its usage is encouraged as long as you're aware of the dangers, since it may offer a slight performance benefit.

</details>