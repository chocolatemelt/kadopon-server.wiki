To get started, make sure you've looked over the [contributing guidelines](Introduction) and
[style guide](Code-Guidelines).

## Initial Setup
Kadopon packages most libraries in `ext/` (short for external). The only other dependencies you
need to build Kadopon are [Boost](https://www.boost.org/), [OpenSSL](https://www.openssl.org/)
and [CMake](https://cmake.org/). Many systems come with OpenSSL or have the dev package easily
installable, with Windows being the usual exception.

### Installing Boost
Depending on the version of your CMake, Boost may not easily be found. Generally the path of least
resistance will be installing 1.54.0 from [https://www.boost.org/users/history/](here), which is
the minimum required for Kadopon and should be supported by any old CMake.

Once you've downloaded the tarball, you can just extract and run the following inside:

```sh
./bootstrap.sh
./b2
./b2 install
```

You may have to sudo for the install, or add a prefix to install it to a different location, such as
`/usr/local`. Once it's installed, CMake should be able to pick it up.

### Building and Running
Once you've gotten your three dependencies set up, you can start building the server. It's fairly
simple:

```sh
mkdir build && cd build
cmake ..
make
```

One issue you may run into is build errors with the -fsanitize flag, which is included for DEBUG
compilation by default - this seems to be a known issue with clang on OSX Sierra. If you get issues
pertaining to UBSan / ASan, set the SANITIZE flag to off:

```sh
cmake -DSANITIZE=OFF ..
```

If you run into any other issues, [file a bug!](https://github.com/chocolatemelt/kadopon-server/issues)

### Development Environment Setup
There are a lot of options for C++ development, so pick your poison. Of course, if none of the
following catch your eye, there's nothing wrong with Vim / Emacs :>

[**CLion**](https://www.jetbrains.com/clion/) is a superb IDE with built-in CMake support. If you
have a .edu email, it's definitely worth giving it a try. This is the same company that develops
IntelliJ, another well-regarded IDE.

[**Visual Studio (Code)**](https://visualstudio.microsoft.com/) is a great IDE as well, and
2017 includes CMake support! Visual Studio Code is a rich text editor that can sub in as an IDE
with the right plugins, but it exists mostly as a (very strong) competitor to Atom.

[**Atom**](https://atom.io/) is a rich text editor that can sub in as an IDE with plugins. The
packages you can install are generally also found in the VS Marketplace for Visual Studio Code, so
the differences aren't really too pronounced.
