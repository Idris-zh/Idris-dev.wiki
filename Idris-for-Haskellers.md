Things to look out for when expecting Idris to be Haskell:
* In Idris `String` is not `[Char]`; for example, Haskell's `foldl (++) [] ["1","2"]` needs to be written as `foldl Strings.(++) "" ["1","2"]` in Idris but surprisingly `concat $ replicate  5 "bla"` works just like in Haskell , because `String` is Monoid and `List` is Foldable.
* `deriving` does not work yet.
* Type annotations on top level functions are not optional.
* Functions cannot be defined in any order in the source file, if function `a` uses `b` then `b` has to appear earlier in the source code than `a` (even insider `where` blocks!), if two function use each other then they have to be in a `mutual` block.
* `:` in Haskell corresponds to `::` in Idris.
* `::` in Haskell corresponds to `:` in Idris.
* In Idris there is no `undefined`, holes (such as `?hole`) can be used instead of `undefined`.
* Haskell's `error` is in `Debug.Error.error` (`Debug.Error.error` is not really like Haskell's `error` though because it won't get caught like it can in Haskell.)
*  Idris's Template-Haskell is "reflected elaboration"
* `fmap` is `map` in Idris.
* Record syntax has a slightly [different](http://docs.idris-lang.org/en/latest/tutorial/typesfuns.html#records) syntax in Idris.
* There is no `Read` typeclass in Idris.
* `:let` in the REPL [should](http://docs.idris-lang.org/en/latest/reference/repl.html#adding-let-bindings) be used instead of just `let`.
* Unlike GHCI, the Idris REPL is [not](http://docs.idris-lang.org/en/latest/reference/repl.html#io-actions) inside of an implicit IO monad. Use `:x` in the REPL for executing IO actions.
* Functions are overloaded, for example, `(++)` can mean `Prelude.List.(++) : List a -> List a -> List a` or `Prelude.Strings.(++) : String -> String -> String`. So Haskell's `foldl (++) [] ["1","2"]`, for example, needs to be written as `foldl Strings.(++) "" ["1","2"]` if it is not possible to disambiguate between the possible meanings of `(++)` based on the argument and return types given to `(++)`
* `data Tree = Node String [String]` should be written as `data Tree = Node String (List String)` in Idris, otherwise error messages like `Can't disambiguate since no name has a suitable type: ForeignEnv.::, Prelude.List.::, Prelude.Stream.::` can appear.
* `2:: Int` should be written as `the Int 2` in Idris. 
* Error messages not always tell you yet as clearly as in Haskell *what* is wrong if your code does not compile. Error messages are helpful for locating roughly *where* the error is in the source code, but not always yet as to *what* the error is.