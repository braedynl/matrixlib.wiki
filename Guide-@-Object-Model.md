Started under version 0.2.0, this library went from containing a single matrix type, to four matrix types. This change was done to solve a problem with type restrictions - the original `Matrix` class in version 0.1.0 was allowed to hold objects of any type, but it may or may not have been compatible with all of the functionality that the `Matrix` class offered (many of the arithmetic operators, in particular).

Since matrices are often used for number crunching, the decision to split the `Matrix` class into multiple subclasses was made - subclasses that individually handle different numeric types and are able to interoperate with one another, similar to the built-in `complex`, `float`, and `int` classes, but broader.

If you've ever tried getting a handle on numeric types in Python - in a broad, type-safe manner - you'll know that it's quite a painful endeavor. Currently, the abstract base classes from the `numbers` module of the standard library [are not properly usable as type-hints for mypy](https://github.com/python/mypy/issues/3186). Mypy will, instead, consider `int` compatible with `float`, and `float` compatible with `complex` - this system is convenient, but does not capture custom numeric types like [`fractions.Fraction`](https://docs.python.org/3/library/fractions.html).

So as to allow numeric types beyond the built-in ones, a hierarchy of protocols is used to check if objects are "numerical" - but bear in mind that it, for the time being, does not guarantee safety at all times. This protocol hierarchy is shown below. Protocols may not _literally_ derive from one another in code, but the arrows are used to signify that type checkers and instance checks _will pass_ as if it was a literal derivation (part of the magic of protocols).

```mermaid
classDiagram
  ShapeLike o-- MatrixLike
  MatrixLike <|-- ComplexMatrixLike
  ComplexLike <|-- RealLike
  ComplexLike <|-- ComplexMatrixLike
  RealLike <|-- IntegralLike
  RealLike <|-- RealMatrixLike
  IntegralLike <|-- IntegralMatrixLike
  ComplexMatrixLike <|-- RealMatrixLike
  RealMatrixLike <|-- IntegralMatrixLike
  class ShapeLike {
    <<Protocol>>
    nrows
    ncols
    __eq__()
    __len__()
    __getitem__()
    __iter__()
    __reversed__()
    __contains__()
  }
  class MatrixLike {
    <<Protocol>>
    shape
    nrows
    ncols
    size
    __eq__()
    __len__()
    __getitem__()
    __iter__()
    __reversed__()
    __contains__()
    __copy__()
    __and__()
    __rand__()
    __or__()
    __ror__()
    __xor__()
    __rxor__()
    __invert__()
    eq()
    ne()
    slices()
    copy()
  }
  class ComplexLike {
    <<Protocol>>
    __eq__()
    __add__()
    __radd__()
    __sub__()
    __rsub__()
    __mul__()
    __rmul__()
    __truediv__()
    __rtruediv__()
    __pow__()
    __rpow__()
    __neg__()
    __pos__()
    __abs__()
    conjugate()
  }
  class RealLike {
    <<Protocol>>
    __lt__()
    __le__()
    __floordiv__()
    __rfloordiv__()
    __mod__()
    __rmod__()
  }
  class IntegralLike {
    <<Protocol>>
    __index__()
  }
  class ComplexMatrixLike {
    <<Protocol>>
    __matmul__()
    __complex__()
    complex()
  }
  class RealMatrixLike {
    <<Protocol>>
    __gt__()
    __ge__()
    __float__()
    lt()
    le()
    gt()
    ge()
    float()
  }
  class IntegralMatrixLike {
    <<Protocol>>
    __int__()
    int()
  }
```

A few key points to notice with this model are:
- Numeric matrix types are compatible with their corresponding numeric types
- `__bool__()` is undefined
- The bitwise operators that would normally be defined by integral types are left undefined

`__bool__()` is undefined by the hierarchy due to conflicting interpretations - for numbers, the convention is to evaluate true if the value is non-zero, whereas for sequences, the convention is to evaluate true if the length of the sequence is non-zero. For matrix types to be compatible with their parallel numeric type, this method must remain undefined (and is therefore unsafe to use on `ComplexLike` values).

The bitwise operators that would normally be featured by integral types are left undefined by the `IntegralLike` protocol due to the `MatrixLike` protocol using them for their logical interpretation. The bitwise-left and bitwise-right shift operators are not defined by the `MatrixLike` protocol, but are left that way so as to avoid inconsistency with the other bitwise operators.

The concrete implementations featured in this library integrate with the protocol hierarchy in the following manner:

```mermaid
classDiagram
  ShapeLike <|-- Shape
  MatrixLike <|-- Matrix
  Shape o-- Matrix
  ComplexMatrixLike <|-- ComplexMatrix
  Matrix <|-- ComplexMatrix
  RealMatrixLike <|-- RealMatrix
  Matrix <|-- RealMatrix
  Matrix <|-- IntegralMatrix
  IntegralMatrixLike <|-- IntegralMatrix
  class ShapeLike {
    <<Protocol>>
    ...
  }
  class MatrixLike {
    <<Protocol>>
    ...
  }
  class ComplexMatrixLike {
    <<Protocol>>
    ...
  }
  class RealMatrixLike {
    <<Protocol>>
    ...
  }
  class IntegralMatrixLike {
    <<Protocol>>
    ...
  }
  class Shape {
    ...
  }
  class Matrix {
    ...
  }
  class ComplexMatrix {
    ...
  }
  class RealMatrix {
    ...
  }
  class IntegralMatrix {
    ...
  }
```

Note that, unlike the numeric protocols, `ComplexMatrix`, `RealMatrix`, and `IntegralMatrix` are implemented as siblings of one another. This is done to avoid problems with the [Liskov Substitution Principle](https://en.wikipedia.org/wiki/Liskov_substitution_principle), and has the consequence that an object of type `IntegralMatrix` will not pass under a function that takes a `RealMatrix` or `ComplexMatrix`, etc. Instead, users should type-hint and/or narrow with the appropriate protocol - all of which are runtime-checkable.
