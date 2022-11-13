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
|    False     True    False |
|    False    False    False |
|     True     True     True |
(3 × 3)
```

A non-matrix object is interpreted as being equivalent to a matrix of the same shape, but filled solely by the object:

```python
>>> d = a & 1
>>> print(d)
|    False     True    False |
|    False     True    False |
|     True     True     True |
(3 × 3)
>>>
>>> d = a & Matrix.fill(1, *a.shape)  # Equivalent, but slower and costs more memory
>>> print(d)
|    False     True    False |
|    False     True    False |
|     True     True     True |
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
|    False    False    False |
|    False    False    False |
|    False    False    False |
(3 × 3)
>>>
>>> d = a.lt(b)  # RealMatrix and IntegralMatrix define an lt(), le(), etc.
>>> print(d)
|     True     True     True |
|     True     True     True |
|     True     True     True |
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
|       22       28 |
|       49       64 |
(2 × 2)
```
