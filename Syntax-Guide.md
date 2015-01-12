Here the syntax of `Idris` is described.
As with the [[Manual]] this guide is in-progress and unofficial, and naturally contributions are most welcome!

Examples are mostly adapted from the Idris tutorial.

## Variables
A variable is always defined by defining its type on one line, and its value on the next line, using the syntax
```
<id> : <type>
<id> = <value>
```
Examples
```idris
x : Int
x = 100
hello : String
hello = "hello"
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
Named functions are defined in the same way as variables, with the type followed by the definition.
```
<id> : <argument type> -> <return type>
<id> arg = <expr>
```
Example
```idris
plusOne : Int -> Int
plusOne x = x + 1
```
Functions can also have multiple inputs, for example
```idris
makeHello : String -> String -> String
makeHello name hobby = "hello, my name is " ++ name ++ " and my hobby is " ++ hobby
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
## Misc
### Comments
```
-- Single Line
{- Multiline -}
||| Docstring (goes before definition)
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