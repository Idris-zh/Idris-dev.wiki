This is the in-progress, unofficial user manual for Idris. Contributions are welcome!

# Using the REPL
## REPL commands
## Colours

Idris terms are available in amazing colour! By default, the Idris REPL uses colour to distinguish between data constructors, types or type constructors, operators, bound variables, and implicit arguments. This feature is available on all POSIX-like systems, and there are plans to allow it to work on Windows as well.

If you do not like the default colours, they can be turned off using the command
````
:colour off
````
and, when boredom strikes, they can be re-enabled using the command
````
:colour on
````
To modify a colour, use the command
````
:colour <CATEGORY> <OPTIONS>
````
where `<CATEGORY` is one of `keyword`, `boundvar`, `implicit`, `function`, `type`, `data`, or `prompt`, and <OPTIONS> is a space-separated list drawn from the colours and the font options. The available colours are `black`, `yellow`, `cyan`, `red`, `blue`, `white`, `green`, and `magenta`. If more than one colour is specified, the last one takes precedence. The available options are `dull` and `vivid`, `bold` and `nobold`, `italic` and `noitalic`, `underline` and `nounderline`, forming pairs of opposites.

The colour settings are available in [REPL initialisation scripts](#initialisation-scripts).

Colour can be disabled at startup by the `--nocolour` command-line option.

## Initialisation scripts

When the Idris REPL starts up, it will attempt to open the file repl/init in Idris's application data directory. The application data directory is the result of the Haskell function call `getAppUserDataDirectory "idris"`, which on most Unix-like systems will return $HOME/.idris and on various versions of Windows will return paths such as "C:/Documents And Settings/user/Application Data/appName".

The file repl/init is a newline-separate list of REPL commands. Not all commands are supported in initialisation scripts — only the subset that will not interfere with the normal operation of the REPL. In particular, setting colours, display options such as showing implicits, and log levels are supported.

### Example initialisation script
````
:colour prompt white italic bold
:colour implicit magenta italic
````

# Language Extensions
## Type Providers
Idris type providers are a way to get the type system to reflect observations about the world outside of Idris. Similarly to [F# type providers](http://msdn.microsoft.com/en-us/library/vstudio/hh156509.aspx), they cause effectful computations to run during type checking, returning information that the type checker can use when checking the rest of the program. While F# type providers are based on code generation, Idris type providers use only the ordinary execution semantics of Idris to generate the information.

A type provider is simply a term of type `IO (Provider t)`, where `Provider` is a data type with constructors for a successful result and an error. The type `t` can be either `Type` (the type of types) or a concrete type. Then, a type provider `p` is invoked using the syntax `%provide (x : t) with p`. When the type checker encounters this line, the IO action `p` is executed. Then, the resulting term is extracted from the IO monad. If it is `Provide y` for some `y : t`, then `x` is bound to `y` for the remainder of typechecking and in the compiled code. If execution fails, a generic error is reported and type checking terminates. If the resulting term is `Error e` for some string `e`, then type checking fails and the error `e` is reported to the user.

Example Idris type providers can be seen at [this repository](https://github.com/david-christiansen/idris-type-providers). More detailed descriptions are available in David Christiansen's [WGP '13 paper](http://dx.doi.org/10.1145/2502488.2502495) and [M.Sc. thesis](http://itu.dk/people/drc/david-christiansen-thesis.pdf).