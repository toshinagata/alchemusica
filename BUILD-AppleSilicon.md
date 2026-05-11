# Building Alchemusica natively on Apple Silicon

This document describes how to build a native `arm64` Alchemusica binary on
Apple Silicon Macs. The project source itself is already arm64-clean (no inline
assembly, no x86 intrinsics, no prebuilt Intel-only binaries); the only piece
that needs attention is the embedded Ruby 2.0.0 static library that
Alchemusica links against.

Tested with Xcode 26.4.1 on macOS Darwin 25 / Apple Silicon.

## 1. Prerequisites

- Apple Silicon Mac running macOS 11.0 or later
- Xcode 14 or later (this document was verified with Xcode 26.4.1)
- Command-line tools: `curl`, `tar`, `make`, `clang` (installed with Xcode)

Run `sudo xcodebuild -runFirstLaunch` once after upgrading Xcode if you see
`IDESimulatorFoundation` plug-in loading errors.

## 2. Build Ruby 2.0.0-p353 as an arm64 static library

The Xcode project links statically against `libruby-static.a` built from
Ruby 2.0.0-p353. Ruby 2.0.0 predates Apple Silicon, so two small adjustments
are required before configuring.

### 2.1. Fetch and lay out the source

```bash
mkdir -p $(dirname "$PROJECT_DIR")/wxMyProjects
cd $(dirname "$PROJECT_DIR")/wxMyProjects
curl -L -O https://cache.ruby-lang.org/pub/ruby/2.0/ruby-2.0.0-p353.tar.gz
tar xzf ruby-2.0.0-p353.tar.gz
mv ruby-2.0.0-p353 ruby-2.0.0-p353-src
mkdir -p ruby-2.0.0-p353/build-osx
cd ruby-2.0.0-p353-src
```

`$PROJECT_DIR` refers to the directory that contains
`Alchemusica.xcodeproj`. The Xcode project expects the Ruby build output
under `$(PROJECT_DIR)/../wxMyProjects/ruby-2.0.0-p353/build-osx/`.

### 2.2. Refresh `config.sub` / `config.guess`

The autotools helpers bundled with Ruby 2.0.0 (from 2013) do not recognise
`arm64-apple-darwin`. Replace them with the current GNU versions:

```bash
cd tool
curl -fsSL -o config.sub  https://git.savannah.gnu.org/cgit/config.git/plain/config.sub
curl -fsSL -o config.guess https://git.savannah.gnu.org/cgit/config.git/plain/config.guess
chmod +x config.sub config.guess
cd ..
```

### 2.3. Teach `configure` about arm64

Ruby 2.0.0's `configure` detects the real target CPU on Darwin via CPP
defines, but it only checks `__x86_64__`, `__i386__`, `__ppc__`, and
`__ppc64__`. Apply this patch so it also recognises `__arm64__` /
`__aarch64__`:

```diff
--- a/configure
+++ b/configure
@@ -5211,6 +5211,9 @@
 #ifdef __ppc64__
 "processor-name=powerpc64"
 #endif
+#if defined(__arm64__) || defined(__aarch64__)
+"processor-name=arm64"
+#endif
 EOF
 	    sed -n 's/^"processor-name=\(.*\)"/\1/p'`
```

Without this patch the `target_cpu` variable ends up empty and the build
fails with `target arch(s) has changed from nothing to ...`.

### 2.4. Configure, build, install

```bash
./configure \
  --prefix="$(pwd)/../ruby-2.0.0-p353/build-osx" \
  --disable-shared \
  --disable-install-doc \
  --with-out-ext=openssl,readline,psych,zlib,fiddle,gdbm,dbm,curses,tk,bigdecimal \
  CC=clang \
  CFLAGS="-arch arm64 -O2 -fno-common -Wno-error=implicit-function-declaration -Wno-error=int-conversion -Wno-error=incompatible-function-pointer-types -mmacosx-version-min=11.0" \
  LDFLAGS="-arch arm64 -mmacosx-version-min=11.0" \
  optflags="-O2"

make -j"$(sysctl -n hw.ncpu)"
make install
```

Optional Ruby standard-library extensions are disabled because Alchemusica
embeds Ruby purely as a scripting engine and does not call into OpenSSL,
psych, etc. Excluding them avoids dependencies on Homebrew headers and
silences a class of build-time warnings.

`-mmacosx-version-min=11.0` matches the deployment target of the main
Alchemusica target and prevents `ld` from emitting
`object file ... was built for newer 'macOS' version ...` warnings during
the final link.

Verify the result:

```bash
lipo -archs ../ruby-2.0.0-p353/build-osx/lib/libruby-static.a   # expect: arm64
```

### 2.5. Compatibility symlink for the include directory

The Xcode project hard-codes the architecture-specific include subdirectory
name (`x86_64-darwin21.6.0`). Rather than editing that path for every
machine, create a symbolic link to the actual arm64 include directory:

```bash
cd ../ruby-2.0.0-p353/build-osx/include/ruby-2.0.0
ARM64_DIR=$(ls -d arm64-darwin* | head -1)
ln -sfn "$ARM64_DIR" x86_64-darwin21.6.0
```

This keeps the Xcode project file portable across Xcode/macOS versions.

## 3. Build Alchemusica

```bash
cd "$PROJECT_DIR"   # the directory with Alchemusica.xcodeproj
xcodebuild \
  -project Alchemusica.xcodeproj \
  -target Alchemusica \
  -configuration Deployment \
  ARCHS=arm64 \
  ONLY_ACTIVE_ARCH=NO \
  MACOSX_DEPLOYMENT_TARGET=11.0 \
  CODE_SIGN_IDENTITY="-" \
  build
```

The resulting bundle is at `build/Deployment/Alchemusica.app`.

`CODE_SIGN_IDENTITY="-"` produces an ad-hoc signature, which is enough to
launch the app locally on Apple Silicon without Gatekeeper warnings on the
build machine. Distribute-ready signing (Developer ID + notarization) is
outside the scope of this document.

## 4. Install

```bash
cp -R build/Deployment/Alchemusica.app /Applications/
xattr -dr com.apple.quarantine /Applications/Alchemusica.app 2>/dev/null || true
```

## 5. Verify a native arm64 run

```bash
open /Applications/Alchemusica.app
sleep 2
PID=$(pgrep -f "Alchemusica.app/Contents/MacOS/Alchemusica" | head -1)
vmmap "$PID" | grep "Code Type"   # expect: Code Type:       ARM64
```

`Code Type: ARM64` confirms the process is running natively without Rosetta
translation.

## 6. Notes

- The single change inside the Alchemusica repository required for the
  native build is raising `MACOSX_DEPLOYMENT_TARGET` from `10.9` to `11.0`
  in the three configurations of the main `Alchemusica` target. macOS does
  not support `arm64` below 11.0, so the previous value would silently drop
  the `arm64` slice.
- The `Alchemusica-Legacy` target is untouched and remains configured for
  10.6 / `x86_64`; it has its own Ruby search paths under `build-osx106/`.
- Once the Ruby tree exists at the expected location, subsequent builds
  can be driven straight from Xcode (Product → Build with the
  `Alchemusica` scheme on `Deployment`).
