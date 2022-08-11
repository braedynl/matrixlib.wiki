The direction by which to operate within a matrix

Analogous to NumPy's [axes](https://numpy.org/doc/stable/glossary.html#term-axis), but as an [enum](https://docs.python.org/3/library/enum.html) with just two members, `ROW` and `COL`. Parts of the documentation may refer to these members as "row-rule" and "column-rule".

Members of this enum do not support equality with their integer values (meaning, a 0 or 1 cannot pass as a substitute for using `Rule.ROW` or `Rule.COL`).

The `Rule` class definition is contained within the top-level module, matrixlib/\_\_init\_\_.py.

## Definition

This class does not implement a majority of its functionality, since it is inherited from `Enum`. The definition is short enough to be displayed in its entirety:

```python
class Rule(Enum):

    ROW: int = 0
    COL: int = 1
```