This is the official API reference for Matrices-Py.

The top-level module, \_\_init\_\_.py, imports everything from the library's sub-modules. Specifying a sub-module from the library can be done, but it is not required. The classes that are core to this library's design are given unique pages (`Matrix`, `Rule`, and `Shape`) - the numeric derivations of `Matrix` simply add element-wise operators for common use cases, and have further explanations in the [Guide](Guide).

Library structure, as of version 0.2.3:

```
matrices/
 ├── tests/
 │    └── ...
 ├── __init__.py
 ├── matrices.py
 │    ├── Matrix
 │    ├── ComplexMatrix
 │    ├── RealMatrix
 │    └── IntegralMatrix
 ├── protocols.py
 │    ├── ComplexLike
 │    ├── RealLike
 │    ├── IntegralLike
 │    ├── ShapeLike
 │    ├── MatrixLike
 │    ├── ComplexMatrixLike
 │    ├── RealMatrixLike
 │    └── IntegralMatrixLike
 ├── rule.py
 │    ├── Rule
 │    ├── ROW
 │    └── COL
 ├── shape.py
 │    └── Shape
 └── utilities.py
      ├── likewise()
      ├── logical_and()
      ├── logical_or()
      ├── logical_xor()
      ├── logical_not()
      └── conjugate()
```

(Everything is contained within the \_\_init\_\_.py module in all versions prior to 0.2.0)
