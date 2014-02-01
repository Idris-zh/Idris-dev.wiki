This page lists all of Idris' language features, with (eventually) brief notes as to what they do.

## Core language features

* Full-spectrum dependent types
* Lambda, Pi (forall), Let bindings
* Pattern matching definitions
* `where` clauses
* "magic with"
* Implicit arguments (in top level types)
  + "Bound" implicit arguments `{n : Nat} -> {a : Type} -> Vect n a`
  + "Unbound" implicit arguments --- `Vect n a` is equivalent to the above in a type, `n` and `a` are implicitly bound. This applies to names beginning with a lower case letter in an argument position.
* 'Tactic' implicit arguments, which are solved by running a tactic script or giving a default argument, rather than by unification.
* Unit type `()`, empty type `_|_`
* Tuples (desugaring to nested pairs)
* Dependent pair syntax `(x : T ** P x)` (there exists an `x` of type `T` such that `P x`)
* Inline `case` expressions
* Heterogeneous equality
* `do` notation
* Idiom brackets
* Type classes, suppoting default methods and dependencies between methods
* `rewrite` prf `in` expr
* Metavariables
* Inline proof/tactic scripts
* Implicit coercion
* `codata`
* `syntax` rules for defining pattern and term syntactic sugar

### Namespaces and type-directed disambiguation

Names can be defined in separate namespaces, and disambiguated by type. An expression `with Name expr` will privilege the namespace `Name` in the expression `expr`. For example:

    Idris> with List [[1,2],[3,4],[5,6]]
    [[1, 2], [3, 4], [5, 6]] : List (List Integer)
    
    Idris> with Vect [[1,2],[3,4],[5,6]]
    [[1, 2], [3, 4], [5, 6]] : Vect 3 (Vect 2 Integer)
    
    Idris> [[1,2],[3,4],[5,6]]
    Can't disambiguate name: Prelude.List.::, Prelude.Stream.::, Prelude.Vect.:: 

### Alternatives

`(| option1, option2, option3, ... |)` type checks each of the options in turn until one of them works. This can be used to give simple automated proofs, e.g. for trying some constructors of proofs:

    syntax Trivial = (| oh, refl |)

## Tactics

## Advanced features

### 'match' application

`ty <== name` applies the function `name` in such a way that it has the type `ty`, by matching `ty` against the function's type. This can be used in proofs, for example:
       
    plus_comm : (n : Nat) -> (m : Nat) -> (n + m = m + n)
    -- Base case
    (Z + m = m + Z) <== plus_comm =
        rewrite ((m + Z = m) <== plusZeroRightNeutral) ==>
                (Z + m = m) in refl
     
    -- Step case
    (S k + m = m + S k) <== plus_comm =
        rewrite ((k + m = m + k) <== plus_comm) in
        rewrite ((S (m + k) = m + S k) <== plusSuccRightSucc) in
            refl    

### DSL notation

### Reflection

Including `%reflection` functions and `quoteGoal x by fn in t`, which applies `fn` to the expected type of the current expression, and puts the result in `x` which is in scope when elaborating `t`.

### Type providers

## Experimental features

* Error message reflection
* Eliminators
* Label types `'name`

## Debugging features

* `%logging n` 
* `%unifyLog`