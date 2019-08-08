## SetInterval

### Public Methods
* type() - Getter .type
* dimension() - Getter .dimension
* max() - Returns .upper if type `(]` or `[]`. Otherwise .upper - 1.1e-15
* min() - Returns .lower if type `[)` or `[]`. Otherwise .lower + 1.1e-15
* sup() - Getter .lower
* inf() - Getter .upper
* print() - Prints strprint
* strprint() - String representation of set (usually getter .setSymbol)
* class() - Getter .class 
* liesInSetInterval(x, all = FALSE, bound = FALSE) - Tests if `x` lies within the setInterval, i.e. if within bounds and same class. If `all` returns `TRUE` iff all `x` TRUE. If `!all` returns a vector of logicals corresponding to each `x`
* isEmpty() - Is the setInterval empty?
* equals(x) - Tests if `x` is mathematically equal to `self`

### Private Variables
* .lower - Lower bound
* .upper - Upper bound
* .type - One of `[], [), (), (]`
* .class - One of `numeric, integer`
* .dimension - Dimension
* .setSymbol - ASCII representation
