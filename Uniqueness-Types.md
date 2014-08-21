# Uniqueness Types

Uniqueness Types are an experimental feature available from Idris 0.9.15. A value with a unique type is guaranteed to have _at most one_ reference to it at run-time, which means that it can safely be updated in-place, reducing the need for memory allocation and garbage collection. The motivation is that we would like to be able to write reactive systems, programs which run in limited memory environments, device drivers, and any other system with hard real-time requirements, ideally while giving up as little high level conveniences as possible.

They are inspired by linear types, [Uniqueness Types](https://en.wikipedia.org/wiki/Uniqueness_type) in the [Clean](http://wiki.clean.cs.ru.nl/Clean) programming language, and ownership types and borrowed pointers in the [Rust](http://www.rust-lang.org/) programming language. 

Some things we hope to be able to do eventually with uniqueness types include:

* Safe, pure, in-place update of arrays, lists, etc
* Provide guarantees of correct resource usage, state transitions, etc
* Provide guarantees that critical program fragments will _never_ allocate

### Using Uniqueness

If `x : T` and `T : UniqueType`, then there is at most one reference to `x` at any time during run-time execution. For example, we can declare the type of unique lists as follows:

    data UList : Type -> UniqueType
         Nil   : UList a
         (::)  : a -> UList a -> UList a

If we have a value `xs : UList a`, then there is at most one reference to `xs` at run-time. The type checker preserves this guarantee by ensuring that there is at most one reference to any value of a unique type in a pattern clause. For example, the following function definition would be valid:

    umap : (a -> b) -> UList a -> UList b
    umap f [] = []
    umap f (x :: xs) = f x :: umap f xs

In the second clause, `xs` is a value of a unique type, and only appears once on the right hand side, so this clause is valid. Not only that, since we know there can be no other reference to the `UList a` argument, we can reuse its space for building the result! The compiler is aware of this, and compiles this definition to an in-place update of the list.

The following function definition would not be valid (even assuming an implementation of `++`), however, since `xs` appears twice:

    dupList : UList a -> UList a
    dupList xs = xs ++ xs

This would result in a shared pointer to `xs`, so the typechecker reports:

    unique.idr:12:5:Unique name xs is used more than once

If we explicitly copy, however, the typechecker is happy:

    dup : UList a -> UList a
    dup [] = []
    dup (x :: xs) = x :: x :: dup xs

Note that it's fine to use `x` twice, because `a` is a `Type`, rather than a `UniqueType`.

There are some other restrictions on where a `UniqueType` can appear, so that the uniqueness property is preserved. In particular, the type of the function type, `(x : a) -> b` depends on the type of `a` or `b` - if either is a `UniqueType`, then the function type is also a `UniqueType`. Then, in a data declaration, if the type constructor builds a `Type`, then no constructor can have a `UniqueType`. For example, the following definition is invalid, since it would embed a unique value in a possible non-unique value:

    data BadList : UniqueType -> Type
         Nil   : {a : UniqueType} -> BadList a
         (::)  : {a : UniqueType} -> a -> BadList a -> BadList a

Finally, types may be polymorphic in their uniqueness, to a limited extent. Since `Type` and `UniqueType` are different types, we are limited in how much we can use polymorphic functions on unique types. For example, if we have function composition defined as follows:

    (.) : {a, b, c : Type} -> (b -> c) -> (a -> b) -> a -> c
    (.) f g x = f (g x)

And we have some functions over unique types:

    foo : UList a -> UList b
    bar : UList b -> UList c

Then we cannot compose `foo` and `bar` as `bar . foo`, because `UList` does not compute a `Type`! Instead, we can define composition as follows:

    (.) : {a, b, c : Type*} -> (b -> c) -> (a -> b) -> a -> c
    (.) f g x = f (g x)

The `Type*` type stands for either unique or non-unique types. Since such a function may be passed a `UniqueType`, any value of type `Type*` must also satisfy the requirement that it appears at most once on the right hand side.

### Borrowed Types

It quickly becomes obvious when working with uniqueness types that having only one reference at a time can be painful. For example, what if we want to display a list before updating it?

    showU : Show a => UList a -> String

TODO

### Problems/Disadvantages/Still to do...

