
The following commands must be overriden to provide features.


# Canonical space


`coefficients(cfs::Vector,fromspace::FunctionSpace,tospace::FunctionSpace)`

converts coefficients in `fromspace` to coefficients in `tospace`.  If not overriden, defaults to using `Conversion` operators (see below).

`canonicalspace(space::FunctionSpace)`

returns a space that is used as a default to implement missing functionality, e.g., evaluation.  Implement a Conversion operator or override `coefficients` to support this.



# Construction

`points(space::FunctionSpace,n::Integer)`

Return a grid.  Defaults to `points(domain(space),n)`

`transform(space::FunctionSpace,values::Vector)`

Transform values on the grid to coefficients. Defaults to `coefficients(transform(canonicalspace(space),values),canonicalspace(space),space)`


`itransform(space::FunctionSpace,coefficients::Vector)`

Transform coefficients back to values.  Defaults to using `canonicalspace` as in `transform`

# Evaluation

evaluate(::FunctionSpace,coefficients::Vector,x::Number)

Evaluates the expansion at a point x.  There are no requirements for the default behaviour of x not in the domain.  For example, Chebyshev will give the analytic continuation while Piecewise will return Nothing.  Defaults to converting to `canonicalspace` and evaluating.


# Conversion

`spacescompatible`

Specifies equality of spaces while supporting `AnyDomain`

`Base.ones`

Return the `Fun` that represents the function one



# Calculus

integrate




The following commands are standard but optional overrides


domain

    The default is to assume the space has .domain