There is one matrix class exposed at the top-level module that all other matrices derive from: `Matrix`.

This matrix class is implemented in a way that may be strange to those who are used to thinking of matrices as two-dimensional arrays. The NumPy `ndarray`, despite its name, is internally represented as a contiguous, one-dimensional memory block, where it "fakes" the effect of being N-dimensional by slicing the appropriate segments during iteration, and returning the first dimension for calls to `__len__()`.

`Matrix`, too, uses a contiguous, one-dimensional memory block, but instead commits to the idea of matrices being a one-dimensional container by default:

```python
>>> from matrices import Matrix
>>>
>>> a = Matrix([
...     1, 2, 3,
...     4, 5, 6,
... ], nrows=2, ncols=3)
>>>
>>> for x in a:
...     print(x)
... 
1   
2   
3   
4   
5   
6
```

This has many interesting consequences. For one, this enables all functions that accept a type of `Iterable[T]` (or `Sequence[T]`) to perform an element-wise operation across a matrix instance:

```python
>>> sum(a)
21
```

Meaning, we get to "inherit" a lot of functionality from the standard library that expect element types at the shallowest depth, such as tools from `statistics`.

Due to matrices' interoperability with many of the standard library tools, a sub-module for mathematical/statistical functions does not exist, and one will likely never be created, as the `math` and `statistics` modules cover for their absence. There, of course, may be some functions you will want to broadcast across rows or columns, for which we'll discuss in another section.

The following guide does not have an explicit ordering. Most pages can be read individually, while subtly nudging you to read the guide on rules (which is a brief one - probably the one to read first if you're looking for order).

## Past Versions

<details><summary>Version 0.1.0</summary>

There is just one matrix class implemented within the top-level module: `Matrix`.

This matrix class is implemented in a way that may be strange to those who are used to thinking of matrices as two-dimensional arrays. The NumPy `ndarray`, despite its name, is internally represented as a contiguous, one-dimensional memory block, where it "fakes" the effect of being N-dimensional by slicing the appropriate segments during iteration, and returning the first dimension for calls to `__len__()`.

`Matrix`, too, uses a contiguous, one-dimensional memory block, but instead commits to the idea of matrices being a one-dimensional container by default:

```python
>>> from matrices import Matrix
>>>
>>> m = Matrix([
...     1, 2, 3,
...     4, 5, 6,
... ], nrows=2, ncols=3)
>>>
>>> for x in m:
...     print(x)
... 
1   
2   
3   
4   
5   
6
```

This has many interesting consequences. For one, this enables all functions that accept a type of `Iterable[T]` (or `Sequence[T]`) to perform an element-wise operation across a matrix instance:

```python
>>> sum(m)
21
```

Meaning, we get to "inherit" a lot of functionality from the standard library that expect element types at the shallowest depth, such as tools from `statistics`.

Due to matrices' interoperability with many of the standard library tools, a sub-module for mathematical/statistical functions does not exist, and one will likely never be created, as the `math` and `statistics` modules cover for their absence. There, of course, may be some functions you will want to broadcast across rows or columns, for which the API supplies some convenience methods to get such tasks done.

The following guide does not have an explicit ordering. Most pages can be read individually, while subtly nudging you to read the guide on rules (which is a brief one - probably the one to read first if you're looking for order).

</details>