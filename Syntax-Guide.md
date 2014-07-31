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
### Modifiers
#### Visibility
```
public
abstract
private
```
#### Totality
```
total
implicit
partial
covering
```
#### Options
```
%export
%no_implicit
%error_handler
%error_reverse
%assert_total
%reflection
%specialise [<name list>]
```
Note: `%assert_total` and `%no_implicit` work globally.
## Misc
### Comments
```
-- Single Line
{- Multiline -}
```
## Directives
```
%lib <path>
%link <path>
%flag <path>
%include <path>
%hide <function>
%freeze <name>
%access <accessibility>
%default <totality>
%logging <level 0--11>
%dynamic <list of libs>
%name <list of names>
%error_handlers <list of names>
%language <extension>
```
```
%logging <level>
%access <>

```