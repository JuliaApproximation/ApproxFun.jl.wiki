Right now there are several types for representing a canonical domain.   The standard type is `Fun{S,T}` where `S` is a `FunctionSpace{T,d}` with `d` bigger than 2.  Other special types are

`LowRankFun`

represents as a sum of outer products of 1D `Fun`s

`ProductFun`

represents as a vector of 1D `Fun`s whose entries correspond to coefficients in another space