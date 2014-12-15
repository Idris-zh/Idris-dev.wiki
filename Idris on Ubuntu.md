This page details installation instructions for Idris on Ubuntu. These instructions have been tested on `Ubuntu 14.04 LTS` and `Idris <= 0.9.15`.

## Haskell Environment
`Idris` is built on top of `Haskell` and the first steps are to get `haskell-platform` installed. These commands will install Haskell-Platform 2013. There is not a suitable `ppa` for Haskell-Platform 2014, yet.

```bash
sudo apt-get install llvm-3.3 libgc-dev libncurses-dev libgmp-dev haskell-platform cabal-install expect
```

Once haskell-platform has been installed we then install the latest version of cabal and updated the cabal package list.

```bash
cabal update
cabal install cabal-install
cabal update
```

## Dependencies

Next we install as many haskell libraries as possible from Ubuntu's repositories. We do this to reduce the amount of local installs using `cabal`. This has the added benefit of providing these libraries use for other users/programs on the system.

```bash
sudo apt-get install \
 libghc-ansi-terminal-dev libghc-ansi-wl-pprint-dev libghc-blaze-builder-dev libghc-blaze-html-dev \
 libghc-cereal-dev libghc-cpphs-dev libghc-data-default-class-dev libghc-dlist-dev                 \
 libghc-exceptions-dev libghc-fingertree-dev libghc-free-dev libghc-haskeline-dev                  \
 libghc-keys-dev libghc-newtype-dev libghc-pointed-dev libghc-profunctors-dev libghc-reducers-dev  \
 libghc-reflection-dev libghc-utf8-string-dev libghc-void-dev libghc-xml-dev libghc-aeson-dev      \
 libghc-data-lens-dev libghc-optparse-applicative-dev libghc-base64-bytestring-dev                 \
 libghc-blaze-html-dev libghc-blaze-markup-dev libghc-bytestring-*-dev                             \
 libghc-unordered-containers-dev libghc-utf8-string-dev libghc-vector-dev libghc-xml-dev           \
 libghc-zlib-dev libghc-text-dev libghc-split-dev libghc-transformers-dev libghc-split-dev         \
 libghc-pretty-show-dev libghc-network-dev libghc-mtl-dev libghc-lens-dev
```

Aside: On Ubuntu 14.10 the wildcard `*` in `libghc-bytestring-*-dev` must be changed to `.*`.

Unfortunatly, many of these libraries will none-the-less be outdated due to more recent versions of said libraries not being incorporated down-stream. This should be all of them. If not one can run:

```bash
$ cabal install --dry-run -v idris
```

This will give a list of the remaining dependancies. One can then search the `Ubuntu` repositories, and install their Ubuntu equivalent if they exist. If there are more please update the wiki.

## Idris

Once `haskell-platform` and the depandcies have been installed we can then install `Idris`
Once install the `Idris` executable will be available at `~/.cabal/bin/idris`.

### `Idris < 0.9.15`

For `idris` versions `< 0.9.15` the instructions are:

```bash
cabal update
cabal install alex
cabal install idris
```

`Alex` is required to satisfy the `language-java` dependancy.

### `Idris >= 0.9.15`

With `Idris` versions from `0.9.15` onwards the Java backend have been made into an external dependancy and the main idris installation process made much simplier.

```bash
cabal update
cabal install idris
```

## Caveat

If you run out of memory while attempting to link Idris, try using ld.gold, by doing:

```bash
sudo aptitude install binutils-gold
cabal install idris --with-ld=ld.gold
```