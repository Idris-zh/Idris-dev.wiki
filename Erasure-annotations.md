### Motivation

Consider the usual, `Nat`-indexed binary numbers:
```haskell
data Bin : Nat -> Type where
  N : Bin 0
  O : {n : Nat} -> Bin n -> Bin (0 + 2*n)
  I : {n : Nat} -> Bin n -> Bin (1 + 2*n)
```
These are supposed to be (at least asymptotically) fast and memory-efficient because their size is logarithmic compared to the numbers they represent. Right?

Unfortunately not. The problem is that these binary numbers still carry the _unary_ indices with them, performing arithmetic on the indices whenever arithmetic is done on the binary numbers themselves. Hence the real representation of the number 15 looks like this:
```
I -> I -> I -> I -> N
S    S    S    Z
S    S    Z    
S    S    
S    Z
S    
S
S
Z
```
There goes the logarithmic complexity.

One could argue that Idris in fact compiles `Nat`s via GMP but that's a moot point for two reasons:
* First, whenever we try to index our datastructures with anything else than `Nat`s, the compiler is not going to come to the rescue.
* Second, even with `Nat`s, the GMP integers are _still_ there and they slow the runtime down.

This ought not be the case since the `Nat`s are never used at runtime and they are only there for typechecking purposes. Hence we should get rid of them.

### Erasure in other languages

There are two well-known approaches to erasure: the `Prop` universe and irrelevant types. Both extend the type theory of a language in different ways.

#### Prop (Coq)

The core idea of having `Prop` is having a universe of types of values that are computationally irrelevant and cannot affect what happens at runtime. The typechecker simply checks that values from `Type` don't depend on values from `Prop`. Hence, code extraction simply erases everything that belongs to `Prop`. This sounds exactly like what we need to do.

However, the realisation of this idea as a separate universe brings various issues.
* The duality pervades the language; there are separate induction principles for `Prop` and `Type`, there are separate sigma-types for `Prop` and `Type` etc., which is — I believe — what Edwin wants to avoid in a practical programming language.
* Having a Prop still does not resolve all problems because vectors are still indexed with `Nat`s from `Type`[<a href="http://coq.inria.fr/library/Coq.Vectors.VectorDef.html">1</a>] and thus these numbers are still present at runtime. I'm unsure whether a `Prop` version of `Nat` could be defined, but in Coq, it apparrently isn't.

NB. `Prop` in Coq does not have proof irrelevance (i.e. equality of any two proofs of the same proposition).

#### Irrelevant types (Agda)

The core idea of irrelevant types is "type squashing", i.e. asserting that any two inhabitants of an irrelevant type are equal. (I may be lying; I'm not completely sure whether/how exactly different irrelevant types are from squashing as we know it from the HoTT, but I believe that's a good approximation.) Hence these values cannot affect the runtime and they can be erased.

The difference to `Prop` is that a data type is not intrinsically relevant or irrelevant; _any_ type can be made irrelevant whenever convenient, as shown in the following example (dots mark irrelevant arguments):
```haskell
data Bin : .(Nat) -> Set where
  N : Bin 0
  O : .{n : Nat} -> Bin n -> Bin (0 + 2*n)
  I : .{n : Nat} -> Bin n -> Bin (1 + 2*n)
```
In the above example, the `Nat`s can be erased.

Also, values of the same irrelevant type are automatically considered equal, both when standalone or as members of a record, which is useful when packing proofs in records. In Coq, one must either postulate proof irrelevance or not include proofs in records being compared for equality.

Unfortunately, there are issues with irrelevant types, too. We don't really want irrelevance, we want _erasure_. Irrelevance is too strong and it reduces the informational content of the type to mere existence already at the typechecking stage. For example, to get the indices erased from `Bin`s, one would try to index them with irrelevant `.Nat`s. However, this also makes all such indices equal to each other, effectively destroying the ability to reason with the exact values of these indices and expressing statements about them. Irrelevant values cannot be pattern-matched.

(-- the page is being written, I'm just saving the intermediate work in case my computer crashes or something bad happens --)