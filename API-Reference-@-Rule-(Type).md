The direction by which to operate within a matrix

Rule members are usable as an index that retrieves the rule's corresponding dimension from a matrix's shape (or any two-element sequence type).

## Members

```python
ROW: Literal[0]
```

> Row-rule; corresponds to the first element of a sequence

```python
COL: Literal[1]
```

> Column-rule; corresponds to the second element of a sequence

## Methods

### Specials

```python
def __index__(self: Self) -> int: ...
```

> Return the rule's value
>
> This exists so that members can be used directly as an index for sequences that coerce integer keys via `operator.index()`.

_Removed in v0.2.0: `Rule` now inherits its `__index__()` definition from built-in `int`._

### Properties

```python
@property
def inverse(self: Self) -> Rule: ...
```

> The rule corresponding to the opposite dimension

```python
@property
def handle(self: Self) -> Literal["row", "column"]: ...
```

> The rule's non-Pythonized name

_Changed in v0.2.0: Renamed from `Rule.true_name`._

### Normals

```python
def subshape(self: Self, shape: Shape) -> Shape: ...
```

> Return the rule's shape given the matrix's shape

_Removed in v0.2.0: Use `Shape.subshape()`._

```python
def serialize(self: Self, index: int, shape: Shape) -> tuple[int, int, int]: ...
```

> Return the start, stop and step values required to create a range or slice object of the rule's shape beginning at `index`
>
> The input `index` must be positive - negative indices may produce unexpected results. This requirement is not checked for.

_Removed in v0.2.0: Use `Shape.sequence()`._

```python
def range(self: Self, index: int, shape: Shape) -> range: ...
```

> Return a range of indices that can be used to construct a sub-sequence of the rule's shape beginning at `index`
>
> See `serialize()` for more details.

_Removed in v0.2.0: Use `Shape.range()`._

```python
def slice(self: Self, index: int, shape: Shape) -> slice: ...
```

> Return a slice that can be used to construct a sub-sequence of the rule's shape beginning at `index`
>
> See `serialize()` for more details.

_Removed in v0.2.0: Use `Shape.slice()`._