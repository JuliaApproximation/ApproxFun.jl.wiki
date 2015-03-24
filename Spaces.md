
The following commands must be overriden to provide features.


# Canonical space

`canonicalspace(space::FunctionSpace)`

returns a space that is used as a default to implement missing functionality, e.g., evaluation.  Implement a Conversion operator or override `coefficients` to support this

# Construction

`points(space::FunctionSpace,n::Integer)`

Return a grid.  Defaults to `points(domain(space),n)`

transform(space::FunctionSpace,values::Vector)

Transform values on the grid to coefficients. Defaults to 

`transform(

# Plotting

itransform(space::FunctionSpace,coefficients::Vector)

Transform coefficients back to values.  Should satisfy that

    transform(space,itransform(space,vals))==vals

# Evaluation:

evaluate(::FunctionSpace,coefficients::Vector,x::Number)

Evaluates the expansion at a point x.  There are no requirements for the default behaviour of x not in the domain.  For example, Chebyshev will give the analytic continuation while Piecewise will return Nothing.


# Conversion

spacescompatible
canonicalspace 
Base.ones
spaceconversion



# Calculus

integrate




The following commands are standard but optional overrides


domain

    The default is to assume the space has .domain