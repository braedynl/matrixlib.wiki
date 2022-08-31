A basic set of utilities for storing and manipulating data in ≤ 2 dimensions.

Contains the `Matrix` definition, along with its related utility classes and alternate constructors.

## Classes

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
class Shape:
```

> A mutable sequence-like type for storing the dimensions of a matrix
> 
> Instances of `Shape` support integer-indexing (both reading and writing), but not slice-indexing. Negative components are never checked for during write operations.

See the [`Shape`](https://github.com/braedynl/matrixlib/wiki/API-Reference:-Shape-(Type)) documentation for more details.

```python
class Rule(Enum):
```

> The direction by which to operate within a matrix
>
> The value of a rule member is usable as an index that retrieves the rule's corresponding dimension from a matrix's shape (or any two-element sequence type).
>
> Additional methods are included to aid in managing index resolution and row or column-sequencing in a one-dimensional container.

See the [`Rule`](https://github.com/braedynl/matrixlib/wiki/API-Reference:-Rule-(Type)) and [`Enum`](https://docs.python.org/3/library/enum.html) documentation for more details.

## Functions

```python
def vector(values: Iterable[T], *, by: Rule = Rule.ROW) -> Matrix[T]:
```

> Construct a row or column vector from an iterable, using its length to deduce its dimensions

```python
def matrix(values: Iterable[Iterable[T]]) -> Matrix[T]:
```

> Construct a matrix from a singly-nested iterable, using the shallowest iterable's length to deduce the number of rows, and the nested iterables' length to deduce the number of columns
>
> Raises `ValueError` if the length of the nested iterables is inconsistent (i.e., a representation of an irregular matrix).