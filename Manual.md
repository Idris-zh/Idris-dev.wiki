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