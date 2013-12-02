## Motivation

### We need erasure

Consider the usual, `Nat`-indexed binary numbers:
```haskell
data Bin : Nat -> Type where
  N : Bin 0
  O : {n : Nat} -> Bin n -> Bin (0 + 2*n)
  I : {n : Nat} -> Bin n -> Bin (1 + 2*n)
```
These are supposed to be (at least asymptotically) fast and memory-efficient because their size is logarithmic compared to the numbers they represent.

Unfortunately this is not the case. The problem is that these binary numbers still carry the _unary_ indices with them, performing arithmetic on the indices whenever arithmetic is done on the binary numbers themselves. Hence the real representation of the number 15 looks like this:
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
The used memory is actually _linear_, not logarithmic and therefore we cannot get below O(n) with time complexities.

One could argue that Idris in fact compiles `Nat`s via GMP but that's a moot point for two reasons:
* First, whenever we try to index our datastructures with anything else than `Nat`s, the compiler is not going to come to the rescue.
* Second, even with `Nat`s, the GMP integers are _still_ there and they slow the runtime down.

This ought not be the case since the `Nat`s are never used at runtime and they are only there for typechecking purposes. Hence we should get rid of them and get runtime code similar to what a Haskell programmer would write.

## Erasure in dependently typed languages

There are several approaches to erasure: automatic erasure (Idris), the `Prop` universe (Coq), irrelevant types (Agda).

### Erasure cannot be fully automatic (Idris)

I'm not going to discuss what Idris can erase (I can elaborate for documentational purposes if required) but let me instead use an example to show that the fully automatic erasure is troublesome.

Consider the type of U-lists:
```haskell
data U : List a -> Type where
  nil : U []
  one : (z : a) -> U [z]
  two : {xs : List a} -> (x : a) -> (u : U xs) -> (y : a) -> U (x :: xs ++ [y])
```
For better intuition, the shape of the U-list representing `[x₀,x₁,x₂,z,y₂,y₁,y₀]` looks like this:
```text
  x₀   y₀    (two)
  x₁   y₁    (two)
  x₂   y₂    (two)
     z       (one)
```
Let's look at the constructor `two`. The main statement is that while `x` can be erased because it's forced and `xs` can be erased because it can be reconstructed from `u`, we cannot erase _both_. The reason is that the function that reconstructs `xs` from `u` necessarily needs all the `x`-es all the way down to do its job. However, these `x`-es cannot be forced because it's the _index_ that we're trying to calculate now.

Hence, the compiler would have to choose between erasing `x` or `xs` and while some criteria could be invented (like expected size of the term), I argue that it is not a good idea, especially when the choice
* has a significant performance impact;
* would be made silently behind the scenes;
* on _very_ subtle grounds (do _you_ see readily what's going on from the code?).

### Prop is cumbersome (Coq)

The core idea of having `Prop` is having a universe of types of values that are computationally irrelevant and cannot affect what happens at runtime. The typechecker just checks that values from `Type` don't depend on values from `Prop` and code extraction simply erases everything that belongs to `Prop`. This sounds exactly like what we need to do.

However, the realisation of this idea as a separate universe brings various issues.
* The duality pervades the language; there are separate induction principles for `Prop` and `Type`, there are separate sigma-types for `Prop` and `Type` etc., which is — I believe — what Edwin wants to avoid in a practical programming language.
* Having a `Prop` still does not resolve all problems because vectors are still indexed with `Nat` from `Type`[<a href="http://coq.inria.fr/library/Coq.Vectors.VectorDef.html">1</a>] and thus these numbers are still present at runtime. I'm unsure whether a `Prop` version of `Nat` could be defined, but in Coq, it apparrently isn't. Anyway, having two `Nat` types is something we probably want to avoid.

_Note_. Vanilla Coq does not have proof irrelevance (i.e. equality of any two proofs of the same proposition in `Prop`) but this can be postulated as an axiom.

### Irrelevant types are too much (Agda)

Type irrelevance is cousin to _type squashing_, i.e. asserting that any two inhabitants of a type are equal. Because of that, these values cannot affect the runtime and they can be erased.

(I'm not completely sure how _exactly_ different irrelevant types are from type squashing/truncation as we know it from HoTT, but I believe that's a good approximation, at least for our purposes. The Agda manual does not discuss these issues.[<a href="http://wiki.portal.chalmers.se/agda/pmwiki.php?n=ReferenceManual.Irrelevance">2</a>])

One difference to `Prop` is that a data type is not intrinsically relevant or irrelevant; _any_ type can be made irrelevant whenever convenient, which lifts the burden of the `Prop`/`Type` duality. In the following example, dots mark irrelevant arguments:
```haskell
data Bin : .(Nat) -> Set where
  N : Bin 0
  O : .{n : Nat} -> Bin n -> Bin (0 + 2*n)
  I : .{n : Nat} -> Bin n -> Bin (1 + 2*n)
```
In the above example, the `Nat`s can be erased.

Also, values of irrelevant types are automatically considered equal, which is useful when packing proofs in records. In Coq, one must either postulate proof irrelevance or not include proofs in records being compared for equality.

However, irrelevant types are not suitable for our purposes, either. We don't really want irrelevance, we want _erasure_. Irrelevance is too strong and it reduces the informational content of the type to mere existence already at the typechecking stage. For example, to get the indices erased from `Bin`, one would try to index them with the irrelevant `.Nat`. However, this also destroys the ability to reason with the exact values of these indices and expressing statements about them, as shown in the following snippet:
```haskell
data ireq {A : Set} .(x : A) : .A -> Set where
  irefl : ireq x x

-- every two irrelevant x, y are equal
squash : {A : Set} .(x y : A) -> ireq x y
squash x y = irefl
```

### Other considerations

We would like to avoid changing the typechecker or the core type theory of Idris.

## The proposal: erasure annotations

(-- the page is being written, I'm just saving the intermediate work in case my computer crashes or something bad happens --)