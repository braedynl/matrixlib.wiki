The direction by which to operate within a matrix

Analogous to NumPy's [axes](https://numpy.org/doc/stable/glossary.html#term-axis), but as an enum with just two members, `ROW` and `COL`. Parts of the documentation may refer to these members as "row-rule" and "column-rule".

Members of this enum do not support equality with their integer values (meaning, a 0 or 1 cannot pass as a substitute for using `Rule.ROW` or `Rule.COL`).

See the [enum documentation](https://docs.python.org/3/library/enum.html) for more details.