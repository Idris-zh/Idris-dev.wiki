This work stems from this [feature proposal](https://github.com/idris-lang/Idris-dev/wiki/Egg-%232%3A-Erasure-annotations) (obsoleted by this page). Beware that the information in the proposal is out of date — and sometimes even in direct contradiction with the eventual implementation.

### Motivation

Traditional dependently typed languages (Agda, Coq) are good at erasing *proofs* (either via irrelevance or an extra universe).
```Haskell
half : (n : Nat) -> Even n -> Nat
half Z EZ = Z
half (S (S n)) (ES pf) = S (half n pf)
```
For example, in the above snippet, the second argument is a proof, which is used only to convince the compiler that the function is total. This proof is never inspected at runtime and thus can be erased. In this case, the mere existence of the proof is sufficient and we can use irrelevance-related methods to achieve erasure.

However, sometimes we want to erase *indices* and this is where the traditional approaches stop being useful, mainly for reasons described in the [original proposal](https://github.com/idris-lang/Idris-dev/wiki/Egg-%232%3A-Erasure-annotations#prop-is-cumbersome-coq).
```Haskell
uninterleave : {n : Nat} -> Vect (n * 2) a -> (Vect n a, Vect n a)
uninterleave [] = ([] , [])
uninterleave (x :: y :: rest) with (unzipPairs rest)
  | (xs, ys) = (x :: xs, y :: ys)
```
Notice that in this case, the second argument is the important one and we would like to get rid of the `n` instead, although the shape of the program is generally the same as in the previous case.

There are methods described by Brady and McBride in [<a href="#References">BMM04</a>] to remove the indices from data structures, exploiting the fact that functions operating on them either already have a copy of the appropriate index or the index can be quickly reconstructed if needed. However, we often want to erase the indices altogether, from the whole program, even in those cases where reconstruction is not possible.

The following two sections describe two cases where doing so improves the runtime performance asymptotically.

#### Binary numbers

* O(n) instead of O(log n)

Consider the following `Nat`-indexed type family representing binary numbers:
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

This ought not to be the case since the `Nat`s are never used at runtime and they are only there for typechecking purposes. Hence we should get rid of them and get runtime code similar to what a Haskell programmer would write.

#### U-views of lists
* O(n²) instead of O(n)

Consider the type of U-views of lists:
```haskell
data U : List a -> Type where
  nil : U []
  one : (z : a) -> U [z]
  two : {xs : List a} -> (x : a) -> (u : U xs) -> (y : a) -> U (x :: xs ++ [y])
```
For better intuition, the shape of the U-view of `[x₀,x₁,x₂,z,y₂,y₁,y₀]` looks like this:
```text
  x₀   y₀    (two)
  x₁   y₁    (two)
  x₂   y₂    (two)
     z       (one)
```
When recursing over this structure, the values of `xs` range over `[x₀,x₁,x₂,z,y₂,y₁,y₀]`, `[x₁,x₂,z,y₂,y₁]`, `[x₂,z,y₂]`, `[z]`. No matter whether these lists are stored or built on demand, they take up a quadratic amount of memory (because they cannot share nodes), and hence it takes a quadratic amount of time just to build values of this index alone.

But the reasonable expectation is that operations with U-views take linear time — so we need to erase the index `xs` if we want to achieve this goal.

### Changes to Idris

* usage analysis
* erasure
* `--warnreach`

### Changes to the language

You can use dots to mark fields that are not intended to be used at runtime.
```haskell
data Bin : Nat -> Type where
  N : Bin 0
  O : .{n : Nat} -> Bin n -> Bin (0 + 2*n)
  I : .{n : Nat} -> Bin n -> Bin (1 + 2*n)
```
If these fields are found to be used at runtime, the dots will trigger a warning (with `--warnreach`).

Note that free (unbound) implicits are dotted by default so the above is equivalent to:
```haskell
data Bin : Nat -> Type where
  N : Bin 0
  O : Bin n -> Bin (0 + 2*n)
  I : Bin n -> Bin (1 + 2*n)
```
and this is actually the preferred form.

If you have a free implicit which is meant to be used at runtime, you have to change it into a dotted `.{bound : implicit}`.

You can also put dots in types of functions to get more guarantees.
```haskell
half : (n : Nat) -> .(pf : Even n) -> Nat
```
and free implicits are automatically dotted here, too.

### What it means

### How to use it

### Troubleshooting

* my program is slower
* bad case tree woo
* unhelpful warnings

### FAQ

### References
[BMM04] Edwin Brady, Conor McBride, James McKinna: [Inductive families need not store their indices](http://citeseerx.ist.psu.edu/viewdoc/summary;jsessionid=1F796FCF0F2C4C535FC70F62BE2FB821?doi=10.1.1.62.3849)