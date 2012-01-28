Based on conversations from the #idris IRC channel.

**Where is the official FAQ?**

* http://idris-lang.org/documentation/faq

**Where are records?**

* (2012-01-27) The 'record' keyword is just like the 'data' keyword except that you can only have one constructor, and you need to annotate the binders with names to get projection functions.

For example,

    record Foo : Nat -> Set where
         MkFoo : (name : String) ->
                 (things : Vect a n) ->
                 Foo n

Now it is possible to instantiate a `Foo` record with `MkFoo someString someVect` and project the contents with `name` and `thing`.

* (2012-01-27) Records can be updated with the syntax `record { field = val } x`. 

For example,

    record Person : Set where
        MkPerson : (name : String) -> (age : Int) -> Person

    newName : Person -> String -> Person 
    newName p n = record { name = n } p

Update syntax is first class, so `record { name = n }` is itself a function. Updates can change the type of fields, provided that they do not change the type of the record or update the values of other fields (except if those fields are implicit).

* Field names live in their own sub-namespace. So in the above example, `name` and `age` live in the `Person` namespace.

    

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

