The dimensions of a matrix

A named tuple of two integer fields, `nrows` and `ncols`.

Note that there is no validation of arguments on construction - the limits of valid dimensions are left up the matrix implementation, meaning that negative dimensions are free to be interpreted by sub-classes.

See the [named tuple documentation](https://docs.python.org/3/library/typing.html#typing.NamedTuple) for more details.