## Why doesn't `Matrix` inherit from `MutableSequence`?

Many of the mixins from `MutableSequence` don't make much sense in a strict, non-irregular context. Suppose `Matrix` had an `append()` method, for example. For a typical one-dimensional sequence, the method should take a single value, attach it to the end, and increase the length by 1 - easy enough. But, if we appended a single value to, say, a $3 \times 3$ matrix, then it becomes irregular (or sometimes called "jagged"). Many of the other mixins tell a similar story.

Handling irregular shapes was an initial design consideration for the API, but it ultimately introduces too much complexity for functionality that not many will use.

## What about arrays of higher dimensionality? (e.g., Tensors?)

If you require higher-dimensional shapes, then [NumPy](https://numpy.org/) is almost certainly going to be what you'll want to use. `Matrix` is strictly one/two-dimensional so that it doesn't need to handle the extra overhead associated with variable dimensionality.

Higher-dimensional shapes can be "simulated" by creating a matrix that contains other matrices or sequences, though you'll find that using the API becomes (deliberately) difficult, since there are methods that use the presence of a matrix or sequence type as a delimiter for certain behaviors.