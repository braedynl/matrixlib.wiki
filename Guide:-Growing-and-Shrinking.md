When working with matrices in general, it's fairly uncommon that the user doesn't know their shapes beforehand. With the way that the `Matrix` type is implemented, however, growing and shrinking a matrix without complete knowledge of its future shape is doable, and made to be quick.

To add rows, columns, or other matrices, you can use the `stack()` method:

```python
>>> from matrixlib import Matrix, Rule
>>>
>>> a = Matrix([], nrows=0, ncols=3)  # If stacking by row, you must know the number of
>>>                                   # columns, and vice versa
>>> rows = (
...     [1, 2, 3],
...     [4, 5, 6],
...     [7, 8, 9],
... )
>>> for row in rows:
...     a.stack(row, by=Rule.ROW)  # Row-rule is the default
...
>>> print(a)
|          1          2          3 |
|          4          5          6 |
|          7          8          9 |
(3 × 3)
```

```python
>>> b = Matrix([], nrows=3, ncols=0)
>>>
>>> cols = (
...     [1, 2, 3],  # Same as the `rows` tuple, but now these
...     [4, 5, 6],  # are interpreted as column vectors
...     [7, 8, 9],
... )
>>> for col in cols:
...     b.stack(col, by=Rule.COL)
...
>>> print(b)
|          1          4          7 |
|          2          5          8 |
|          3          6          9 |
(3 × 3)
```

```python
>>> a.stack(-a, by=Rule.ROW)  # Negating RHS matrix so that the change is clearer
>>> print(a)
|          1          2          3 |
|          4          5          6 |
|          7          8          9 |
|         -1         -2         -3 |
|         -4         -5         -6 |
|         -7         -8         -9 |
(6 × 3)
```

```python
>>> b.stack(-b, by=Rule.COL)
>>> print(b)
|          1          4          7         -1         -4         -7 |
|          2          5          8         -2         -5         -8 |
|          3          6          9         -3         -6         -9 |
(3 × 6)
```

Important to note, however, is that stacking by column has a worst-case runtime complexity of $O(M(N_l + N_r))$, where $M$ is the number of rows, $N_l$ is the number of columns of the LHS matrix, and $N_r$ is the number of columns of the RHS matrix. This is due to the [row-major ordering](https://en.wikipedia.org/wiki/Row-_and_column-major_order) of elements in the matrix's `list` object. Stacking by row is significantly faster, at a runtime complexity of just $O(K)$ (amortized), where $K$ is the size of the RHS matrix. This is achieved simply by calling `list.extend()`, internally.

For two row vectors that are being stacked by column, the operation is performed at the better, $O(K)$, runtime. This optimization happens because no interspersing of elements must occur for an equivalent "stacked representation".

To remove rows or columns, there is the `pull()` method:

```python
>>> c = a.pull(by=Rule.ROW)  # Row-rule is the default, as always. A row/column index can also
>>> print(a)                 # be specified - it defaults to -1, alike `MutableSequence.pop()`
|          1          2          3 |
|          4          5          6 |
|          7          8          9 |
|         -1         -2         -3 |
|         -4         -5         -6 |
(5 × 3)
>>>
>>> print(c)  # The row/column that was pulled is returned
|         -7         -8         -9 |
(1 × 3)
```

```python
>>> d = b.pull(by=Rule.COL) 
>>> print(b)
|          1          4          7         -1         -4 |
|          2          5          8         -2         -5 |
|          3          6          9         -3         -6 |
(3 × 5)
>>>
>>> print(d)
|         -7 |
|         -8 |
|         -9 |
(3 × 1)
```

Just as with stacking, pulling by row is faster than by column, but only if the last row is the one that is being pulled. When pulled at any other index, _in either direction_, the runtime will be similar, at roughly $O(MN)$ - pulling the last row is $O(N)$. This makes the matrix usable as a kind of LIFO "sequence stack", though you'd probably just want to use a `list`, unless the `Matrix` methods are desirable (keep in mind that `Matrix` stores its data one-dimensionally, meaning that matrices must read-in all of the incoming elements as opposed to the container of those elements, as what would occur if calling `list.append()` for a `list[Sequence]` instance).

## Parallelism to Mutable Sequences

The nomenclature of these methods is knowingly inconsistent with the built-in `MutableSequence` ABC, since `MutableSequence` defines methods that pertain to a one-dimensional container. While `Matrix` uses a one-dimensional container for its element storage, it does not make sense for an appendation or removal by element to occur in general, since it can produce an irregular (or sometimes called "jagged") matrix for non-vector shapes.

There is, however, a parallel relationship between the types that may help to reinforce their use-cases:

| `Matrix` Method | Analogous Method for `MutableSequence` Types |
| :---: | :---: |
| `stack(Sequence)` | `append()` |
| `stack(Matrix)`   | `extend()` |
| `pull()`          | `pop()`    |

As is hopefully clear by now, growing and shrinking a matrix is fastest when done by row. I recommend being light on these kinds of operations when done by column. If a lot of stacking by column must be done, it may help to transpose the matrix first, and stack by row (bearing in mind how you'll have to "flip" dimensions correspondingly).