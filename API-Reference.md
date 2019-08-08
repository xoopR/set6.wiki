**NOTE:** This package is very much in development. The entire API is considered experimental. The list below reflects the **current state** of the package not the future **desired state**. 

# Classes and Methods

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

## Set

### Public Methods
* length() - Length of set (count of elements)
* elements() - Getter `.elements`
* isEmpty() - `TRUE` iff `length == 0`
* liesInSetInterval(x, all = FALSE, bound = NULL) - Tests if `x` is an element in `self`
* equals(x) - Tests if sets `self` and `x` mathematically equal (`==.Set`)
* strprint(n = 2) - String representation of elements in set, `n` determines when to truncate
* powerSet() - Returns the power set of `self`
* isSubset(x, proper = FALSE) - Tests if `x` is a subset (`<=.Set`) of `x`, tests if proper set if `proper == TRUE` (`<.Set`).
* intersection(x) - Returns intersection of `x` and `self`

### Private Variables
* .class - "integer"
* .type - "{}"
* .elements - Elements in the set

### S3 Generics and Methods
* as.Set - `as.Set.list`, `as.Set.matrix`