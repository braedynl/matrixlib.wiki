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
