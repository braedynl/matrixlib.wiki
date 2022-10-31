A sequence type for manipulating arbitrary data types in both one and two dimensions.

The `Matrix` type implements the built-in `collections.abc.Sequence` interface. Matrices are mutable, and will perform certain operations in place - most will additionally return `self`, allowing for methods to be chained.

This class behaves like a `Sequence[T]`, but interfaces `Sequence[Sequence[T]]`-like functionality. Indexing and iteration is always done in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) unless stated otherwise.

## Attributes

```python
data: list[T]
```

> The elements of the matrix, laid out in row-major order

```python
shape: Shape
```

> A container of the matrix's dimensions

## Methods

### Specials

```python
def __init__(self: Self, values: Optional[Iterable[T]] = None, nrows: Optional[int] = None, ncols: Optional[int] = None) -> None: ...
```

> Construct a matrix from the elements of `values`, interpreting it as shape `nrows` × `ncols`
>
> Arguments `nrows` and `ncols` are passed to `reshape()`. See its documentation for more details.

_Changed in v0.2.0: Dimensions can now be inferred if omitted or set to `None`._

```python
def __repr__(self: Self) -> str: ...
```

> Return a canonical representation of the matrix

```python
def __str__(self: Self) -> str: ...
```

> Return a string representation of the matrix
>
> Elements of the matrix are organized into right-justified fields of width 10. If an element's string representation goes beyond this width, it will be truncated to 9 characters, using `…` as a suffix. A single space is used to delineate elements.
>
> Customizable string formatting (through `__format__()`) is a planned addition. For the time being, custom formatting must be done manually. The implementation for this method is subject to change.

```python
def __eq__(self: Self, other: Union[MatrixLike[Any], Any]) -> bool: ...
```

> Return true if element-wise `a == b` is true for all element pairs, otherwise false
>
> For a matrix of each comparison result, use the `eq()` method.

_Changed in v0.2.0: Operand type broadened to `MatrixLike`, as opposed to `Matrix`. Shapes must now be equivalent for binary element-wise operations to occur. Return value is now a single boolean result, as opposed to a new matrix of booleans._

```python
def __ne__(self: Self, other: Union[MatrixLike[Any], Any]) -> bool: ...
```

> Return true if element-wise `a != b` is true for any element pair, otherwise false
>
> For a matrix of each comparison result, use the `ne()` method.

_Changed in v0.2.0: Operand type broadened to `MatrixLike`, as opposed to `Matrix`. Shapes must now be equivalent for binary element-wise operations to occur. Return value is now a single boolean result, as opposed to a new matrix of booleans._

```python
def __lt__(self: Self, other: Union[Matrix[Any], Any]) -> Matrix[Any]: ...
def __le__(self: Self, other: Union[Matrix[Any], Any]) -> Matrix[Any]: ...
def __gt__(self: Self, other: Union[Matrix[Any], Any]) -> Matrix[Any]: ...
def __ge__(self: Self, other: Union[Matrix[Any], Any]) -> Matrix[Any]: ...
```

