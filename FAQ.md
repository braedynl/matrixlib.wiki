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

Many of the mixins from `MutableSequence` don't make much sense in a strict, non-irregular context. Suppose `Matrix` had an `append()` method, for example. For a typical one-dimensional sequence, the method should take a single value, attach it to the end, and increase the length by 1 - easy enough. But, if we appended a single value to, say, a $3 \times 3$ matrix, then it becomes irregular (or sometimes called "jagged"). Many of the other mixins tell a similar story.

Handling irregular shapes was an initial design consideration for the API, but it ultimately introduces too much complexity for functionality that not many will use.

## What about arrays of higher dimensionality? (e.g., Tensors?)

If you require higher-dimensional shapes, then [NumPy](https://numpy.org/) is almost certainly going to be what you'll want to use. `Matrix` is strictly one/two-dimensional so that it doesn't need to handle the extra overhead associated with variable dimensionality.

Higher-dimensional shapes can be "simulated" by creating a matrix that contains other matrices or sequences, though you'll find that using the API becomes (deliberately) difficult, since there are methods that use the presence of a matrix or sequence type as a delimiter for certain behaviors.