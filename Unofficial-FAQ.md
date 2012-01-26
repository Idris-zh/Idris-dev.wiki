Based on conversations from the #idris IRC channel.

**Where is the official FAQ?**

* http://idris-lang.org/documentation/faq

**Where are records?**

* (2012-01-26) not yet implemented

**Empty data declarations don't work?**

For example,

    data Void : Set where

* (2012-01-26) Use {}-blocks for now

For example,

    data Void : Set where {
    }

* (2012-01-26) There is an empty type, `_|_`, and an eliminator `FalseElim`.

**Where is Agda's () pattern and what is `impossible`?**

* (2012-01-26) `impossible` can be used to make sure that a clause does not get type checked

For example, assuming the above `Void` declaration,

    foo : Void -> Unit
    foo impossible

**Can't propositional arguments be made implicit?**

For example, `isCons l = True` in the following,

    head : (l : List a) -> (isCons l = True) -> a
    head (x::xs) p = x

* (2012-01-26) Maybe in the future we can have a trivial tactic that fills in such things.

* (later 2012-01-26) The future is here.

The following should work:

    head : (xs : List a) -> {auto p : isCons xs = True} -> a
    head (x :: xs) = x

**Why are there both Haskell-style and GADT/Agda-style `data` declarations? Doesn't the latter subsume the former?**

* Sometimes Haskell-style is less verbose. 

