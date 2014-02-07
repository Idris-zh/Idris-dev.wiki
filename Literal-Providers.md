## Motivation
In many programming languages, there is often a dilemma when working with structured data types such as XML, JSON or S-Expressions. Usually, the programmer could either use the native syntax of the particular language in the form of strings, lacking the expected type safety; or the programmer could use a type-safe abstract representation, loosing much of the readability.
Literal providers seek to solve this problem by providing a type-safe compile-time of parsing structured data, while still providing the usual safety guarantees one could expect in a staticly-typed language.

### Similar Technologies
* [String Interpolation](http://docs.scala-lang.org/overviews/core/string-interpolation.html) in [**Scala**](http://www.scala-lang.org/)
* [User-defined Literals](http://en.cppreference.com/w/cpp/language/user_literal) in [**C++**](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2010/n3092.pdf)


## Description
### Creating a Literal Provider
The basic idea for creating a literal provider, should be to implement a type class akin to the following:

```Idris
class Parsable t where
  parse : Show err => ParsingResult t err
```
where the relevant data types are:

```Idris
data Description : Type -> Type where
  Hole : String                                -> Description t
  Ap   : Description (a -> t) -> Description a -> Description t
  Pure : t                                     -> Description t
data ParsingResult : Type -> Type -> Type where
  Failure : err           -> ParsingResult t err
  Success : Description t -> ParsingResult t err 
```

Essentially the `Description` data type is a defunctionalisation of applicative functors/idiom brackets, but with the additional property that some parts of the expression might be filled with holes. 
These holes are meant to allow interpolation of Idris expressions in the relevant result data type, and when
the literal provider get resolved these would be reified to the relevant Idris type. 

### Using Literal Providers
Since literal providers are usually defined in modules, using a Literal Provider is as simple as importing the relevant module.

Syntactically, structured data literals would start with a sigil `@` followed by an optional Idris identifier and end with a string literal. The literal provider author is free to choose whatever representation for holes the author desires (although a recommendation should be made to ensure consistency). 
Examples of literals:

```Idris
xmlPerson : String -> Nat -> Xml
xmlPerson name age = @"""<person>
  <name>$name</name>
  <age>$age</age>
</person>
"""

prettiedPerson : String -> Nat -> String
prettiedPerson name age = @format"name: %s=name\t %d=age"
```

Semantically, literal provider resolution would for a given target type `t` find the relevant Parsable instance, parse the content and then try to reify the structure to `t`.
If an identifier was provided, then the relevant instance would be the named instance that has the identifier as name, e.g. the `format` literal provider would correspond to `instance [format] Parsable String where ...`.

### Example: JSON
[JSON](http://json.org/) is a popular language for representing structured data. An example of a JSON document containing a persons name, age and a list of hobbies would look something like the following:

```JSON
{
   "name" : "John Doe",
   "age" : 42,
   "hobbies" : [ { "type" : "Capoeira", "club" : "São Paulo Hobbyist Capoeira Club"},
                 { "type" : "Go", "club" : "International Go Club - Los Angeles" } ]
}
```

However this notation is not available in Idris, and therefore the corresponding structure must be represented
as abstract syntax internally. A translation of the above document to abstracts could look something like the following:

```Idris
JsonObject([
  ("name", JsonString "John Doe"),
  ("age",  JsonInt 42),
  ("hobbies", 
             JsonArray [ JsonObject [("type", JsonString "Capoeira"), ("club", JsonString "São Paulo Hobbyist Capoeira Club")],
                         JsonObject [("type", JsonString "Go"), ("club", JsonString "International Go Club - Los Angeles") ]])
])
```

While the abstract representation provides a good approximation of the concrete syntax, its readability is somewhat reduced due to verbosity. Furthermore, the programmer is required to map between the different representations which might introduce some unforeseen bugs.

With literal providers, the programmer can have the readability of the concrete syntax with the type safety of the abstract syntax. For example:

```Idris
jdDoc : Json
jdDoc = @"""
{
   "name" : "John Doe",
   "age" : 42,
   "hobbies" : [ { "type" : "Capoeira", "club" : "São Paulo Hobbyist Capoeira Club"},
                 { "type" : "Go", "club" : "International Go Club - Los Angeles" } ]
}
"""
```

In this case the compiler (with support for literal providers) would automatically parse the literal to JSON and check that it is well structured.

## Resolution of Literals
Pending