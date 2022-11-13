This library was built with typing support in mind from the very beginning. Usage of [mypy](https://mypy.readthedocs.io/en/stable/) (or similar) is supported and encouraged.

With respect to the numeric matrix types, however, there are a few limitations. These types all derive from `Matrix` with a generic type argument bound to the closest numeric-like protocol - `ComplexMatrix`, `RealMatrix`, and `IntegralMatrix` are each restricted to `ComplexLike`, `RealLike`, and `IntegralLike` values, respectively.

These numeric protocols work as a safe-guard for a majority of cases:

```python
a = ComplexMatrix([  # Value of type variable "ComplexLikeT" of "ComplexMatrix" cannot be "str"
    'a', 'b', 'c',
    'd', 'e', 'f',
    'g', 'h', 'i',
], nrows=3, ncols=3)
```

One instance where they can fail, however, is in custom numeric types that do not interoperate with others in a safe manner:

```python
from decimal import Decimal

a = RealMatrix(map(Decimal, [  # OK
    1, 2, 3,
    4, 5, 6,
    7, 8, 9,
]), nrows=3, ncols=3)

b = RealMatrix([
    1.0, 2.0, 3.0,
    4.0, 5.0, 6.0,
    7.0, 8.0, 9.0,
], nrows=3, ncols=3)

c = a + b  # TypeError: unsupported operand type(s) for +: 'decimal.Decimal' and 'float'
```

(This is also the reason why `Decimal` is not registered under the `numbers.Real` ABC)

The operators of all numeric matrix types give "special treatment" to the built-in numeric types, and will lose some precision when working with custom ones (as hinting operator interactions within a collection is not quite doable at the moment):

```python
a = RealMatrix[float]([
    1, 2, 3,
    4, 5, 6,
    7, 8, 9,
], nrows=3, ncols=3)

b = ComplexMatrix[complex]([
    1j, 2j, 3j,
    4j, 5j, 6j,
    7j, 8j, 9j,
], nrows=3, ncols=3)

c = a + b  # OK

reveal_type(c)  # Revealed type is "matrices.matrices.ComplexMatrix[builtins.complex]"
```

```python
from fractions import Fraction

a = RealMatrix[Fraction](map(Fraction, [
    1, 2, 3,
    4, 5, 6,
    7, 8, 9,
]), nrows=3, ncols=3)

b = ComplexMatrix[complex]([
    1j, 2j, 3j,
    4j, 5j, 6j,
    7j, 8j, 9j,
], nrows=3, ncols=3)

c = a + b  # OK

reveal_type(c)  # Revealed type is "matrices.matrices.ComplexMatrix[Any]"
```

In cases like this, the matrix type will be deduced, but the exact type argument will have to be narrowed by the user. If the custom numeric type follows the protocol guidelines correctly (which `Fraction` does), then it is a guarantee that the type argument will be an instance of the resultant matrix's type bound (`ComplexLike`, in this circumstance - `Fraction` will return a `complex` object).

When operating with a foreign type that _may_ implement an operator overload for the matrix's contained values, operators will fall back to a `Matrix` type:

```python
a = IntegralMatrix([
    1, 2, 3,
    4, 5, 6,
    7, 8, 9,
], nrows=3, ncols=3)

b = a * 'c'

reveal_type(b)  # Revealed type is "matrices.matrices.Matrix[Any]"
```

In this case, `b` is more specifically a `Matrix[str]`, as `str` implements an `__rmul__()` that accepts `int` objects.
