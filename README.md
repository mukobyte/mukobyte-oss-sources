# mukobyte-oss-sources

Source code of the open source native libraries used by the Android apps
**Gallery by Mukobyte** and **Video Player by Mukobyte**, published to meet the
requirements of the GNU Lesser General Public License (LGPL).

This repository contains **only third-party open source code**, the build scripts
used to compile it and the changes made to those scripts. The source code of the
Mukobyte apps themselves is not part of this repository.

## What is included

| Component | Version | Licence |
|---|---|---|
| FFmpeg | 8.1 | LGPL 3.0 or later (built with `--enable-version3`, without `--enable-gpl`) |
| mpv (libmpv) | 0.41.0 | LGPL 2.1 or later (built with `-Dgpl=false`) |
| libplacebo | 7.360.1 | LGPL 2.1 or later |
| FriBidi | 1.0.16 | LGPL 2.1 or later |
| libass | 0.17.4 | ISC |
| HarfBuzz | 14.1.0 | Old MIT |
| FreeType | 2.14.3 | FreeType License (FTL) |
| Fontconfig | 2.17.1 | MIT-style |
| libunibreak | 6.1 | zlib |
| libxml2 | 2.15.2 | MIT |
| dav1d | 1.5.3 | BSD 2-Clause |
| Mbed TLS | 3.6.6 | Apache 2.0 |
| Lua | 5.2.4 | MIT |
| libmpv-android (JNI wrapper and build scripts) | 1.0.0 | MIT |

`sources/` holds the exact source trees used for the build (one `.tar.xz` per
component). `sources/libmpv-android-1.0.0-buildscripts.tar.xz` holds the libmpv-android
1.0.0 JNI wrapper and build scripts, with the change in
`patches/libmpv-lgpl-build.patch` already applied. Each source archive
contains the component's own licence files; common licence texts are in `LICENSES/`.

## Changes

The only change is in the build configuration (`patches/libmpv-lgpl-build.patch`):

- FFmpeg is configured without `--enable-gpl`, so only LGPL code is built, and with
  the audio filters `aresample, aformat, format, scale, null, anull, volume,
  equalizer, acompressor, alimiter` enabled.
- mpv is configured with `-Dgpl=false`.

No source file of any library was modified.

## Building and replacing the libraries

See [BUILD.md](BUILD.md). The apps load these libraries as separate shared
libraries (`libavcodec.so`, `libavformat.so`, `libavutil.so`, `libavfilter.so`,
`libswscale.so`, `libswresample.so`, `libavdevice.so`, `libmpv.so`), so a modified,
interface-compatible build can be used in their place.

## Versions

| App version | Libraries |
|---|---|
| Gallery by Mukobyte 1.0.0 (build 60) | this tree |
| Video Player by Mukobyte 1.0.0 (build 67) | this tree |

Contact: mukobyte@proton.me
