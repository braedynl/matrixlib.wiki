A basic set of utilities for storing and manipulating data in two dimensions.

Contains the `Matrix` definition, along with its related utility classes and alternate constructors.

## Classes

### Exceptions

```python
class IncompatibilityError(ValueError):
```

> Raised when an operation cannot proceed due to a failed property requirement of an operand matrix

### Normals

```python
class Matrix(Sequence[T]):
```

> A sequence type for manipulating arbitrary data types in both one and two dimensions.
>
> The `Matrix` type implements the built-in `collections.abc.Sequence` interface. Matrices are mutable, and will perform certain operations in place - most will additionally return `self`, allowing for methods to be chained.
>
> This class behaves like a `Sequence[T]`, but interfaces `Sequence[Sequence[T]]`-like functionality. Indexing and iteration is always done in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) unless stated otherwise.

See the [`Matrix`](https://github.com/braedynl/matrixlib/wiki/API-Reference:-Matrix-(Type)) and [`Sequence`](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence) documentation for more details.

```python
class Shape(NamedTuple):
```

> The dimensions of a matrix
>
> A named tuple of two integer fields, `nrows` and `ncols`.
>
> Note that there is no validation of arguments on construction - the limits of valid dimensions are left up the matrix implementation, meaning that negative dimensions are free to be interpreted by sub-classes.

See the [`NamedTuple`](https://docs.python.org/3/library/typing.html#typing.NamedTuple) documentation for more details.

```python
class Rule(Enum):
```

> The direction by which to operate within a matrix
>
> An enum of two integer-valued members, `ROW` and `COL`.
>
> The values of both members are usable as an index that obtains the corresponding dimension from a shape (or any two-element sequence).

See the [`Enum`](https://docs.python.org/3/library/enum.html) documentation for more details.

## Functions

```python
def vector(values: Iterable[T]) -> Matrix[T]:
```

> Construct a row vector from an iterable, inferring an appropriate shape

```python
def matrix(values: Iterable[Iterable[T]]) -> Matrix[T]:
```

> Construct a matrix from a singly-nested iterable, inferring an appropriate shape
>
> Raises `ValueError` if the iterable forms an irregular matrix.