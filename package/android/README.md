# libaacs provider APK

An Android package whose only content is `libaacs.so.0`, one copy per ABI.
It installs no code, no activity and no service: an application that has
this package installed opens the library straight out of it, by handing the
dynamic linker a path into the APK.

    /data/app/~~.../org.libaacs.provider-.../base.apk!/lib/arm64-v8a/libaacs.so.0

The package name is `org.libaacs.provider`, declared in `AndroidManifest.xml`.


## Contents

    AndroidManifest.xml     the package: name, version, and nothing else
    build-apk-android.sh    packages prebuilt libraries into a signed APK
    README.md               this file

The manifest declares no component and no permission.


## Requirements

To build the libraries:

* the Android NDK
* the usual autotools chain — autoconf, automake, libtool, pkg-config —
  plus bison and flex
* `curl`, `bzip2` and `sha512sum`, to fetch and check the libgpg-error and
  libgcrypt tarballs (see below)

To build the APK:

* the Android SDK: **build-tools 35 or later**
* `zip`
* a keystore


## Building the libraries

libaacs is configured and built once per ABI, out of tree. libgcrypt and
libgpg-error have to be built for the target first — the NDK sysroot has
neither, and Android ships neither — as static archives, so that they end
up absorbed into `libaacs.so.0` and nothing extra has to be packaged.
They are built from their release tarballs into one prefix per ABI,
`$DEPS/<abi>`, which libaacs is then configured against.

For **arm64-v8a**:

    export ANDROID_NDK=/path/to/android-ndk
    export LIBAACS=/path/to/libaacs
    DEPS=/path/to/android-deps      # where libgpg-error and libgcrypt are built

    TOOLCHAIN=$ANDROID_NDK/toolchains/llvm/prebuilt/linux-x86_64   # darwin-x86_64 on macOS
    PREFIX=$DEPS/arm64-v8a

    export PATH=$TOOLCHAIN/bin:$PATH
    export CC=aarch64-linux-android21-clang
    export AR=llvm-ar RANLIB=llvm-ranlib NM=llvm-nm STRIP=llvm-strip

    # libgpg-error and libgcrypt: download and check the tarballs (once,
    # for all ABIs)
    mkdir -p "$DEPS" && cd "$DEPS"
    curl -LO https://gnupg.org/ftp/gcrypt/libgpg-error/libgpg-error-1.61.tar.bz2
    curl -LO https://gnupg.org/ftp/gcrypt/libgcrypt/libgcrypt-1.12.2.tar.bz2
    sha512sum -c <<EOF
    3e59eb52d061709fd8dfe56a4b36d2d5b49dd5e0c90c283899669d6a355286cb3a3f851631f8456c78c48b652bb31a4c1f8b081ccdf87e5db64b313d141a7670  libgpg-error-1.61.tar.bz2
    dc1a4a6c00a0d84d90c8d71f4bd121b968c80df74137d6e8867f1f4cc014a539efb5238c1a1429d7cb95e493a40718fc19252edc592ffe0f43057b372896591c  libgcrypt-1.12.2.tar.bz2
    EOF
    tar xjf libgpg-error-1.61.tar.bz2
    tar xjf libgcrypt-1.12.2.tar.bz2

    # ... and build them for this ABI, out of tree
    rm -rf build-gpg-error-arm64-v8a && mkdir build-gpg-error-arm64-v8a
    (cd build-gpg-error-arm64-v8a &&
     ../libgpg-error-1.61/configure --host=aarch64-linux-android --prefix="$PREFIX" \
         --enable-static --disable-shared --with-pic \
         --disable-doc --disable-nls --disable-languages --disable-tests \
         --disable-threads --enable-install-gpg-error-config &&
     make -j"$(nproc)" && make install)

    rm -rf build-gcrypt-arm64-v8a && mkdir build-gcrypt-arm64-v8a
    (cd build-gcrypt-arm64-v8a &&
     ../libgcrypt-1.12.2/configure --host=aarch64-linux-android --prefix="$PREFIX" \
         --enable-static --disable-shared --with-pic --disable-doc \
         --with-libgpg-error-prefix="$PREFIX" \
         --disable-arm-crypto-support &&
     make -j"$(nproc)" && make install)

    # libaacs
    cd "$LIBAACS"
    ./bootstrap                     # git checkout only
    rm -rf build-arm64-v8a && mkdir build-arm64-v8a && cd build-arm64-v8a

    export PKG_CONFIG_LIBDIR=$PREFIX/lib/pkgconfig
    export PKG_CONFIG_PATH= PKG_CONFIG_SYSROOT_DIR=
    export PKG_CONFIG="pkg-config --static"

    ../configure --host=aarch64-linux-android --prefix=/ \
                 --disable-static --enable-shared \
                 --with-libgcrypt-prefix="$PREFIX" \
                 CFLAGS="-O2 -fPIC" \
                 LDFLAGS="-L$PREFIX/lib -Wl,--exclude-libs,ALL"

    make -j"$(nproc)"

and the same for the other ABIs, skipping the download, with these names
changed — the ABI in `PREFIX` and in the build directories, the CC prefix,
`--host`, and the last libgcrypt option, which follows VLC's settings for
these targets:

| ABI | CC prefix | `--host` | last libgcrypt option |
| --- | --- | --- | --- |
| `arm64-v8a` | `aarch64-linux-android` | `aarch64-linux-android` | `--disable-arm-crypto-support` |
| `armeabi-v7a` | `armv7a-linux-androideabi` | `arm-linux-androideabi` | none |
| `x86_64` | `x86_64-linux-android` | `x86_64-linux-android` | `ac_cv_sys_symbol_underscore=no` |
| `x86` | `i686-linux-android` | `i686-linux-android` | `ac_cv_sys_symbol_underscore=no` |

libgpg-error and libgcrypt are built once per ABI; rebuilding libaacs
afterwards only needs the libaacs part.

## Building the APK

    export ANDROID_SDK=/path/to/android-sdk
    export LIBAACS=/path/to/libaacs
    ./build-apk-android.sh

`ANDROID_HOME` is accepted in place of `ANDROID_SDK`.

It reads each ABI from `$LIBAACS/build-<abi>/.libs`, where a plain `make`
leaves the library, and packages what it finds, stripping it on the way in.
The result is `out/libaacs-provider.apk`.

| Variable | Default | |
| --- | --- | --- |
| `ANDROID_SDK` | `$ANDROID_HOME` | required |
| `LIBAACS` | — | required; holds the `build-<abi>` directories |
| `OUT` | `out/` | where the APK is written |
| `MANIFEST` | `AndroidManifest.xml` | |
| `MIN_SDK` | 23 | |
| `TARGET_SDK` | 35 | |
| `VERSION_CODE` | 1 | must increase with every published build |
| `VERSION_NAME` | 0.11.1 | the libaacs version packaged; bump with it |
| `KEYSTORE` | `~/.android/debug.keystore` | see below |
| `KEY_ALIAS` | `androiddebugkey` | |
| `KEYSTORE_PASS` | `android` | |
| `KEY_PASS` | `$KEYSTORE_PASS` | |
| `BUILD_TOOLS` | latest installed | 35 or later |
| `ANDROID_JAR` | latest installed platform | |
| `STRIP` | `llvm-strip` if on `PATH` | skipped if neither is found |
| `READELF` | `readelf` | the NDK's `llvm-readelf` also works |

Every check the script makes is there because the failure it catches is
silent: a misaligned or compressed entry produces an APK that builds,
installs, and looks exactly right until an application tries to open the
library.