Guidelines for writing programs in Idris.

1. Written not assuming Laziness

## Naming Conventions

+ In general, names should be in [Camel Case](https://en.wikipedia.org/wiki/Camelcase).
+ Type constructors and data constructors should be in _Upper Camel Case_, e.g. `Pair` and `MkPair`.
+ Functions should be in _Lower Camel Case_, e.g. `isHexDigit`.
+ Effects should be in _Upper Case_, e.g. `STDIO`.
+ Private or special functions _may_ be in [Snake Case](https://en.wikipedia.org/wiki/Snake_case), e.g. `maybe_bind`, `believe_me` and `assert_total`.
+ Metavariables should end in _Snake Case_, e.g. `?myAppend_rhs`

## Layout Guidelines
### Case Statements
### IfThenElse Statements

## Documentation Guidelines
### Classes and Instances
### Haddock Style Comments
### Inline Comments