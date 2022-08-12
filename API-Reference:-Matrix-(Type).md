A sequence type for manipulating arbitrary data types in both one and two dimensions.

The `Matrix` type implements the built-in `collections.abc.Sequence` interface. Unlike NumPy arrays, `Matrix` instances are *mutable*, and will perform certain operations in place - most will additionally return `self`, allowing for methods to be chained.

If you haven't already, reading through the guides is recommended, as this class does not implement a strict two-dimensional interface - something that may be odd at first exposure.

Operations from linear algebra are in a sub-module, `matrixlib.algebra`, as `Matrix` methods attempt to maintain type-agnosticism (and most algebraic functions are specific to numerical objects). The [transpose](https://en.wikipedia.org/wiki/Transpose) is arguably an operation from linear algebra, too, but it is type-agnostic and has broader uses outside of number crunching.

## Properties

```python
@property
def shape(self: Matrix[T]) -> Shape:
```

> A tuple of the matrix's number of rows and columns

```python
@property
def size(self: Matrix[T]) -> int:
```

> The product of the number of rows and columns
>
> Equivalent to calling `__len__()`.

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

## Class Methods

```python
@classmethod
def new(cls: Type[Matrix], data: list[T], shape: Shape) -> Matrix[T]:
```

> Construct a matrix directly from a data list and shape
>
> This method exists primarily for the benefit of matrix-producing functions that have "pre-validated" the data and shape.
>
> Should be used with caution - this method is not marked as internal because its usage is not entirely discouraged if you're aware of the dangers.
>
> The following properties are required to construct a valid matrix:
> - `data` must be a flattened `list`. That is, the elements of the matrix must be on the shallowest depth. A nested list would imply a matrix that contains `list` instances.
> - `shape` must be a [`Shape`](https://github.com/braedynl/matrixlib/wiki/API-Reference:-Shape-(Type)), where the product of its dimensions must equal `len(data)`.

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
def map(self: Matrix[T1], func: Callable[[T1], R]) -> Matrix[R]:
def map(self: Matrix[T1], func: Callable[[T1, T2], R], other1: Matrix[T2] | T2) -> Matrix[R]:
def map(self: Matrix[T1], func: Callable[[T1, T2, T3], R], other1: Matrix[T2] | T2, other2: Matrix[T3] | T3) -> Matrix[R]:
def map(self: Matrix[T1], func: Callable[..., R], *others: Matrix[Tx] | Tx) -> Matrix[R]:
```

> Map `func` to each element of the matrix to compose a new one, optionally in parallel with elements and/or other matrices
>
> Raises `IncompatibilityError` if not all matrix operands are identical in size. Non-matrix operands will never raise this exception.
>
> The operating matrix is always selected for the resultant matrix's shape.

```python
def apply(self: Matrix[T1], func: Callable[[T1], R]) -> Matrix[R]:
def apply(self: Matrix[T1], func: Callable[[T1, T2], R], other1: Matrix[T2] | T2) -> Matrix[R]:
def apply(self: Matrix[T1], func: Callable[[T1, T2, T3], R], other1: Matrix[T2] | T2, other2: Matrix[T3] | T3) -> Matrix[R]:
def apply(self: Matrix[T1], func: Callable[..., R], *others: Matrix[Tx] | Tx) -> Matrix[R]:
```

> Apply `func` to each element of the matrix, optionally in parallel with elements and/or other matrices
>
> Raises `IncompatibilityError` if not all matrix operands are identical in size. Non-matrix operands will never raise this exception.

```python
def rows(self: Matrix[T]) -> Iterator[Matrix[T]]:
```

> Return an iterator over the rows of the matrix

```python
def cols(self: Matrix[T]) -> Iterator[Matrix[T]]:
```

> Return an iterator over the columns of the matrix

```python
def replace(self: Matrix[T], old: T, new: T, *, times: int | None = None) -> Matrix[T]:
```

> Replace elements equal to `old` with `new`
>
> If `times` is given, only the first `times` occurrences of `old` will be replaced.
>
> This method considers two objects equal if a comparison by identity or equality is satisfied, meaning that some objects that can only be checked by identity may be replaced through this method (e.g., `math.nan` and similar objects)

```python
def reverse(self: Matrix[T]) -> Matrix[T]:
```

> Reverse the matrix's elements in place

```python
def swap(self: Matrix[T], i: int, j: int, *, by: Rule = Rule.ROW) -> Matrix[T]:
```

> Swap the two rows or columns beginning at indices `i` and `j`
>
> Note that, due to how `Matrix` stores its data, swapping is performed in linear time with respect to the specified dimension.

```python
def flip(self: Matrix[T], *, by: Rule = Rule.ROW) -> Matrix[T]:
```

> Reverse the matrix's rows or columns in place
>
> If the operating matrix is a row or column vector, it's recommended to use `reverse()` for better performance.

```python
def flatten(self: Matrix[T]) -> Matrix[T]:
```

> Flatten the matrix in place

```python
def transpose(self: Matrix[T]) -> Matrix[T]:
```

> Transpose the matrix in place

```python
def stack(self: Matrix[T], other: Matrix[T], *, by: Rule = Rule.ROW) -> Matrix[T]:
```

> Stack another matrix onto the operating matrix by row or column
>
> Raises `IncompatibilityError` is the opposite dimension corresponding to the given rule is unequal between the operand matrices.

```python
def copy(self: Matrix[T], *, deep: bool = False) -> Matrix[T]:
```

> Return a shallow or deep copy of the matrix

## Special Methods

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
> Customizable string formatting (through `__format__()`) is a planned addition. For the time being, custom formatting must be done manually.

```python
def __lt__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
def __le__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
def __eq__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
def __ne__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
def __gt__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
def __ge__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
```

> Return the mapping of operators `<`, `<=`, `==`, `!=`, `>`, and `>=`, respectively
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
def __getitem__(self: Matrix[T], key: int) -> T:
def __getitem__(self: Matrix[T], key: slice) -> Matrix[T]:
def __getitem__(self: Matrix[T], key: tuple[int, int]) -> T:
def __getitem__(self: Matrix[T], key: tuple[int, slice]) -> Matrix[T]:
def __getitem__(self: Matrix[T], key: tuple[slice, int]) -> Matrix[T]:
def __getitem__(self: Matrix[T], key: tuple[slice, slice]) -> Matrix[T]:
```

> Return the element or sub-matrix corresponding to `key`
>
> If the `key` is an integer or slice, it is treated as if it is indexing the flattened matrix, returning the corresponding value(s) in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order). A slice will always return a new matrix of shape `(1, N)`, where `N` is the length of the slice's range.
>
> If the `key` is a tuple, the first index is applied against the rows, while the second is applied against the columns. A tuple of two integers, `(i, j)`, will return the element at column `j`, within row `i`. All other tuple variations will return a new sub-matrix of shape `(M, N)`, where `M` is the length of the first slice's range, and `N` is the length of the second slice's range - either becomes 1 if the sub-key is an integer.

```python
def __setitem__(self: Matrix[T], key: int, value: T) -> None:
def __setitem__(self: Matrix[T], key: slice, value: Iterable[T]) -> None:
def __setitem__(self: Matrix[T], key: tuple[int, int], value: T) -> None:
def __setitem__(self: Matrix[T], key: tuple[int, slice], value: Iterable[T]) -> None:
def __setitem__(self: Matrix[T], key: tuple[slice, int], value: Iterable[T]) -> None:
def __setitem__(self: Matrix[T], key: tuple[slice, slice], value: Iterable[T]) -> None:
```

> Overwrite the element or sub-matrix corresponding to `key` with `value`
> 
> If the `key` is an integer or slice, it is treated as if it is indexing the flattened matrix, overwriting the corresponding value(s) in [row-major order](https://en.wikipedia.org/wiki/Row-_and_column-major_order).
>
> If the `key` is a tuple, the first index is applied against the rows, while the second is applied against the columns. A tuple of two integers, `(i, j)`, will overwrite the element at column `j`, within row `i`. All other tuple variations will overwrite a sub-matrix of shape `(M, N)`, where `M` is the length of the first slice's range, and `N` is the length of the second slice's range - either becomes 1 if the sub-key is an integer.
>
> If overwriting a range of values using a slice or tuple of slices, this method will take as many elements from `value` as it can, stopping if there are not enough values within the iterable to overwrite the entire range, while the remaining elements stay unaltered. Note that this is different from how built-in `list` handles slice assignment - as a shorter iterable will trim the unselected elements from the end of the list.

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
def __add__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
def __sub__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
def __mul__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
def __truediv__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
def __floordiv__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
def __mod__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
def __pow__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
```

> Return the mapping of binary operators `+`, `-`, `*`, `/`, `//`, `%`, and `**`, respectively
>
> Reversal and augmented assignment is supported for these methods.

```python
def __and__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[bool]:
def __xor__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[bool]:
def __or__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[bool]:
```

> Return the mapping of logical AND, XOR, and OR, respectively
>
> Reversal and augmented assignment is supported for these methods.

```python
def __matmul__(self: Matrix[T], other: Matrix[Any]) -> Matrix[Any]:
```

> Return the matrix product
>
> Reversal and augmented assignment is supported for this method. Note that, during augmented assignment, the left-hand side matrix's shape may be altered.
>
> In general, elements must behave numerically in their implementation of `__add__()` and `__mul__()` for a valid matrix product. This method attempts to generalize by using a [left fold](https://docs.python.org/3/library/functools.html#functools.reduce) for summation.
>
> If the operand matrices of are of empty shapes `(M, 0)` and `(0, N)`, respectively, the product will be an `(M, N)` matrix filled with `None`.

```python
def __neg__(self: Matrix[T]) -> Matrix[Any]:
def __pos__(self: Matrix[T]) -> Matrix[Any]:
```

> Return the mapping of unary operators `-` and `+`, respectively

```python
def __invert__(self: Matrix[T]) -> Matrix[bool]:
```

> Return the mapping of logical NOT

```python
def __copy__(self: Matrix[T]) -> Matrix[T]:
```

> Return a shallow copy of the matrix

```python
def __deepcopy__(self: Matrix[T], memo: dict[int, Any] | None = None) -> Matrix[T]:
```

> Return a deep copy of the matrix
