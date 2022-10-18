A mutable sequence-like type for storing the dimensions of a matrix

Instances of `Shape` support integer-indexing (both reading and writing), but not slice-indexing. Negative components are never checked for during write operations.

## Attributes

```python
data: list[int]
```

> A list containing the shape's dimensions
>
> Should be treated as read-only.

## Instance Methods

### Specials

```python
def __init__(self, nrows: int = 0, ncols: int = 0) -> None:
```

> Construct a shape from its two dimensions

```python
def __repr__(self) -> str:
```

> Return a canonical representation of the shape

```python
def __str__(self) -> str:
```

> Return a string representation of the shape

```python
def __eq__(self, other: Any) -> bool:
```

> Return true if the two shapes have equal dimensions, otherwise false

```python
def __ne__(self, other: Any) -> bool:
```

> Return true if the two shapes do not have equal dimensions, otherwise false

```python
def __len__(self) -> Literal[2]:
```

> Return literal 2

```python
def __getitem__(self, key: SupportsIndex) -> int:
```

> Return the dimension corresponding to `key`

```python
def __setitem__(self, key: SupportsIndex, value: int) -> None:
```

> Set the dimension corresponding to `key` with `value`

```python
def __iter__(self) -> Iterator[int]:
```

> Return an iterator over the dimensions of the shape

```python
def __reversed__(self) -> Iterator[int]:
```

> Return a reversed iterator over the dimensions of the shape

```python
def __contains__(self, value: Any) -> bool:
```

> Return true if the shape contains `value`, otherwise false

```python
def __deepcopy__(self, memo: dict[int, Any] | None = None) -> Shape:
def __copy__(self) -> Shape:
```

> Return a copy of the shape
>
> These two methods are equivalent since `Shape` is confined to holding immutable objects.

### Properties

```python
@property
def nrows(self) -> int:
```

> The first dimension of the shape
>
> This property supports assignment.

```python
@property
def ncols(self) -> int:
```

> The second dimension of the shape
>
> This property supports assignment.

```python
@property
def size(self) -> int:
```

> The product of the shape's dimensions

### Normals

```python
def copy(self) -> Shape:
```

> Return a copy of the shape

```python
def reverse(self) -> Shape:
```

> Reverse the shape's dimensions in place

```python
def resolve_index(self, key: SupportsIndex, *, by: Rule = Rule.ROW) -> int:
```

> Return an index `key` as an equivalent integer, respective to a rule
>
> Raises `IndexError` if the key is out of range.

```python
def resolve_slice(self, key: slice, *, by: Rule = Rule.ROW) -> range:
```

> Return a slice `key` as an equivalent sequence of indices, respective to a rule
