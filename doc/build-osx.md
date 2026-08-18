macOS Build Instructions and Notes
==================================
The commands in this guide should be executed in a Terminal application.
The built-in one is located in `/Applications/Utilities/Terminal.app`.

Preparation
-----------
Install the OS X command line tools:

`xcode-select --install`

When the popup appears, click `Install`.

Then install [Homebrew](https://brew.sh).

Dependencies
------------

    brew install automake libtool boost@1.85 openssl@3 pkg-config protobuf python3 qt@5 libevent

See [dependencies.md](dependencies.md) for a complete overview.

Berkeley DB 4.8 is required for wallet compatibility. Build the pinned version
with the repository helper instead of installing the current Homebrew Berkeley
DB release:

    ./contrib/install_db4.sh "$(pwd)"

If you want to build the disk image with `make deploy` (.dmg / optional), you need RSVG

    brew install librsvg

If you want to build with ZeroMQ support
    
    brew install zeromq

Current MiniUPnPc releases are not compatible with this older codebase. The
Apple Silicon configuration below disables UPnP. Qt 5 is recommended.

Build Garlicoin Core
------------------------

1. Clone the garlicoin source code and cd into `garlicoin`

        git clone https://github.com/GarlicoinOrg/Garlicoin
        cd garlicoin

2.  Generate the configure script:

        ./autogen.sh

3.  Build Garlicoin Core:

    Configure and build the headless garlicoin binaries as well as the GUI (if Qt is found).

    You can disable the GUI build by passing `--without-gui` to configure.

        ./configure
        make

    On Apple Silicon with current Homebrew packages, use the following
    configuration. C++17 is needed by current Protobuf/Abseil headers, while
    Berkeley DB remains pinned to 4.8 for wallet compatibility.

        BDB_PREFIX="$PWD/db4"
        BOOST_PREFIX="$(brew --prefix boost@1.85)"
        OPENSSL_PREFIX="$(brew --prefix openssl@3)"
        LIBEVENT_PREFIX="$(brew --prefix libevent)"
        QT_PREFIX="$(brew --prefix qt@5)"

        ./configure \
          BDB_LIBS="-L$BDB_PREFIX/lib -ldb_cxx-4.8" \
          BDB_CFLAGS="-I$BDB_PREFIX/include" \
          CXXFLAGS="-std=c++17 -g -O2" \
          CFLAGS="-Wno-error=implicit-function-declaration" \
          CPPFLAGS="-I$BDB_PREFIX/include -I$BOOST_PREFIX/include -I$OPENSSL_PREFIX/include -I$LIBEVENT_PREFIX/include" \
          LDFLAGS="-L$BDB_PREFIX/lib -L$BOOST_PREFIX/lib -L$OPENSSL_PREFIX/lib -L$LIBEVENT_PREFIX/lib" \
          PKG_CONFIG_PATH="$QT_PREFIX/lib/pkgconfig:$OPENSSL_PREFIX/lib/pkgconfig" \
          --with-boost="$BOOST_PREFIX" \
          --with-miniupnpc=no \
          --with-gui=qt5

        make -j"$(sysctl -n hw.logicalcpu)"

4.  It is recommended to build and run the unit tests:

        make check

5.  You can also create a `.dmg` containing a self-contained `.app` bundle
    (optional):

        make deploy

    The results are `dist/Garlicoin-Qt.app` and `Garlicoin-Qt.dmg`. For local
    testing, apply an ad-hoc signature after deployment:

        codesign --force --deep --sign - dist/Garlicoin-Qt.app

    Public releases should use a Developer ID signature and notarization.

6.  Installation into user directories (optional):

        make install

    or

        cd ~/garlicoin/src
        cp garlicoind /usr/local/bin/
        cp garlicoin-cli /usr/local/bin/

Running
-------

Garlicoin Core is now available at `./src/garlicoind`

Before running, it's recommended you create an RPC configuration file.

    echo -e "rpcuser=garlicoinrpc\nrpcpassword=$(xxd -l 16 -p /dev/urandom)" > "/Users/${USER}/Library/Application Support/Garlicoin/garlicoin.conf"

    chmod 600 "/Users/${USER}/Library/Application Support/Garlicoin/garlicoin.conf"

The first time you run garlicoind, it will start downloading the blockchain. This process could take several hours.

You can monitor the download process by looking at the debug.log file:

    tail -f $HOME/Library/Application\ Support/Garlicoin/debug.log

Other commands:
-------

    ./src/garlicoind -daemon # Starts the garlicoin daemon.
    ./src/garlicoin-cli --help # Outputs a list of command-line options.
    ./src/garlicoin-cli help # Outputs a list of RPC commands when the daemon is running.

Using Qt Creator as IDE
------------------------
You can use Qt Creator as an IDE, for garlicoin development.
Download and install the community edition of [Qt Creator](https://www.qt.io/download/).
Uncheck everything except Qt Creator during the installation process.

1. Make sure you installed everything through Homebrew mentioned above
2. Do a proper ./configure --enable-debug
3. In Qt Creator do "New Project" -> Import Project -> Import Existing Project
4. Enter "garlicoin-qt" as project name, enter src/qt as location
5. Leave the file selection as it is
6. Confirm the "summary page"
7. In the "Projects" tab select "Manage Kits..."
8. Select the default "Desktop" kit and the Apple Clang compiler for your architecture
9. Select LLDB as debugger (you might need to set the path to your installation)
10. Start debugging with Qt Creator

Notes
-----

* The Apple Silicon instructions were tested on macOS 27 with Homebrew arm64
  packages. The legacy build was previously tested on OS X 10.8 through 10.13
  on 64-bit Intel processors.

* Building with downloaded Qt binaries is not officially supported. See the notes in [#7714](https://github.com/bitcoin/bitcoin/issues/7714)
