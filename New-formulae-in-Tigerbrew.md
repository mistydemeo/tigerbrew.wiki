In addition to the content in [Homebrew](https://github.com/mxcl/homebrew), Tigerbrew also offers a few extra formulae for things which don't exist in Homebrew. Usually these scratch an itch that Homebrew just doesn't have. These include:

### apple-gcc42

(Leopard only.) GCC version 4.2, based on Apple's version 5553. Tiger only comes with GCC 4.0, which is too old to compile some software.

### cctools

Apple's equivalent of binutils. This formula includes version 806, which is much more modern than version 622.9 which comes with Xcode 2.5. It's also a bit newer than the version available for Leopard.

### ld64

The next-generation ld utility from Apple. This is far more modern than the version which comes with Xcode 2.5, and helps fix some builds which would fail without it. It's also newer than the ld available for Leopard, and is necessary to build 64-bit software in Tigerbrew.

### shell_cmds

Includes many of the standard shell helpers, like `which`. If you're a commandline junkie and you've become used to recent versions of OS X, this will make you feel right at home.