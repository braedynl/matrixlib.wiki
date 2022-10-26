A mutable collection type for storing matrix dimensions

Instances of `Shape` support integer - but not slice - indexing. Negative values are accepted by writing operations, and is left up to the matrix implementation to consider.

Shapes should not be written-to when exposed by a matrix object, unless stated otherwise by the matrix class' documentation.

## Attributes

```python
data: list[int]
```

> A list containing the shape's dimensions

## Methods

### Specials

```python
def __init__(self: Self, nrows: int = 0, ncols: int = 0) -> None: ...
```

> Construct a shape from its two dimensions

```python
def __repr__(self: Self) -> str: ...
```

> Return a canonical representation of the shape

```python
def __str__(self: Self) -> str: ...
```

> Return a string representation of the shape

```python
def __eq__(self: Self, other: Any) -> bool: ...
```

> Return true if the two shapes are equal, otherwise false

```python
def __len__(self: Self) -> Literal[2]: ...
```

> Return literal 2

```python
def __getitem__(self: Self, key: SupportsIndex) -> int: ...
```

> Return the dimension corresponding to `key`

```python
def __setitem__(self: Self, key: SupportsIndex, value: int) -> None: ...
```

> Set the dimension corresponding to `key` with `value`

```python
def __iter__(self: Self) -> Iterator[int]: ...
```

> Return an iterator over the dimensions of the shape

```python
def __reversed__(self: Self) -> Iterator[int]: ...
```

> Return a reversed iterator over the dimensions of the shape

```python
def __contains__(self: Self, value: Any) -> bool: ...
```

> Return true if the shape contains `value`, otherwise false

```python
def __copy__(self: Self) -> Shape: ...
def __deepcopy__(self: Self, memo: Optional[dict[int, Any]] = None) -> Shape: ...
```

> Return a copy of the shape
>
> These two methods are equivalent since `Shape` is confined to holding immutable objects.

### Properties

```python
@property
def nrows(self: Self) -> int: ...
```

> The first dimension of the shape
>
> This property supports assignment.

```python
@property
def ncols(self: Self) -> int: ...
```

> The second dimension of the shape
>
> This property supports assignment.

```python
@property
def size(self: Self) -> int: ...
```

> The product of the shape's dimensions

_Removed in v0.2.0: Use `shape.nrows * shape.ncols`._

### Normals

```python
def copy(self: Self) -> Shape: ...
```

> Return a copy of the shape

```python
def reverse(self: Self) -> Shape: ...
```

> Reverse the shape's dimensions in place

```python
def subshape(self: Self, *, by: Rule = Rule.ROW) -> Shape: ...
```

> Return the shape of any sub-matrix in the given rule's form

_New in v0.2.0._

```python
def resolve_index(self: Self, key: SupportsIndex, *, by: Rule = Rule.ROW) -> int: ...
```

> Return an index `key` as an equivalent integer, respective to a rule
>
> Raises `IndexError` if the key is out of range.

```python
def resolve_slice(self: Self, key: slice, *, by: Rule = Rule.ROW) -> range: ...
```

> Return a slice `key` as an equivalent sequence of indices, respective to a rule

```python
def sequence(self: Self, index: int, *, by: Rule = Rule.ROW) -> tuple[int, int, int]: ...
```

> Return the start, stop, and step values required to create a range or slice object of the given rule's shape beginning at `index`
>
> The input `index` must be positive - negative indices may produce unexpected results. This requirement is not checked for.

_New in v0.2.0._

```python
def range(self: Self, index: int, *, by: Rule = Rule.ROW) -> range: ...
```

> Return a range of indices that can be used to construct a sub-matrix of the rule's shape beginning at `index`

_New in v0.2.0._

```python
def slice(self: Self, index: int, *, by: Rule = Rule.ROW) -> slice: ...
```

> Return a slice that can be used to construct a sub-matrix of the rule's shape beginning at `index`

_New in v0.2.0._
