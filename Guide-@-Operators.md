The set of matrix classes that come packaged in this library (which we'll refer to as being the "built-in" matrices) overload most of the Python operators to have an element-wise interpretation. It is important to note, however, that the parent to all matrices, `Matrix`, only overloads the operators that are (or, at least should be) type-agnostic. It is the job of sub-classes - built-in or user-created - to implement additional operators.

Most operators internally call a specialized [mapping function](https://en.wikipedia.org/wiki/Map_(higher-order_function)) whose inner function simply calls the same operator on each element (or, pair of elements in the case of binary operators). The process is roughly equivalent to:

```python
def __unary_operator__(self):
    return MyMatrix(map(unary_operator, self), *self.shape)

def __binary_operator__(self, other):
    if isinstance(other, MatrixLike):
        if self.shape != other.shape:
            raise ValueError
        it = iter(other)
    else:
        if 0 in self.shape:
            raise ValueError
        it = itertools.repeat(other)
    return MyMatrix(map(binary_operator, self, it), *self.shape)
```

In some cases, the returned matrix type (whose stand-in is the `MyMatrix` class) changes depending on how narrowly it can deduce the return type from its inner function.

For an example, we'll look at one operator overload implemented by `Matrix`: the `__and__()` overload, or `&` operator. This operator, along with its other bitwise "siblings" (`__or__()`, `__xor__()` and `__invert__()`), are interpreted as being their *logical* parallel. Meaning that `a & b`, for two matrices `a` and `b`, performs an element-wise logical AND:

```python
>>> a = Matrix([
...     0, 1, 0,
...     0, 1, 0,
...     1, 1, 1,
... ], nrows=3, ncols=3)
>>>
>>> b = Matrix([
...     1, 1, 1,
...     0, 0, 0,
...     1, 1, 1,
... ], nrows=3, ncols=3)
>>>
>>> c = a & b
>>> print(c)
|      False       True      False |
|      False      False      False |
|       True       True       True |
(3 × 3)
```

A non-matrix object is interpreted as being equivalent to a matrix of the same shape, but filled solely by the object:

```python
>>> d = a & 1
>>> print(d)
|      False       True      False |
|      False       True      False |
|       True       True       True |
(3 × 3)
>>>
>>> d = a & Matrix.fill(1, *a.shape)  # Equivalent, but slower and costs more memory
>>> print(d)
|      False       True      False |
|      False       True      False |
|       True       True       True |
(3 × 3)
```

The underlying function that gets mapped across the values guarantees a boolean result, and so the returned matrix type is actually a more specific sub-class, `IntegralMatrix`:

```python
>>> type(d)
<class 'matrices.matrices.IntegralMatrix'>
```

The above *does not* apply to comparison operators - or, not *entirely*, rather. Like the arithmetic operators, both matrix and non-matrix operands are accepted, but they will instead reduce their return values to booleans:

```python
>>> a = Matrix([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,
... ], nrows=3, ncols=3)
>>> 
>>> b = a.copy()
>>> 
>>> a == b
True
```

For `__eq__()`, the return value is true if element-wise `a == b` is true for all element pairs, otherwise it is false. `__ne__()` is simply the inverse of this.

For the other comparison operators, sub-classes are left to interpret their meaning - in the case of `RealMatrix` and `IntegralMatrix`, it performs a lexicographical comparison:

```python
>>> a = RealMatrix([
...     1, 2, 3,
...     4, 5, 6,
...     7, 8, 9,
... ], nrows=3, ncols=3)
>>> 
>>> b = a + 1  # 1 gets added to each element
>>> 
>>> a < b
True
```

It's convention to also provide a method that does not reduce its result to a boolean:

```python
>>> c = a.eq(b)  # Matrix defines an eq() and ne()
>>> print(c)
|      False      False      False |
|      False      False      False |
|      False      False      False |
(3 × 3)
>>>
>>> d = a.lt(b)  # RealMatrix and IntegralMatrix define an lt(), le(), etc.
>>> print(d)
|       True       True       True |
|       True       True       True |
|       True       True       True |
(3 × 3)
```

This asymmetry between comparison and arithmetic operators is done to give algorithms (like sorting) the ability to compare matrices without the need for reduction to a single boolean result. Forcing the user to reduce a newly-produced matrix instance is also inefficient - as the return value can be deduced early when incrementally unpacking results from an iterator.

There is one operator implemented by all three of the built-in numeric matrix types that go against the conventions explained above - the matrix multiplication operator, `@`. It does exactly what you would expect, given that these are matrix types:

```python
>>> a = IntegralMatrix([
...     1, 2, 3,
...     4, 5, 6,
... ], nrows=2, ncols=3)
>>> 
>>> b = IntegralMatrix([
...     1, 2,
...     3, 4,
...     5, 6,
... ], nrows=3, ncols=2)
>>> 
>>> c = a @ b
>>> print(c)
|         22         28 |
|         49         64 |
(2 × 2)
```

## Past Versions

<details><summary>Version 0.1.0</summary>

The `Matrix` class overloads all of the comparison operators, and most arithmetic operators. All supported operators of either type (except `@`) are simply wrappers of the `flat_map()` method, with a definition that looks vaguely like:

```python
def __operator__(self: Matrix[Any], other: Matrix[Any] | Any) -> Matrix[Any]:
    return self.flat_map(operator, other)
```

Where `operator()` is generally a function that just calls the operator it describes.

As of Python 3.10, there is no "complete" way of type-hinting two objects' interaction with an operator. Because of this, the [`Any`](https://docs.python.org/3/library/typing.html#typing.Any) type is hinted and left up to the user to deduce it for the type checker. See the typing guide for more information.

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

You'll notice that the bitwise operators that weren't mentioned prior, `<<` and `>>`, are not supported. This is done to avoid inconsistency with the other bitwise operators. An element-wise left or right shift can be easily broadcasted via the `flat_map()` method if needed.

The two "function operators", `divmod()` and `abs()`, are not supported as to avoid confusion with their interpretation. Both are often used on elemental types (like a numeric), and as such, the ambiguity of whether these operations get broadcasted or applied against a demotion of the matrix is avoided by leaving them undefined. Like left and right shift, both can be broadcasted through an alternative method.

### Matrix Multiplication

The `@` operator is the stand-out of the group, as it is the only operator that does not have a "traditional" element-wise meaning. As you could probably guess, it performs matrix multiplication. This interpretation has two important consequences to keep note of:
- The right-hand side operand must be a `Matrix` instance. Non-matrix operands will give `NotImplemented`.
- The augmented assignment variant (`@=`) may alter the shape of the left-hand side matrix.

The implementation for this method is a simple generalization of the [naive matrix multiplication algorithm](https://en.wikipedia.org/wiki/Matrix_multiplication_algorithm#Iterative_algorithm). The summation is performed using [`functools.reduce()`](https://docs.python.org/3/library/functools.html#functools.reduce) (with [`operator.add()`](https://docs.python.org/3/library/operator.html#operator.add)), allowing for a wider variety of types to participate.

Parallelism for this method is currently unsupported, though it is in consideration. Users that heavily rely on matrix multiplication should prefer [NumPy](https://numpy.org/).

## Safety

Since most operators rely on `flat_map()`, they inherit the safety measure that is put in place by it:

> ...`ValueError` [is raised] if operand matrices differ in size.

Not shape - **size**. This is done to lessen the amount of re-shaping one would have to do to compose a mapping that is limited to equally-shaped matrices, while being a bit more restrictive than the built-in `map()` or `zip()` functions (which iterate until the shortest of their operands has been exhausted).

One of the largest benefits to this leniency is compatibility between row and column vectors:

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

As well as some other strange mixing of shapes you may not expect to be operable, so long as their sizes match:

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

The resulting shape will always be equivalent to the shape of the left-hand side matrix.

The exception to this rule is, again, the `@` operator. Unlike the others, it does not bend the rules of linear algebra, and instead checks for equal inner dimensions:

```python
>>> c = a @ b
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "C:\Home\matrices-py\matrices\__init__.py", line 734, in __matmul__
    raise ValueError("matrices must have equal inner dimensions")        
ValueError: matrices must have equal inner dimensions
```

That is, for the matrix product $C = AB$, matrix $A$ must have a number of columns equal to the number of rows of $B$.

$$ C_{(m \times p)} = A_{(m \times n)} B_{(n \times p)} $$

The product is a matrix whose shape is equal $A$'s number of rows, followed by $B$'s number of columns.

</details>