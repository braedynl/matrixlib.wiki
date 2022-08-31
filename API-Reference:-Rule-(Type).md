The direction by which to operate within a matrix

The value of a rule member is usable as an index that retrieves the rule's corresponding dimension from a matrix's shape (or any two-element sequence type).

Additional methods are included to aid in managing index resolution and row or column-sequencing in a one-dimensional container.

## Members

```python
ROW: int = 0
```

> Row-rule; corresponds to the first element of a sequence

```python
COL: int = 1
```

> Column-rule; corresponds to the second element of a sequence

## Instance Methods

### Specials

```python
def __index__(self) -> int:
```

> Return the rule's value
>
> This exists so that members can be used directly as an index for sequences that coerce integer keys via `operator.index()`.

### Properties

```python
@property
def inverse(self) -> Rule:
```

> The rule's inverse
>
> The column-rule if row-rule, or the row-rule if column-rule. Equivalent to `Rule(not self.value)`.

```python
@property
def true_name(self) -> str:
```

> The rule's unformatted name

### Normals

```python
def subshape(self, shape: Shape) -> Shape:
```

> Return the rule's shape given the matrix's shape

```python
def serialize(self, index: int, shape: Shape) -> tuple[int, int, int]:
```

> Return the start, stop and step values required to create a range or slice object of the rule's shape beginning at `index`
>
> The input `index` must be positive - negative indices may produce unexpected results. This requirement is not checked for.

```python
def range(self, index: int, shape: Shape) -> range:
```

> Return a range of indices that can be used to construct a sub-sequence of the rule's shape beginning at `index`
>
> See `serialize()` for more details.

```python
def slice(self, index: int, shape: Shape) -> slice:
```

> Return a slice that can be used to construct a sub-sequence of the rule's shape beginning at `index`
>
> See `serialize()` for more details.