Guidelines for writing programs in Idris.

1. Written not assuming Laziness

## Naming Conventions
In general, names should be in [camelCase](https://en.wikipedia.org/wiki/Camelcase).
Different kinds of names use slightly different styles, though:

- Type and data constructors: `TitleCamelCase` like `Pair` and `MkPair`.
- Functions: `lowerCamelCase` like `isHexDigit`.
  - Exception: Private or special functions _may_ be in [snake_case](https://en.wikipedia.org/wiki/Snake_case), like `maybe_bind`, `believe_me` and `assert_total`.
- Effects: `UPPER_CASE` like `STDIO`.
+ Metavariables: End in `snake_case` like `?myAppend_rhs`

## Layout Guidelines
### Case Statements
### IfThenElse Statements

## Documentation Guidelines
### Classes and Instances
### Haddock Style Comments
### Inline Comments