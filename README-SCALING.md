# TigerVNC 1.16.2 + client-side scaling (Windows viewer) — unofficial

This branch is **TigerVNC 1.16.2 with one added feature**: the Windows `vncviewer`
can shrink the remote desktop to fit its window. Nothing else is changed.

> **Unofficial.** This is not a TigerVNC release and is not affiliated with or
> endorsed by the TigerVNC project. For the real thing, go to
> <https://github.com/TigerVNC/tigervnc>.

## Why

Connecting from a Windows laptop to a Mac with a Retina display (macOS Screen
Sharing) gives a framebuffer far larger than the laptop screen. The stock 1.16.2
viewer has no scaling option, so you only see about a quarter of the Mac screen
and have to pan around with the mouse.

## What it does

- New option **`ScaleToFit`** (default **on**, saved with your other settings).
  When the remote screen is larger than the window, it is scaled **down** to fit,
  keeping the aspect ratio. It never scales up.
- Toggle it from the **F8 menu → "Scale to window"**.
- Mouse pointer positions are mapped back to remote coordinates, so clicks land in
  the right place.
- Drawing uses Win32 `StretchBlt` with `HALFTONE`.
- **Windows only.** On Linux and macOS the code is not compiled in and the viewer
  behaves exactly like stock 1.16.2.

## ⚠️ Read before using

- **AI-written code.** The patch was written with an AI coding assistant (Claude,
  by Anthropic) and reviewed and tested by a human. The TigerVNC project does not
  accept LLM-generated contributions, so this has **not** been submitted upstream
  and will not be merged there. It lives here as a separate fork.
- **Limited testing.** Tested on Windows connecting to macOS Screen Sharing (Apple
  login). Not tested against other VNC servers, multi-monitor setups or
  high-DPI Windows scaling. Bugs are possible.
- **The `.exe` is unsigned.** Windows SmartScreen will probably warn on first run
  ("More info → Run anyway"). Check the SHA-256 in the release notes before
  running it. If you would rather not trust a binary, build it yourself (below).
- **No warranty.** See the licence.

## Downloads

See **Releases** on this repository:

- `vncviewer64-1.16.2-scale.exe` — Windows x64 viewer, single file, no installer
- `client-scaling-1.16.2.patch` — the change as a patch against the `v1.16.2` tag
- `SHA256SUMS.txt`

## Source

- Code: this branch, `client-scaling-1.16.2` — one commit on top of tag `v1.16.2`.
- The same change as a patch: `client-scaling-1.16.2.patch`
  (8 files, +238 / −17; touches only `vncviewer/`).

## How the release `.exe` was built

Cross-compiled on macOS with MinGW-w64, everything statically linked so the exe
depends only on Windows system DLLs:

- Toolchain: Homebrew `mingw-w64` 14.0.0 (GCC 16.2), x86_64
- Static libraries (from MSYS2 `mingw64` packages): FLTK 1.3.11, libjpeg-turbo 3.2.1,
  pixman 0.46.4, nettle 3.10.2, GMP 6.3.0, zlib 1.4
- CMake options: `-DENABLE_NLS=OFF -DENABLE_GNUTLS=OFF -DENABLE_NETTLE=ON -DENABLE_H264=ON`
- Link flags: `-static -static-libgcc -static-libstdc++ -s`

GnuTLS is off, so TLS-based security types are not available. Apple's DH login
(security type 30, used by macOS Screen Sharing) is included via nettle.

Building natively on Windows with MSYS2 using the normal TigerVNC instructions
should also work; just apply the patch first.

## Licence

TigerVNC is licensed under the **GNU General Public License, version 2 or later**
(see `LICENCE.TXT`). This modified version is distributed under the same licence.
The complete corresponding source is this branch (or the `v1.16.2` tag plus the
patch).
