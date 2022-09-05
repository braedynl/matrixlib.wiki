A sequence type for manipulating arbitrary data types in both one and two dimensions.

The `Matrix` type implements the built-in `collections.abc.Sequence` interface. Matrices are mutable, and will perform certain operations in place - most will additionally return `self`, allowing for methods to be chained.

This class behaves like a `Sequence[T]`, but interfaces `Sequence[Sequence[T]]`-like functionality. Indexing and iteration is always done in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) unless stated otherwise.

## Attributes

```python
data: list[T]
```

> The elements of the matrix, laid out in row-major order
>
> Should be treated as read-only.

```python
shape: Shape
```

> A container of the matrix's number of rows and columns
>
> Should be treated as read-only.

## Class Methods

```python
@classmethod
def new(cls: Type[Matrix], data: list[T], shape: Shape) -> Matrix[T]:
```

> Construct a matrix directly from a data list and its dimensions
>
> This method exists primarily for the benefit of matrix-producing functions that have "pre-validated" the data and shape. Should be used with caution - this method is not marked as internal because its usage is not entirely discouraged if you're aware of the dangers.
>
> The following properties are required to construct a valid matrix:
> - `data` must be a flattened `list`. That is, the elements of the matrix must be on the shallowest depth. A nested list would imply a matrix that contains `list` instances.
> - `shape` must be a `Shape`, where the product of its values must equal `len(data)`.

```python
@classmethod
def fill(cls: Type[Matrix], value: T, nrows: int, ncols: int) -> Matrix[T]:
```

> Construct a matrix of shape `nrows` × `ncols`, comprised solely of `value`

```python
@classmethod
def fill_like(cls: Type[Matrix], value: T, other: Matrix) -> Matrix[T]:
```

> Construct a matrix of equal shape to `other`, comprised solely of `value`

## Instance Methods

### Specials

```python
def __init__(self: Matrix[T], values: Iterable[T], nrows: int, ncols: int) -> None:
```

> Construct a matrix from the elements of `values`, interpreting it as shape `nrows` × `ncols`

```python
def __repr__(self: Matrix[T]) -> str:
```

> Return a canonical representation of the matrix

```python
def __str__(self: Matrix[T]) -> str:
```

> Return a string representation of the matrix
>
> Elements of the matrix are organized into right-justified fields of width 10. If an element's string representation goes beyond this width, it will be truncated to 9 characters, using `…` as a suffix. A single space is used to delineate elements.
>
> Customizable string formatting (through `__format__()`) is a planned addition. For the time being, custom formatting must be done manually. The implementation for this method is subject to change.

```python
def __lt__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
def __le__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
def __eq__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
def __ne__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
def __gt__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
def __ge__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
```

