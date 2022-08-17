The `Matrix` class overloads all of the comparison operators, and most arithmetic operators. All supported operators of either type (except `@`) are simply wrappers of the [`Matrix.map()` or `Matrix.apply()`](https://github.com/braedynl/matrixlib/wiki/API-Reference:-Matrix-(Type)#normals) methods, with a definition that looks vaguely like:

```python
def __operator__(self: Matrix[T], other: Matrix[Any] | Any) -> Matrix[Any]:
    return self.map(operator, other)  # self.apply() if in-place
```

Where `operator()` is generally a function that just calls the operator it describes.

With Python's data model, there is currently no "complete" way of type-hinting two objects' interaction with an operator. Because of this, the [`Any`](https://docs.python.org/3/library/typing.html#typing.Any) type is hinted and left up to the user to deduce it for the type checker. See the [typing guide](https://github.com/braedynl/matrixlib/wiki/Guide:-Typing) for more information.

## Support

The table below shows the `Matrix` class' operator support. The reverse operator for all that are reversible is always given.

Since matrices have no clear way of determining whether each element of an operand matrix, or a single broadcastable element will be compatible with each of its own elements, the `NotImplemented` constant is *not* returned as it should be (the `@` operator excepted). Often, `TypeError` will be raised if there is an incompatibility somewhere along its mapping process.

| Operator | Support | Augmented Assignment Support | Type |
| :---: | :---: | :---: | :---: |
| `a < b`        | Yes | -   | Comparison |
| `a <= b`       | Yes | -   | Comparison |
| `a == b`       | Yes | -   | Comparison |
| `a != b`       | Yes | -   | Comparison |
| `a > b`        | Yes | -   | Comparison |
| `a >= b`       | Yes | -   | Comparison |
| `a + b`        | Yes | Yes | Arithmetic |
| `a - b`        | Yes | Yes | Arithmetic |
| `a * b`        | Yes | Yes | Arithmetic |
| `a @ b`        | Yes | Yes | Arithmetic |
| `a / b`        | Yes | Yes | Arithmetic |
| `a // b`       | Yes | Yes | Arithmetic |
| `a % b`        | Yes | Yes | Arithmetic |
| `divmod(a, b)` | No  | -   | Arithmetic |
| `a ** b`       | Yes | Yes | Arithmetic |
| `a << b`       | No  | No  | Arithmetic |
| `a >> b`       | No  | No  | Arithmetic |
| `a & b`        | Yes | Yes | Comparison |
| `a ^ b`        | Yes | Yes | Comparison |
| `a \| b`       | Yes | Yes | Comparison |
| `-a`           | Yes | -   | Arithmetic |
| `+a`           | Yes | -   | Arithmetic |
| `abs(a)`       | No  | -   | Arithmetic |
| `~a`           | Yes | -   | Comparison |

All operators marked as being a "comparison" type will generally return a matrix of booleans. The bitwise operators, `&`, `^`, `|`, and `~` are re-interpreted as being logical AND, XOR, OR and NOT, respectively, and are guaranteed to return a matrix of booleans at all times. The standard comparison operators, `<`, `<=`, `==`, `!=`, `>` and `>=` are left up to interpretation by the contained elements, and may return other types, as specified by the [data model](https://docs.python.org/3/reference/datamodel.html#object.__lt__).

You'll notice that the bitwise operators that weren't mentioned prior, `<<` and `>>`, are not supported. This is done to avoid inconsistency with the other bitwise operators. An element-wise left or right shift can be easily broadcasted via the `Matrix.map()` or `Matrix.apply()` methods if needed.

The two "function operators", `divmod()` and `abs()`, are not supported as to avoid confusion with their interpretation. Both are often used on elemental types (like a numeric), and as such, the ambiguity of whether these operations get broadcasted or applied against a demotion of the matrix is avoided by leaving them undefined. Like left and right shift, both can be broadcasted through an alternative method.

### Matrix Multiplication

The `@` operator is the stand-out of the group, as it is the only operator that does not have a "traditional" element-wise meaning. As you could probably guess, it performs matrix multiplication. This interpretation has two important consequences to keep note of:
- The right-hand side operand must be a `Matrix` instance. Non-matrix operands will give `NotImplemented`.
- The augmented assignment variant (`@=`) may alter the shape of the left-hand side matrix.

The implementation for this method is a simple generalization of the [naive matrix multiplication algorithm](https://en.wikipedia.org/wiki/Matrix_multiplication_algorithm#Iterative_algorithm). The summation is performed using [`functools.reduce()`](https://docs.python.org/3/library/functools.html#functools.reduce) (with [`operator.add()`](https://docs.python.org/3/library/operator.html#operator.add)), allowing for a wider variety of types to participate.

Parallelism for this method is currently unsupported, though it is in consideration. Users that heavily rely on matrix multiplication should prefer [NumPy](https://numpy.org/).

## Safety

Since most operators rely on `Matrix.map()` or `Matrix.apply()`, they inherit the safety measure that is put in place by them:

> [`ValueError` is raised] if not all matrix operands are identical in **size**.

Not shapes - **sizes**. This is done to lessen the amount of re-shaping one would have to do to compose a mapping that is limited to equally-shaped matrices, while being a bit more restrictive than the built-in `map()` or `zip()` functions (which iterate until the shortest of their operands has been exhausted). For example, a row and column vector of equal size are entirely compatible under this system:

```python
>>> a = Matrix([
...     1,
...     2,
...     3,
... ], nrows=3, ncols=1)
>>>
>>> b = Matrix([
...     1, 2, 3,
... ], nrows=1, ncols=3)
>>>
>>> c = a + b
>>>
>>> print(c)
|          2 |
|          4 |
|          6 |
(3 × 1)
```

As well as some other strange mixing of shapes you may not expect to be operable:

```python
>>> a = Matrix([
...     1, 2,
...     3, 4,
... ], nrows=2, ncols=2)
>>> 
>>> b = Matrix([
...     1, 2, 3, 4,
... ], nrows=1, ncols=4)
>>>
>>> c = a + b
>>>
>>> print(c)
|          2          4 |
|          6          8 |
(2 × 2)
```

You can think of the matrices as being mapped over their flattened selves, where the resultant values are then inserted to a new matrix of equal shape to the left-hand side matrix.

The exception to this rule is, again, the `@` operator. Unlike the others, it does not bend the rules of linear algebra, and instead checks for equal inner dimensions:

```python
>>> c = a @ b
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "C:\Home\matrixlib\matrixlib\__init__.py", line 563, in __matmul__    
    items, shape = matmul_iterator(self, other)
  File "C:\Home\matrixlib\matrixlib\__init__.py", line 91, in matmul_iterator
    raise ValueError("matrices must have equal inner dimensions")
ValueError: matrices must have equal inner dimensions
```

That is, for the matrix product $C = AB$, matrix $A$ must have a number of columns equal to the number of rows of $B$.

$$ C_{(m \times p)} = A_{(m \times n)} B_{(n \times p)} $$

The product is a matrix whose shape is equal $A$'s number of rows, followed by $B$'s number of columns.