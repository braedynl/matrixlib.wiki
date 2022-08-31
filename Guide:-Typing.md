MatrixLib was built with typing support in mind from the very beginning. Usage of [mypy](https://mypy.readthedocs.io/en/stable/) (or similar) is supported and encouraged.

There is, unfortunately, a limitation when it comes to hinting comparison and arithmetic operator overloads at this time. Most will look something like this:

```python
def __add__(self: Matrix[Any], other: Sequence[Any] | Any) -> Matrix[Any]:
    return self.copy().flat_map(operator.add, other)
```

The reason being that hinting two objects' interaction with an operator is not entirely doable at the moment. This can *almost* be accomplished with protocols:

```python
import typing
from typing import Protocol, TypeVar

T = TypeVar("T")
R = TypeVar("R")

T_co = TypeVar("T_co", covariant=True)
T_contra = TypeVar("T_contra", contravariant=True)

class SupportsAdd(Protocol[T_contra, T_co]):
    
    def __add__(self, other: T_contra) -> T_co:
        ...

class SupportsRAdd(Protocol[T_contra, T_co]):

    def __radd__(self, other: T_contra) -> T_co:
        ...


@typing.overload
def add(a: SupportsAdd[T, R], b: T) -> R:
    pass

@typing.overload
def add(a: T, b: SupportsRAdd[T, R]) -> R:
    pass

def add(a, b):
    return a + b
```

```python
c = add(a=1, b=2.0)  # OK
reveal_type(c)       # Revealed type is "builtins.float"
```

This will give a misleading error for two objects that are not addable, however:

```python
c = add(a="string", b=2.0)  # Cannot infer type argument 1 of "add"
reveal_type(c)
```

Even if these protocols worked as intended, there is additional trouble involving the `Matrix` class' [invariance](https://mypy.readthedocs.io/en/stable/generics.html#variance-of-generic-types). Thus, the `Any` type is hinted, and deducing it for the type checker is left as responsibility for the user (optionally, of course).

```python
a = Matrix([
    'a', 'b', 'c',
    'd', 'e', 'f',
    'g', 'h', 'i',
], nrows=3, ncols=3)

b = Matrix([
    1, 2, 3,
    4, 5, 6,
    7, 8, 9,
], nrows=3, ncols=3)
```

```python
c = a * b
reveal_type(c)  # Revealed type is "matrixlib.Matrix[Any]"
```

```python
c: Matrix[str] = a * b  # OK
reveal_type(c)          # Revealed type is "matrixlib.Matrix[builtins.str]"
```

If a system for properly type-hinting this kind of behavior is added to a future version of Python, then it will be swiftly adopted for use in the `Matrix` class.

The matrix multiplication operator (`@`) unfortunately resorts to using `Any` types as well, since its behavior depends on both multiplication and addition, but in a very specific way. Needless to say, its behavior is also not fully capturable in type-hints at the moment.

```python
>>> a = Matrix([
...     'a', 'b', 'c',
...     'd', 'e', 'f',
...     'g', 'h', 'i',  
... ], nrows=3, ncols=3)
>>>
>>> b = Matrix([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,        
... ], nrows=3, ncols=3)
>>>
>>> c = a @ b    
>>>  
>>> print(c)
| abbbbcccc… aabbbbbcc… aaabbbbbb… |
| deeeeffff… ddeeeeeff… dddeeeeee… |
| ghhhhiiii… gghhhhhii… ggghhhhhh… |
(3 × 3)
```

For a "valid" matrix product, [Wikipedia](https://en.wikipedia.org/wiki/Matrix_multiplication) describes that, in general...

> ...the entries are numbers, but they may be any kind of mathematical objects for which an addition and a multiplication are defined, that are associative, and such that the addition is commutative, and the multiplication is distributive with respect to the addition.

The `__matmul__()` implementation tries its best at being type-agnostic, so products like the above are sometimes possible (though, for strings and integers, specifically, it may not be very efficient due to the cost of `str.__add__()`).