# Bringing implicit arguments into scope.
Based on the [tutorial](http://docs.idris-lang.org/en/latest/reference/misc.html?highlight=implicit#pattern-matching-on-implicit-arguments).

For example,

    foo : {n : Nat} -> Nat
    foo {n = n} = n

is the same as

    foo : {n : Nat} -> Nat
    foo {n = m} = m

So, somewhat surprisingly, the equation sign is 'reversed', `m` is assigned/bound the value of `n`. 

