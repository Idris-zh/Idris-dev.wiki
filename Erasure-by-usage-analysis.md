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
unzipPairs : {n : Nat} -> Vect (n * 2) a -> (Vect n a, Vect n a)
unzipPairs [] = ([] , [])
unzipPairs (x :: y :: rest) with (unzipPairs rest)
  | (xs, ys) = (x :: xs, y :: ys)
```
Notice that in this case, the second argument is the important one and we would like to get rid of the `n` instead.

There are methods described by Brady and McBride in [<a href="#References">BMM04</a>] to remove the indices from data structures but often we want to erase them altogether, from the whole program.

The following two sections describe two cases where doing so improves the runtime performance asymptotically.

#### Binary numbers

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

#### U-lists

### Changes to the language

### What it means

### How to use it

### Troubleshooting

### FAQ

### References
[BMM04]: Edwin Brady, Conor McBride, James McKinna: [Inductive families need not store their indices](http://citeseerx.ist.psu.edu/viewdoc/summary;jsessionid=1F796FCF0F2C4C535FC70F62BE2FB821?doi=10.1.1.62.3849)