Installing Idris on OS X should be straightforward, but requires a few manual steps to satisfy all dependencies. This document assumes that you have the [Homebrew build system](http://brew.sh/) installed. It provides a package manager and simple installation system for packages and libraries that don't come standard with OS X.

### Install Haskell Platform
If you don't already have Haskell installed, you will of course need [the Haskell platform](http://www.haskell.org/platform/mac.html)

### Install dependencies

You can install [Boehm GC](http://www.hpl.hp.com/personal/Hans_Boehm/gc/), [LLVM](http://llvm.org) and the [GMP](http://gmplib.org/) and [FFI](http://sourceware.org/libffi/) library with the following commands. Depending on your brew setup, you might have to execute them as `sudo`:

```
brew update
brew install pkg-config gmp libffi boehmgc llvm
```

This should update Homebrew's package lists and pull in any required dependencies. 

Idris currently depends on LLVM version 3.3. If you have already installed LLVM with brew, it might fail to update cleanly. In that case, you should remove and install it:

```
brew rm llvm && brew install llvm
``` 


During the `libffi` installation, you may get a warning similar to the following:

```
This formula is keg-only: so it was not symlinked into /usr/local.

Mac OS X already provides this software and installing another version in
parallel can cause all kinds of trouble.

Some formulae require a newer version of libffi.

Generally there are no consequences of this for you. If you build your
own software and it requires this formula, you'll need to add to your
build variables:

    LDFLAGS:  -L/usr/local/opt/libffi/lib

```

This means that brew has compiled `libffi`, but has not linked to where your system can find it. In that case, the following command will make it available for the rest of the installation:

```
export PKG_CONFIG_PATH=/usr/local/opt/libffi/lib/pkgconfig
```

### Install Idris
After this installing Idris is simple:

```
cabal install idris
```

By default the Idris binary is placed in `$HOME/Library/Haskell/bin`. To access it, you can add this to your `PATH`.

```
export PATH=$PATH:$HOME/Library/Haskell/bin
```