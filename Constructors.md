This page details the basics of a `Fun`, and how it is constructed from a `Function`.  A `Fun` is a data type that contains two field: `coefficients` and `space`.  `coefficients` is a `Vector` that gives the coefficients in a basis, specified by `space`, which is a subtype of `Space`, see [[Spaces]].  


## Convenience constructors

The default space is `Chebyshev`, which can represent non-periodic functions on intervals.  