> Return element-wise `a < b`, `a <= b`, `a > b`, and `a >= b`, respectively.
>
> These methods will generally return a matrix of booleans, but as specified by the [data model](https://docs.python.org/3/reference/datamodel.html#object.__lt__), element types are allowed to return anything.

_Removed in v0.2.0: Use `RealMatrix` (or any subclass of it), or derive from `Matrix` to add these operations._

```python
def __call__(self: Matrix[Callable], *args: Any, **kwargs: Any) -> Matrix[Any]: ...
```

> Return a new matrix of the results from calling each element with the given arguments

_Removed in v0.2.0._

```python
def __len__(self: Self) -> int: ...
```

> Return the matrix's size

```python
def __getitem__(self: Self, key: SupportsIndex) -> T: ...
def __getitem__(self: Self, key: slice) -> Self: ...
def __getitem__(self: Self, key: tuple[SupportsIndex, SupportsIndex]) -> T: ...
def __getitem__(self: Self, key: tuple[SupportsIndex, slice]) -> Self: ...
def __getitem__(self: Self, key: tuple[slice, SupportsIndex]) -> Self: ...
def __getitem__(self: Self, key: tuple[slice, slice]) -> Self: ...
```

> Return the element or sub-matrix corresponding to `key`
>
> If `key` is an integer or slice, it is treated as if it is indexing the flattened matrix, returning the corresponding value(s).
>
> If `key` is a tuple, the first index is applied against the rows, while the second is applied against the columns.
>
> A tuple of two integers, `(i, j)`, will return the element at row `i`, column `j`. All other tuple variations will return a new sub-matrix of shape `M × N`, where `M` is the length of the first slice's range, and `N` is the length of the second slice's range - integers are treated as length 1 slices if mixed with at least one other slice.

```python
def __setitem__(self: Self, key: SupportsIndex, value: T) -> None: ...
def __setitem__(self: Self, key: slice, other: Union[MatrixLike[T], T]) -> None: ...
def __setitem__(self: Self, key: tuple[SupportsIndex, SupportsIndex], value: T) -> None: ...
def __setitem__(self: Self, key: tuple[SupportsIndex, slice], other: Union[MatrixLike[T], T]) -> None: ...
def __setitem__(self: Self, key: tuple[slice, SupportsIndex], other: Union[MatrixLike[T], T]) -> None: ...
def __setitem__(self: Self, key: tuple[slice, slice], other: Union[MatrixLike[T], T]) -> None: ...
```

> Overwrite the element or sub-matrix corresponding to `key`
>
> If `key` is an integer or slice, it is treated as if it is indexing the flattened matrix, overwriting the corresponding value(s).
>
> If `key` is a tuple, the first index is applied against the rows, while the second is applied against the columns.
>
> A tuple of two integers, `(i, j)`, will overwrite the element at row `i`, column `j`. All other tuple variations will overwrite a sub-matrix of shape `M × N`, where `M` is the length of the first slice's range, and `N` is the length of the second slice's range - integers are treated as length 1 slices if mixed with at least one other slice.

_Changed in v0.2.0: Operand type narrowed to `MatrixLike`, as opposed to `Sequence`, for slice assignment._

_New in v0.2.0: Slice assignment now supports a type `T` argument, in which the object of type `T` is treated as a matrix comprised solely of the object, filling the selected portion of the matrix._

```python
def __iter__(self: Self) -> Iterator[T]: ...
```

> Return an iterator over the elements of the matrix

```python
def __reversed__(self: Self) -> Iterator[T]: ...
```

> Return a reverse iterator over the elements of the matrix

```python
def __contains__(self: Self, value: Any) -> bool: ...
```

> Return true if the matrix contains `value`, otherwise false

```python
def __add__(self: Self, other: Union[Matrix[Any], Any]) -> Matrix[Any]: ...
def __sub__(self: Self, other: Union[Matrix[Any], Any]) -> Matrix[Any]: ...
def __mul__(self: Self, other: Union[Matrix[Any], Any]) -> Matrix[Any]: ...
def __truediv__(self: Self, other: Union[Matrix[Any], Any]) -> Matrix[Any]: ...
def __floordiv__(self: Self, other: Union[Matrix[Any], Any]) -> Matrix[Any]: ...
def __mod__(self: Self, other: Union[Matrix[Any], Any]) -> Matrix[Any]: ...
def __pow__(self: Self, other: Union[Matrix[Any], Any]) -> Matrix[Any]: ...
```

> Return element-wise `a + b`, `a - b`, `a * b`, `a / b`, `a // b`, `a % b`, and `a ** b`, respectively.
>
> Reversal and augmented assignment is supported for these methods.

_Removed in v0.2.0: Use `ComplexMatrix` (or any subclass of it), or derive from `Matrix` to add these operations._

```python
def __and__(self: Self, other: Union[MatrixLike[Any], Any]) -> IntegralMatrix[bool]: ...
def __or__(self: Self, other: Union[MatrixLike[Any], Any]) -> IntegralMatrix[bool]: ...
def __xor__(self: Self, other: Union[MatrixLike[Any], Any]) -> IntegralMatrix[bool]: ...
```

> Return element-wise `logical_and(a, b)`, `logical_or(a, b)`, and `logical_xor(a, b)`, respectively.
>
> Reversal and augmented assignment is supported for these methods.

_Changed in v0.2.0: Operand type broadened to `MatrixLike`, as opposed to `Matrix`. Shapes must now be equivalent for binary element-wise operations to occur. Result now narrows to an `IntegralMatrix`._

```python
def __matmul__(self: Self, other: Matrix[Any]) -> Matrix[Any]: ...
```

> Return the matrix product
>
> Reversal and augmented assignment is supported for this method. Note that, during augmented assignment, the left-hand side matrix's shape may be altered.
>
> In general, elements must behave "numerically" in their implementation of `__add__()` and `__mul__()` for a valid matrix product. This method attempts to generalize by using a [left fold](https://docs.python.org/3/library/functools.html#functools.reduce) summation.
>
> If the operand matrices of are of empty shapes `(M, 0)` and `(0, N)`, respectively, the product will be an `(M, N)` matrix filled with `None`.

_Removed in v0.2.0: Use `ComplexMatrix` (or any subclass of it), or derive from `Matrix` to add this operation._

```python
def __neg__(self: Self) -> Matrix[Any]: ...
def __pos__(self: Self) -> Matrix[Any]: ...
```

> Return element-wise `-a` and `+a`, respectively

_Removed in v0.2.0: Use `ComplexMatrix` (or any subclass of it), or derive from `Matrix` to add these operations._

```python
def __invert__(self: Self) -> IntegralMatrix[bool]: ...
```

> Return element-wise `logical_not(a)`

_Changed in v0.2.0: Result now narrows to an `IntegralMatrix`._

```python
def __copy__(self: Self) -> Self: ...
```

> Return a shallow copy of the matrix

```python
def __deepcopy__(self: Self, memo: Optional[dict[int, Any]] = None) -> Self: ...
```

> Return a deep copy of the matrix

### Class

```python
@classmethod
def wrap(cls: type[Self], data: list[T], shape: Shape) -> Self: ...
```

> Construct a matrix directly from a data list and its dimensions
>
> This method exists primarily for the benefit of matrix-producing functions that have "pre-validated" the data and shape. Should be used with caution - this method is not marked as internal because its usage is not entirely discouraged if you're aware of the dangers.
>
> The following properties are required to construct a valid matrix:
> - `data` must be a flattened `list`. That is, the elements of the matrix must be on the shallowest depth. A nested list would imply a matrix that contains `list` instances.
> - `shape` must be a `Shape`, where the product of its values must equal `len(data)`.

_Changed in v0.2.0: Renamed from `Matrix.new()`._

```python
@classmethod
def fill(cls: type[Self], value: T, nrows: int, ncols: int) -> Self: ...
```

> Construct a matrix of shape `nrows` × `ncols`, comprised solely of `value`

```python
@classmethod
def fill_like(cls: type[Self], value: T, other: MatrixLike[Any]) -> Self: ...
```

> Construct a matrix of equal shape to `other`, comprised solely of `value`

_Removed in v0.2.0: Use `Matrix.fill(value, *matrix.shape)`._

```python
@classmethod
def infer(cls: type[Self], other: Iterable[Iterable[T]]) -> Self: ...
```

> Construct a matrix from a singly-nested iterable, using the shallowest iterable's length to deduce the number of rows, and the nested iterables' lengths to deduce the number of columns
>
> Raises `ValueError` if the length of the nested iterables is inconsistent (i.e., a representation of an irregular matrix).

_New in v0.2.0._

### Properties

```python
@property
def nrows(self: Self) -> int: ...
```

> The matrix's number of rows

```python
@property
def ncols(self: Self) -> int: ...
```

> The matrix's number of columns

```python
@property
def size(self: Self) -> int: ...
```

> The product of the number of rows and columns

### Normals

```python
def index(self: Self, value: T, start: int = 0, stop: Optional[int] = None) -> int: ...
```

> Return the index of the first element equal to `value`
>
> Raises `ValueError` if `value` could not be found in the matrix.

```python
def count(self: Self, value: T) -> int: ...
```

> Return the number of times `value` appears in the matrix

```python
def reverse(self: Self) -> Self: ...
```

> Reverse the matrix's elements in place

```python
def eq(self: Self, other: Union[MatrixLike[Any], Any]) -> IntegralMatrix[bool]: ...
```

> Return element-wise `a == b`

_New in v0.2.0._

```python
def ne(self: Self, other: Union[MatrixLike[Any], Any]) -> IntegralMatrix[bool]: ...
```

> Return element-wise `a != b`

_New in v0.2.0._

```python
def reshape(self: Self, nrows: Optional[int] = None, ncols: Optional[int] = None) -> Self: ...
```

> Re-interpret the matrix's shape
>
> If a single dimension is `None`, its value will be inferred from the other, non-`None` dimension by dividing through the matrix's size. If the non-`None` dimension is 0, the inferred dimension will also be 0.
>
> If both dimensions are `None`, the matrix will be re-shaped to a `1 × N` row vector, where `N` is the size of the matrix.
>
> Raises `ValueError` if the matrix's size cannot be matched by the given dimensions, or if any of the given dimensions are negative.

_Changed in v0.2.0: Dimensions can now be inferred if omitted or set to `None`._

```python
def slices(self: Self, *, by: Rule = Rule.ROW) -> Iterator[Self]: ...
```

> Return an iterator that yields shallow copies of each row or column

```python
def flat_map(self: Matrix[T1], func: Callable[[T1], R]) -> Matrix[R]: ...
def flat_map(self: Matrix[T1], func: Callable[[T1, T2], R], other1: Union[Matrix[T2], T2]) -> Matrix[R]: ...
def flat_map(self: Matrix[T1], func: Callable[[T1, T2, T3], R], other1: Union[Matrix[T2], T2], other2: Union[Matrix[T3], T3]) -> Matrix[R]: ...
def flat_map(self: Matrix[T1], func: Callable[..., R], *others: Union[Matrix[Tx], Tx]) -> Matrix[R]: ...
```

> Map `func` across the values in parallel with other sequences and/or objects to produce a new matrix
>
> Raises `ValueError` if operand matrices differ in size.

_Removed in v0.2.0: Use built-in `map()` with a matrix constructor._

```python
def map(self: Matrix[T1], func: Callable[[T1], Sequence[R]], *, by: Rule = Rule.ROW) -> Matrix[R]: ...
def map(self: Matrix[T1], func: Callable[[T1, T2], Sequence[R]], other1: Union[Matrix[T2], T2], *, by: Rule = Rule.ROW) -> Matrix[R]: ...
def map(self: Matrix[T1], func: Callable[[T1, T2, T3], Sequence[R]], other1: Union[Matrix[T2], T2], other2: Union[Matrix[T3], T3], *, by: Rule = Rule.ROW) -> Matrix[R]: ...
def map(self: Matrix[T1], func: Callable[..., Sequence[R]], *others: Union[Matrix[Tx], Tx], by: Rule = Rule.ROW) -> Matrix[R]: ...
```

> Map `func` across the rows or columns in parallel with other matrices and/or objects to produce a new matrix
>
> Raises `ValueError` if operand matrices differ by the given dimension, or if a mapping result has a length that is not equal to the inverse dimension of the operating matrix.

_Removed in v0.2.0: Use built-in `map()` with a matrix constructor._

```python
def collapse(self: Matrix[T1], func: Callable[[Matrix[T1]], R], *, by: Rule = Rule.ROW) -> Matrix[R]: ...
def collapse(self: Matrix[T1], func: Callable[[Matrix[T1], Union[Matrix[T2], T2]], R], other1: Union[Matrix[T2], T2], *, by: Rule = Rule.ROW) -> Matrix[R]: ...
def collapse(self: Matrix[T1], func: Callable[[Matrix[T1], Union[Matrix[T2], T2], Union[Matrix[T3], T3]], R], other1: Union[Matrix[T2], T2], other2: Union[Matrix[T3], T3], *, by: Rule = Rule.ROW) -> Matrix[R]: ...
def collapse(self: Matrix[T1], func: Callable[..., R], *others: Union[Matrix[Tx], Tx], by: Rule = Rule.ROW) -> Matrix[R]: ...
```

> Map `func` across the rows or columns in parallel with other matrices and/or objects to produce a vector of the results
>
> Raises `ValueError` if operand matrices differ by the given dimension.

_Removed in v0.2.0: Use built-in `map()` with a matrix constructor._

```python
def mask(self: Self, selector: MatrixLike[Any], null: T) -> Self: ...
```

> Replace the elements who have a true parallel value in `selector` with `null`

_Changed in v0.2.0: Operand type broadened to `MatrixLike`. Shapes must now be equivalent for binary element-wise operations to occur._

```python
def replace(self: Self, old: T, new: T, *, times: Optional[int] = None) -> Self: ...
```

> Replace elements equal to `old` with `new`
>
> If `times` is given, only the first `times` occurrences of `old` will be replaced.
>
> This method considers two objects equal if a comparison by identity or equality is satisfied, which can sometimes be helpful for replacing objects such as `math.nan`.

```python
def swap(self: Self, key1: SupportsIndex, key2: SupportsIndex, *, by: Rule = Rule.ROW) -> Self: ...
```

> Swap the two rows or columns beginning at the given indices
>
> Note that, due to how `Matrix` stores its data, swapping is performed in linear time with respect to the specified dimension.

```python
def flip(self: Self, *, by: Rule = Rule.ROW) -> Self: ...
```

> Reverse the matrix's rows or columns in place

```python
def flatten(self: Self, *, by: Rule = Rule.ROW) -> Self: ...
```

> Re-shape the matrix to a row or column vector
>
> If flattened to a column vector, the elements are arranged into column-major order.

```python
def transpose(self: Self) -> Self: ...
```

> Transpose the matrix in place

```python
def stack(self: Self, other: MatrixLike[T], *, by: Rule = Rule.ROW) -> Self: ...
```

> Stack a matrix along the rows or columns
>
> Raises `ValueError` if the inverse dimension differs between the operand matrices.

_Changed in v0.2.0: Operand type narrowed to `MatrixLike`, as opposed to `Sequence`._

```python
def pull(self: Self, key: SupportsIndex = -1, *, by: Rule = Rule.ROW) -> Self: ...
```

> Remove and return the row or column corresponding to `key`
>
> Raises `IndexError` if the matrix is empty, or if the index is out of range.

```python
def copy(self: Self, *, deep: bool = False) -> Self: ...
```

> Return a shallow or deep copy of the matrix
