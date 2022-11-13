Dynamic, vectorized sequence types in ≤ 2 dimensions.

Contains the `Matrix` definition, along with its related utilities and variants.

## Constants

```python
ROW: Literal[Rule.ROW]
```

> Same as `Rule.ROW`

```python
COL: Literal[Rule.COL]
```

> Same as `Rule.COL`

## Classes

### Abstract/Protocol

```python
@runtime_checkable
class ComplexLike(Protocol): ...
```

> Protocol of operations defined for complex-like objects
>
> Acts as the root of the numeric-like protocol tower.

```python
@runtime_checkable
class RealLike(ComplexLike, Protocol): ...
```

> Protocol of operations defined for real-like objects
>
> Derives from `ComplexLike`.

```python
@runtime_checkable
class IntegralLike(RealLike, Protocol): ...
```

> Protocol of operations defined for integral-like objects
>
> Derives from `RealLike`.

```python
@runtime_checkable
class ShapeLike(Protocol): ...
```

> Protocol of operations defined for shape-like objects
>
> Note that this protocol can match with matrix types through `isinstance()`, though such a match is considered invalid.

```python
@runtime_checkable
class MatrixLike(Protocol[T_co]): ...
```

> Protocol of operations defined for matrix-like objects

```python
@runtime_checkable
class ComplexMatrixLike(MatrixLike[ComplexLikeT_co], Protocol[ComplexLikeT_co]): ...
```

> Protocol of operations defined for matrix-like objects that contain complex-like values
>
> Derives from `MatrixLike`.

```python
@runtime_checkable
class RealMatrixLike(ComplexMatrixLike[RealLikeT_co], Protocol[RealLikeT_co]): ...
```

> Protocol of operations defined for matrix-like objects that contain real-like values
>
> Derives from `ComplexMatrixLike`.

```python
@runtime_checkable
class IntegralMatrixLike(RealMatrixLike[IntegralLikeT_co], Protocol[IntegralLikeT_co]): ...
```

> Protocol of operations defined for matrix-like objects that contain integral-like values
>
> Derives from `RealMatrixLike`.

### Concrete

```python
class Rule(IntEnum): ...
```

> The direction by which to operate within a matrix
>
> Rule members are usable as an index that retrieves the rule's corresponding dimension from a matrix's shape (or any two-element sequence type).

See the [`Rule`](API-Reference-@-Rule-(Type)) and [`IntEnum`](https://docs.python.org/3/library/enum.html#enum.IntEnum) documentation for more details.

```python
class Shape(Collection[int]): ...
```

> A mutable collection type for storing matrix dimensions
>
> Instances of `Shape` support integer - but not slice - indexing. Negative values are accepted by writing operations, and is left up to the matrix implementation to consider.
>
> Shapes should not be written-to when exposed by a matrix object, unless stated otherwise by the matrix class' documentation.

See the [`Shape`](API-Reference-@-Shape-(Type)) and [`Collection`](https://docs.python.org/3/library/collections.abc.html#collections.abc.Collection) documentation for more details.

```python
class Matrix(Sequence[T]): ...
```

> A sequence type for manipulating arbitrary data types in both one and two dimensions.
>
> The `Matrix` type implements the built-in `collections.abc.Sequence` interface. Matrices are mutable, and will perform certain operations in place - most will additionally return `self`, allowing for methods to be chained.
>
> This class behaves like a `Sequence[T]`, but interfaces `Sequence[Sequence[T]]`-like functionality. Indexing and iteration is always done in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) unless stated otherwise.

See the [`Matrix`](API-Reference-@-Matrix-(Type)) and [`Sequence`](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sequence) documentation for more details.

```python
class ComplexMatrix(Matrix[ComplexLikeT]): ...
```

> Subclass of `Matrix` that adds operations for complex-like objects

```python
class RealMatrix(Matrix[RealLikeT]): ...
```

> Subclass of `Matrix` that adds operations for real-like objects

```python
class IntegralMatrix(Matrix[IntegralLikeT]): ...
```

> Subclass of `Matrix` that adds operations for integral-like objects

## Functions

```python
def only(x: SupportsLenAndGetItem[T]) -> T: ...
```

> Return the only contained object of a length 1 collection
>
> Raises `ValueError` if the collection does not have length 1.

_New in v0.2.3._

```python
def likewise(x: MatrixLike[T] | T, shape: ShapeLike) -> Iterator[T]: ...
```

> Return an iterator of `x` as if it were a matrix of `shape`
>
> Raises `ValueError` under the following conditions:
> - The shape of `x` does not equal the input `shape` when `x` is a `MatrixLike`.
> - The input `shape` has a product of 0 when `x` is not a `MatrixLike`.
>
> Non-`MatrixLike` objects conflict with product 0 shapes, since they are treated as being equivalent to a matrix filled solely by the object (which cannot have a size of 0).

```python
def logical_and(a: Any, b: Any, /) -> bool: ...
```

> Return the logical AND of `a` and `b`

```python
def logical_or(a: Any, b: Any, /) -> bool: ...
```

> Return the logical OR of `a` and `b`

```python
def logical_xor(a: Any, b: Any, /) -> bool: ...
```

> Return the logical XOR of `a` and `b`

```python
def logical_not(a: Any, /) -> bool: ...
```

> Return the logical NOT of `a`

```python
def conjugate(x: SupportsConjugate[T], /) -> T: ...
```

> Return the object's conjugate
