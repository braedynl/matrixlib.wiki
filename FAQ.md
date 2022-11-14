## Why?

This project began as a library for myself and some friends while I was at university. I had been using NumPy for a lot of small side projects, but often found myself disliking how NumPy integrated with the rest of those projects, and with the rest of the Python language, in general. Thinking about data types, utilizing NumPy functions combined with the built-in ones, having to convert back and forth between these systems - it all didn't feel right.

This library attempts to solve this issue by providing a set of vectorized collections that embrace the language's built-ins and standard library. Its code is written entirely in Python, meaning that anyone can read through the implementations without having to learn the CPython parallels - but, obviously, the runtime can take a significant hit.

## The documentation talks about vectors a lot, but where are the vectors?

This library and its documentation thinks of vectors as simply being a special kind of matrix. A "row vector" is a matrix of shape $1 \times N$ , and a "column vector" is a matrix of shape $M \times 1$ .

You'll find that the shape, $1 \times N$ , is a commonly used fallback or requirement for some methods due to the internal [row-major ordering](https://en.wikipedia.org/wiki/Row-_and_column-major_order) of elements in the `Matrix` type. If this had been column-major order, then you'd see shapes of $M \times 1$ used a lot, instead.

## How do you make a vector?

The `Matrix` constructor will interpret its iterable as a row vector when `nrows` and `ncols` are unspecified or `None`:

```python
>>> a = Matrix([1, 2, 3])
>>> print(a)
|        1        2        3 |
(1 × 3)
```

If the iterable is also unspecified or `None`, it still creates a row vector - one whose `ncols` dimension is 0:

```python
>>> a = Matrix()
>>> print(a)
Empty matrix (1 × 0)
```

There are a variety of ways to create a column vector. The method that I generally prefer is to combine the default constructor with the `transpose()` method:

```python
>>> b = Matrix([1, 2, 3]).transpose()
>>> print(b)
|        1 |
|        2 |
|        3 |
(3 × 1)
```

Under the hood, this transposition is performed in $O(1)$ time, since row and column vectors have an identical representation in memory (they only differ by shape).

The constructor can also be used to make a column vector through dimension inference, or by explicitly specifying all dimensions:

```python
>>> b = Matrix([1, 2, 3], ncols=1)  # nrows is inferred to be 3
>>> print(b)
|        1 |
|        2 |
|        3 |
(3 × 1)
>>>
>>> b = Matrix([1, 2, 3], nrows=3, ncols=1)  # Equivalent
>>> print(b)
|        1 |
|        2 |
|        3 |
(3 × 1)
```

Note that omitting constructor arguments is a feature exclusive to versions 0.2.0 or later.

The `Matrix.infer()` class method (or, the `matrix()` function in versions prior to 0.2.0) can also be used for NumPy-like construction syntax, though using the default constructor is faster and arguably clearer:

```python
>>> a = Matrix.infer([[1, 2, 3]])
>>> print(a)
|        1        2        3 |
(1 × 3)
>>>
>>> b = Matrix.infer([
...     [1], 
...     [2],
...     [3],
... ])
>>> print(b)
|        1 |
|        2 |
|        3 |
(3 × 1)
```

## Why does `Matrix` return copies rather than views in `__getitem__()`?

Views were a large consideration during development - in fact, it *was* actually what `Matrix` returned for a time, but the idea was ultimately scrapped.

Trouble with views arise when considering how indexing should work. A viewing class instance must take each incoming index, and calculate where that index would be relative to the target class instance (i.e., the instance that is being viewed). The overhead of this calculation can be significant in pure Python, especially when `__getitem__()` is expected to also deduce the type of the index (either a `slice`, `int` or `tuple`). This also impacts iteration - while you could create a fast path for `__iter__()` that doesn't rely on `__getitem__()`, you're still required to calculate the relative indices into the target instance, and there's no point in extracting a row or column if it were not going to be operated on.

NumPy arrays have the benefit of being written almost entirely in C - meaning that calculating a relative index is pretty much nothing. Since this library is attempting to keep everything in Python, it's often more time-efficient to shallow copy items into a new matrix so that `list.__iter__()` can take over for C-speed iteration through the copy.

In most circumstances, slices through a matrix are likely to be used in the context of a loop. The most common of which would be to obtain each row or column. This is the motive behind `slices()`:

```python
for i, row in enumerate(m.slices()):
    m[i, :] = f(row)  # Some row-wise operation
```

Assuming `f()` doesn't keep strong references to its inputs (preventing the rows from being garbage-collected), there is only the memory cost of a single row by the end of this snippet - memory cost being the primary reason why you would want a viewing system in the first place.

This is the presumed common case, and the long-winded reason why matrices return copies as opposed to views. If memory is a concern, use [NumPy](https://numpy.org/doc/stable/index.html) (or a different language altogether - Python isn't very "compact").

## Why doesn't `Matrix` inherit from `MutableSequence`?

Many of the mixins from `MutableSequence` don't make much sense in a strict, non-irregular context. Take the `append()` method as an example. For a typical, one-dimensional sequence of length 3, the method takes a value, attaches it to the end, and increases the length by 1 for a new length of 4. For a matrix of shape 3 by 3, the method takes a value, attaches it to the end... but what is the new shape? Some APIs, like [TensorFlow](https://www.tensorflow.org/guide/tensor#ragged_tensors), partially complete it to say that the new shape is 3 by `None`, but I have not seen many instances where this is useful and couldn't also be done in a non-irregular context by padding the sequence with some null value.

Anyhow, it was an initial design consideration for the API, but it ultimately introduces too much complexity for functionality that I don't think many will use.

## How can I make a sequence of higher dimensionality (e.g., a tensor)?

Higher-dimensional shapes can be "simulated" by creating a matrix that contains other matrices, however, this is not well supported.

If you require higher-dimensional shapes, then [NumPy](https://numpy.org/) should be your choice of tooling. `Matrix` is strictly one/two-dimensional so that it doesn't need to handle the extra overhead associated with variable dimensionality.
