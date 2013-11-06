Here the syntax of `Idris` is described.
As with the [[Manual]] this guide is in-progress and unofficial, and naturally contributions are most welcome!

Examples are mostly adapted from the Idris tutorial.

## Variables
```
<id> : <type>
<id> = <value>
```
## Operators
### Arithmetic
```
x + y
x - y
x * y
x / y
(x * y) + (a / b)
```
### Equality and Relational
```
x == y
x /= y
x >= y
x > y
x <= y
x < y
```
### Conditional
```
x && y
x || y
not x
```
## Conditionals
### If Then Else
```
if <test> then <true> else <false>
```
### Ternary Statements
```
(<test>) ? <true> : <false>
```
### Case Expressions
```
case <test> of
    <case 1>  => <expr>
    <case 2>  => <expr>
    ...
    otherwise => <expr>
```
## Functions
### Named
```
<id> : <argument type> -> <return type>
<id> arg = <expr>
```
### Anonymous
Arguments in anonymous functions are separated by comma.
```
(\x => <expr>)
(\x, y => <expr>)
```
## Misc
### Comments
```
-- Single Line
{- Multiline -}
```
### Modifiers
```
public
abstract
private
```