> Return the flattened mapping of operators `<`, `<=`, `==`, `!=`, `>`, and `>=`, respectively
>
> These methods will generally return a matrix of booleans, but as specified by the [data model](https://docs.python.org/3/reference/datamodel.html#object.__lt__), element types are allowed to return anything.
>
> Note that the implementation for these methods will break certain algorithms that depend on a true/false result (e.g., `list.index()` for a `list[Matrix]` instance). A common idiom to check for total equality is to do `all(a == b)` for two matrices, `a` and `b`.

```python
def __call__(self: Matrix[Callable[P, R]], *args: P.args, **kwargs: P.kwargs) -> Matrix[R]:
```

> Return a new matrix of the results from calling each element with the given arguments

```python
def __len__(self: Matrix[T]) -> int:
```

> Return the matrix's size

```python
def __getitem__(self: Matrix[T], key: SupportsIndex) -> T:
def __getitem__(self: Matrix[T], key: slice) -> Matrix[T]:
def __getitem__(self: Matrix[T], key: tuple[SupportsIndex, SupportsIndex]) -> T:
def __getitem__(self: Matrix[T], key: tuple[SupportsIndex, slice]) -> Matrix[T]:
def __getitem__(self: Matrix[T], key: tuple[slice, SupportsIndex]) -> Matrix[T]:
def __getitem__(self: Matrix[T], key: tuple[slice, slice]) -> Matrix[T]:
```

> Return the element or sub-matrix corresponding to `key`
>
> If `key` is an integer or slice, it is treated as if it is indexing the flattened matrix, returning the corresponding value(s). A slice will always return a new matrix of shape `(1, N)`, where `N` is the length of the slice's range.
>
> If `key` is a tuple, the first index is applied against the rows, while the second is applied against the columns. A tuple of two integers, `(i, j)`, will return the element at row `i`, column `j`. All other tuple variations will return a new sub-matrix of shape `(M, N)`, where `M` is the length of the first slice's range, and `N` is the length of the second slice's range - integers are treated as length 1 slices if mixed with at least one other slice.

```python
def __setitem__(self: Matrix[T], key: SupportsIndex, value: T) -> None:
def __setitem__(self: Matrix[T], key: slice, value: Sequence[T]) -> None:
def __setitem__(self: Matrix[T], key: tuple[SupportsIndex, SupportsIndex], value: T) -> None:
def __setitem__(self: Matrix[T], key: tuple[SupportsIndex, slice], value: Sequence[T]) -> None:
def __setitem__(self: Matrix[T], key: tuple[slice, SupportsIndex], value: Sequence[T]) -> None:
def __setitem__(self: Matrix[T], key: tuple[slice, slice], value: Sequence[T]) -> None:
```

> Overwrite the element or sub-matrix corresponding to `key`
>
> If `key` is an integer or slice, it is treated as if it is indexing the flattened matrix, overwriting the corresponding value(s).
>
> If `key` is a tuple, the first index is applied against the rows, while the second is applied against the columns. A tuple of two integers, `(i, j)`, will overwrite the element at row `i`, column `j`. All other tuple variations will overwrite a sub-matrix of shape `(M, N)`, where `M` is the length of the first slice's range, and `N` is the length of the second slice's range - integers are treated as length 1 slices if mixed with at least one other slice.

```python
def __iter__(self: Matrix[T]) -> Iterator[T]:
```

> Return an iterator over the elements of the matrix

```python
def __reversed__(self: Matrix[T]) -> Iterator[T]:
```

> Return a reverse iterator over the elements of the matrix

```python
def __contains__(self: Matrix[T], value: Any) -> bool:
```

> Return true if the matrix contains `value`, otherwise false

```python
def __add__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
def __sub__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
def __mul__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
def __truediv__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
def __floordiv__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
def __mod__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
def __pow__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
```

> Return the flattened mapping of binary operators `+`, `-`, `*`, `/`, `//`, `%`, and `**`, respectively
>
> Reversal and augmented assignment is supported for these methods.

```python
def __and__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[bool]:
def __xor__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[bool]:
def __or__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[bool]:
```

> Return the flattened mapping of logical and, xor, and or, respectively
>
> Reversal and augmented assignment is supported for these methods.

```python
def __matmul__(self: Matrix[Any], other: Matrix[Any]) -> Matrix[Any]:
```

> Return the matrix product
>
> Reversal and augmented assignment is supported for this method. Note that, during augmented assignment, the left-hand side matrix's shape may be altered.
>
> In general, elements must behave "numerically" in their implementation of `__add__()` and `__mul__()` for a valid matrix product. This method attempts to generalize by using a [left fold](https://docs.python.org/3/library/functools.html#functools.reduce) summation.
>
> If the operand matrices of are of empty shapes `(M, 0)` and `(0, N)`, respectively, the product will be an `(M, N)` matrix filled with `None`.

```python
def __neg__(self: Matrix[Any]) -> Matrix[Any]:
def __pos__(self: Matrix[Any]) -> Matrix[Any]:
```

> Return the flattened mapping of unary operators `-` and `+`, respectively

```python
def __invert__(self: Matrix[Any]) -> Matrix[bool]:
```

> Return the flattened mapping of logical not

```python
def __copy__(self: Matrix[T]) -> Matrix[T]:
```

> Return a shallow copy of the matrix

```python
def __deepcopy__(self: Matrix[T], memo: dict[int, Any] | None = None) -> Matrix[T]:
```

> Return a deep copy of the matrix

### Properties

```python
@property
def size(self: Matrix[T]) -> int:
```

> The product of the number of rows and columns

```python
@property
def nrows(self: Matrix[T]) -> int:
```

> The matrix's number of rows

```python
@property
def ncols(self: Matrix[T]) -> int:
```

> The matrix's number of columns

### Normals

```python
def index(self: Matrix[T], value: T, start: int = 0, stop: int | None = None) -> int:
```

> Return the index of the first element equal to `value`
>
> Raises `ValueError` if `value` could not be found in the matrix.

```python
def count(self: Matrix[T], value: T) -> int:
```

> Return the number of times `value` appears in the matrix

```python
def reshape(self: Matrix[T], nrows: int, ncols: int) -> Matrix[T]:
```

> Re-interpret the matrix's shape
>
> Raises `ValueError` if any of the given dimensions are negative, or if their product does not equal the matrix's current size.

```python
def slices(self: Matrix[T], *, by: Rule = Rule.ROW) -> Iterator[Matrix[T]]:
```

> Return an iterator that yields shallow copies of each row or column

```python
def flat_map(self: Matrix[T1], func: Callable[[T1], R]) -> Matrix[R]:
def flat_map(self: Matrix[T1], func: Callable[[T1, T2], R], other1: Matrix[T2] | T2) -> Matrix[R]:
def flat_map(self: Matrix[T1], func: Callable[[T1, T2, T3], R], other1: Matrix[T2] | T2, other2: Matrix[T3] | T3) -> Matrix[R]:
def flat_map(self: Matrix[T1], func: Callable[..., R], *others: Matrix[Tx] | Tx) -> Matrix[R]:
```

> Map `func` across the values in parallel with other sequences and/or objects to produce a new matrix
>
> Raises `ValueError` if operand matrices differ in size.

```python
def map(self: Matrix[T1], func: Callable[[T1], Sequence[R]], *, by: Rule = Rule.ROW) -> Matrix[R]:
def map(self: Matrix[T1], func: Callable[[T1, T2], Sequence[R]], other1: Matrix[T2] | T2, *, by: Rule = Rule.ROW) -> Matrix[R]:
def map(self: Matrix[T1], func: Callable[[T1, T2, T3], Sequence[R]], other1: Matrix[T2] | T2, other2: Matrix[T3] | T3, *, by: Rule = Rule.ROW) -> Matrix[R]:
def map(self: Matrix[T1], func: Callable[..., Sequence[R]], *others: Matrix[Tx] | Tx, by: Rule = Rule.ROW) -> Matrix[R]:
```

> Map `func` across the rows or columns in parallel with other matrices and/or objects to produce a new matrix
>
> Raises `ValueError` if operand matrices differ by the given dimension, or if a mapping result has a length that is not equal to the inverse dimension of the operating matrix.

```python
def collapse(self: Matrix[T1], func: Callable[[Matrix[T1]], R], *, by: Rule = Rule.ROW) -> Matrix[R]:
def collapse(self: Matrix[T1], func: Callable[[Matrix[T1], Matrix[T2] | T2], R], other1: Matrix[T2] | T2, *, by: Rule = Rule.ROW) -> Matrix[R]:
def collapse(self: Matrix[T1], func: Callable[[Matrix[T1], Matrix[T2] | T2, Matrix[T3] | T3], R], other1: Matrix[T2] | T2, other2: Matrix[T3] | T3, *, by: Rule = Rule.ROW) -> Matrix[R]:
def collapse(self: Matrix[T1], func: Callable[..., R], *others: Matrix[Tx] | Tx, by: Rule = Rule.ROW) -> Matrix[R]:
```

> Map `func` across the rows or columns in parallel with other matrices and/or objects to produce a vector of the results
>
> Raises `ValueError` if operand matrices differ by the given dimension.

```python
def mask(self: Matrix[T], selector: Matrix[Any], null: T) -> Matrix[T]:
```

> Replace the elements who have a true parallel value in `selector` with `null`
>
> Raises `ValueError` if the selector differs in size.

```python
def replace(self: Matrix[T], old: T, new: T, *, times: int | None = None) -> Matrix[T]:
```

> Replace elements equal to `old` with `new`
>
> If `times` is given, only the first `times` occurrences of `old` will be replaced.
>
> This method considers two objects equal if a comparison by identity or equality is satisfied, which can sometimes be helpful for replacing objects such as `math.nan`.

```python
def reverse(self: Matrix[T]) -> Matrix[T]:
```

> Reverse the matrix's elements in place

```python
def swap(self: Matrix[T], key1: SupportsIndex, key2: SupportsIndex, *, by: Rule = Rule.ROW) -> Matrix[T]:
```

> Swap the two rows or columns beginning at the given indices
>
> Note that, due to how `Matrix` stores its data, swapping is performed in linear time with respect to the specified dimension.

```python
def flip(self: Matrix[T], *, by: Rule = Rule.ROW) -> Matrix[T]:
```

> Reverse the matrix's rows or columns in place

```python
def flatten(self: Matrix[T], *, by: Rule = Rule.ROW) -> Matrix[T]:
```

> Re-shape the matrix to a row or column vector
>
> If flattened to a column vector, the elements are arranged into column-major order.

```python
def transpose(self: Matrix[T]) -> Matrix[T]:
```

> Transpose the matrix in place

```python
def stack(self: Matrix[T], other: Sequence[T], *, by: Rule = Rule.ROW) -> Matrix[T]:
```

> Stack a sequence or other matrix along the rows or columns
>
> If `other` is a sequence type, but not a matrix, it will be interpreted as a vector.
>
> Raises `ValueError` if the inverse dimension differs between the operand matrices.

```python
def pull(self: Matrix[T], key: SupportsIndex = -1, *, by: Rule = Rule.ROW) -> Matrix[T]:
```

> Remove and return the row or column corresponding to `key`
>
> Raises `IndexError` if the matrix is empty, or if the index is out of range.

```python
def copy(self: Matrix[T], *, deep: bool = False) -> Matrix[T]:
```

> Return a shallow or deep copy of the matrix
