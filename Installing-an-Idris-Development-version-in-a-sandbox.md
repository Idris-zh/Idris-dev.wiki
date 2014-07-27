This has rough edges, but I thought it might be worth sharing anyway,
needs some refinement:

I am on debian jessie (= testing), but I assume most of the steps
should apply equally on other systems.

git clone the latest version (thereby creating a directory dev):

```bash
git clone git://github.com/idris-lang/Idris-dev dev
```
step into that directory, and make it a sandbox:

```bash
cd dev
cabal sandbox init
cabal update
```

While not strictly necessary, I find it convenient to have highlight-versions
installed, so I can see what packages would be installed:

```bash
cabal install highlight-versions
```

That way I "can see" e.g. what packages would be installed
if I try to install idris next, or rather Idris' dependencies,
as Idris itself we will install from our git repo:


```bash
cabal install --dry-run --only-dependencies idris | highlight-versions
```

Provided that the highlight-versions command is found i.e.

[Still experimenting with regards to cabal sandbox best practices...need to 
go into more detail here later, how I activate my sandbox: set paths etc.]

You could just give the path to highlight-versions
as .cabal-sandbox/bin/highlight-versions for the time being:

```bash
reuleaux@mirabelle {master} ~/dev $ cabal install --dry-run --only-dependencies idris | .cabal-sandbox/bin/highlight-versions 
Resolving dependencies...
In order, the following would be installed (use -v for more details):
annotated-wl-pprint-0.5.3
base64-bytestring-1.0.0.1
blaze-markup-0.6.1.0
blaze-html-0.7.0.2
charset-0.3.7
language-java-0.2.6
scientific-0.3.3.0
attoparsec-0.11.3.4 (0.12.1.0) (latest: 0.12.1.0)
aeson-0.7.0.6 (0.8.0.0) (latest: 0.8.0.0)
css-text-0.1.2.1
parsers-0.11.0.1 (0.12.1) (latest: 0.12.1)
transformers-compat-0.3.3.3 (0.3.3.4) (latest: 0.3.3.4)
lens-4.3.1
optparse-applicative-0.9.0
trifecta-1.5 (1.5.1) (latest: 1.5.1)
vector-binary-instances-0.2.1.0
xss-sanitize-0.3.5.2
cheapskate-0.1.0.1
reuleaux@mirabelle {master} ~/dev $
```bash

To sum up:

* We need to install some of Idris' dependencies from hackage
  (therefore --only-dependencies)

* Idris itself we are going to install from the git repo
  just cloned

* the list of dependencies above may vary, depending on what
  Haskell packages you have already installed for your OS / Distribution,
  and it may be a good idea to make this list shorter by installing
  more (Debian / <your distribution>) packages first.

  Need to go into more detail here, but the procedure is the same as
  described in the Idris-on-Debian wiki page (which needs an update
  for sandboxes)

When you are satisfied with what "would be installed", you can actually
install those packages: leave out the --dry-run and the "| highlight-versions"


```bash
$ cabal install --only-dependencies idris
```bash

Some requirements (that I take for granted), maybe necessary,
and should be mentioned here (cf. Idris-on-Debian wiki): haskell-platform
etc.

Once you have installed those deps, you can just install Idris itself,
in the simplest case with just make


```bash
$ make
```bash

[should also describe here, how to compile with test support...]


[hm, while the latest Idris version had a problem with trifecta 1.5,
this version from git seems to just work fine with trifecta 1.5,
not 100% sure what's going on here, though]

You can call idris now


```bash
reuleaux@mirabelle {master} ~/dev $ ./.cabal-sandbox/bin/idris 
     ____    __     _                                          
    /  _/___/ /____(_)____                                     
    / // __  / ___/ / ___/     Version 0.9.14-git:92af9ba
  _/ // /_/ / /  / (__  )      http://www.idris-lang.org/      
 /___/\__,_/_/  /_/____/       Type :? for help               

Idris is free software with ABSOLUTELY NO WARRANTY.            
For details type :warranty.
Idris>

```bash


