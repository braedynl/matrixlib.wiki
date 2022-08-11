The dimensions of a matrix

A [named tuple](https://docs.python.org/3/library/typing.html#typing.NamedTuple) of two integer fields, `nrows` and `ncols`.

Note that there is no validation of arguments on construction - the limits of valid dimensions are left up the matrix implementation, meaning that negative dimensions are free to be interpreted by sub-classes.

The `Shape` class definition is contained within the top-level module, matrixlib/\_\_init\_\_.py.

## Definition

This class does not implement a majority of its functionality, since it is inherited from `NamedTuple`. The definition is short enough to be displayed in its entirety:

```python
class Shape(NamedTuple):

    nrows: int
    ncols: int

    def __str__(self) -> str:
        return f"{self.nrows} × {self.ncols}"
```