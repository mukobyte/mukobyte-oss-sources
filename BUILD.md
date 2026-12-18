# Building

Host used: Linux x86_64. Target ABI: `arm64-v8a`.

Tools: Android NDK 29.0.14206865, Android SDK platform 36, CMake 4.1.2, Meson,
Ninja, pkg-config, Python 3, nasm, autotools.

```sh
mkdir work && cd work
tar xf ../sources/libmpv-android-1.0.0-buildscripts.tar.xz      # creates buildscripts/
mkdir -p buildscripts/deps
for f in ../sources/*.tar.xz; do
  case "$f" in *buildscripts*) continue;; esac
  tar xf "$f" -C buildscripts/deps
done
cd buildscripts
./download.sh        # installs the SDK/NDK; the sources are already in deps/
./build.sh --arch arm64 mpv
```

The resulting shared libraries are in `prefix/arm64/lib`. They are stripped with
`llvm-strip` before being packaged into the app.

To use a modified library, replace the corresponding `.so` file in the
`lib/arm64-v8a/` folder of the APK and re-sign the APK with your own key
(for example with `apksigner`).
