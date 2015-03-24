
# Functionals

# Banded Operators

Add new BandedOperators 

`immutable MyBandedOperator{T} <: BandedOperator{T}
...
end`



`bandinds(op::MyBandedOperator)`

Override to return a tuple with the left and right bandwidths.  

`addentries!(op::MyBandedOperator,A,rows::Range)`

Override to add the entries for the `rows` of `op` to the matrix data structure `A` (which may be a `BandedMatrix` or other `Matrix`-like data structure.)  