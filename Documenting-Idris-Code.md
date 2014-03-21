Here we document how `Idris` code can be documented.

## Standard Comments 

`Idris` has inherited standard Haskell style comments of the form `--` and `{--}`.
These can be used to comment out lines of code or provide simple documentation of Idris code.

## Inline Documentation
`Idris` also supports a comprehensive and rich inline syntax for `Idris` code to be generated.
This syntax also allows for named parameters and variables within type signatures to be individually annotated using a syntax similar to that of Javadoc parameter annotations.

Documentation will now always come before the thing being documented.
Never after.
Inline documentation applies to either top-level declarations or to constructors. Any arguments that are documented get their documentation by being referred to by name.

The syntax for such inline documentation is three pipe symbols `|||`.
Annotations are the same as with Javadoc annotations, that is for the named parameter `(n:Type)`, the corresponding annotation is `||| @ n Some description` that is placed before the declaration.

These inline comments also allow for markdown syntax to be used to provide richer styled documentation.

A comprehensive set of examples is given below.
```
module Docs

||| Add some numbers
||| More docs
||| @ n is the recursive param
||| @ m is not
add : (n, m : Nat) -> Nat
add Z     m = m
add (S n) m = S (add n m)


||| Append some vectors
||| @ a the contents of the vectors
||| @ xs the first vector (recursive param)
||| @ ys the second vector (not analyzed)
appendV : (xs : Vect n a) -> (ys : Vect m a) -> Vect (add n m) a
appendV []      ys = ys
appendV (x::xs) ys = x :: appendV xs ys

||| Here's a simple datatype
data Ty =
  ||| Unit
  UNIT |
  ||| Functions
  ARR Ty Ty

||| Points to a place in a typing context
data Elem : Vect n Ty -> Ty -> Type where
  Here : {ts : Vect n Ty} -> Elem (t::ts) t
  There : {ts : Vect n Ty} -> Elem ts t -> Elem (t'::ts) t

||| A more interesting datatype
||| @ n the number of free variables
||| @ ctxt a typing context for the free variables
||| @ ty the type of the term
data Term : (ctxt : Vect n Ty) -> (ty : Ty) -> Type where

  ||| The consructor of the unit type
  ||| More comment
  ||| @ ctxt the typing context
  UnitCon : {ctxt : Vect n Ty} -> Term ctxt UNIT

  ||| Function application
  ||| @ f the function to apply
  ||| @ x the argument
  App : {ctxt : Vect n Ty} -> (f : Term ctxt (ARR t1 t2)) -> (x : Term
ctxt t1) -> Term ctxt t2

  ||| Lambda
  ||| @ body the function body
  Lam : {ctxt : Vect n Ty} -> (body : Term (t1::ctxt) t2) -> Term ctxt
(ARR t1 t2)

  ||| Variables
  ||| @ i de Bruijn index
  Var : {ctxt : Vect n Ty} -> (i : Elem ctxt t) -> Term ctxt t

||| A computation that may someday finish
codata Partial : Type -> Type where

  ||| A finished computation
  ||| @ value the result
  Now : (value : a) -> Partial a

  ||| A not-yet-finished computation
  ||| @ rest the remaining work
  Later : (rest : Partial a) -> Partial a

||| We can document records just like normal data
record Yummy : Type where

  ||| Make a yummy
  ||| @ food what to eat
  MkYummy : (food : String) -> Yummy
```