# Package set 0.2: how it was built

Development packages for the next NimbleZero version (the 0.2 line). From this set on,
every package has its own version (`0.2.N`): a package is published again only when its
contents changed, and devices download only what changed.

- Built with Buildroot 2026.02.3 plus the changes in `buildroot-patches/`, from the
  NimbleZero source tree, configuration `nz_full_defconfig` (full configuration as used:
  `buildroot.config`), with the option changes in `external.mk`.
- One build is cut into a base image and these packages by `make-packages.py` according
  to `groups.conf`; `provided.map` gives the Debian package names a library stands for.
- Every package and its licence: `licence-manifest.csv`; all licence texts:
  `licences.tar.gz`.
- Source code: unless listed here, the package versions are those of NimbleZero v0.1.0,
  whose complete source archive is attached to the v0.1.0 release
  (https://github.com/djkaos81/NimbleZero/releases/tag/v0.1.0). New or changed, with their
  sources (and the patches applied) in `sources-added/`:
  - as in set 0.2.0~dev3: ffmpeg 7.1.5, libidn2 2.3.8, Lua 5.4.8, PipeWire 1.2.8,
    WirePlumber 0.5.10;
  - new in 0.2: fmt 10.1.1, pygame 2.6.1, Python cryptography 46.0.3 and bcrypt 5.0.0
    (each archive includes the Rust crates it was built with), cffi 2.0.0,
    pycparser 2.23, Droid Sans Fallback (Debian's fonts-android 8.1.0r7 archive),
    Noto Sans CJK 2.004 (unmodified upstream font files; see the README there).
  - added 2026-11-23 (compatibility phase 3): Python 3.13.16 (Debian 13 has Python 3.13;
    `buildroot-patches/0003` replaces Buildroot's 3.14), alsa-plugins, libusb, libuv,
    yaml-cpp, mpg123, libopenmpt, cJSON, c-ares, and the Python modules serial, spidev,
    smbus2, pyudev, netifaces, aiohttp with what it needs, websockets, websocket-client,
    zeroconf, mutagen, pip, setuptools. iproute2 is listed because it is in the base
    system from this build on.
  - added 2026-11-27 (Media Player 0.5: chip music), **built outside the Buildroot build**:
    game-music-emu (libgme) 0.6.5 and libsidplayfp 2.16.1, packages `nz-lib-libgme` and
    `nz-lib-libsidplayfp`. They were compiled with the NimbleZero SDK's compiler by
    `sources-added/nimblezero-music-libs/build-music-libs.sh`, which also writes the
    packages (`nz-pack.py`: the control fields and NZ-Digest of `make-packages.py`); the
    build is reproducible (same digests). `make-packages.py` does not know these two:
    when it writes this set again, their entries in `Packages` and their `.deb` files
    must be carried over (or the libraries added to the Buildroot build).
  - **rebuilt 2026-11-28 (phase 4), all packages from one clean build** with the
    Bootlin bleeding-edge toolchain 2025.08-1 (gcc 15.1, glibc 2.41). libgme and
    libsidplayfp are Buildroot packages from this date on (same versions; their
    definitions are in `sources-added/nimblezero-package-definitions/`).
  - 2026-11-28, later: `nz-lib-libgme` 0.2.3 plays VGM files with YM2413 music (Sega
    Master System FM, MSX). The release's YM2413 emulator is a stub that refuses them;
    `nimblezero-package-definitions/libgme/0001-Ym2413_Emu-emulate-the-YM2413-with-emu2413.patch`
    drives the emu2413 core (MIT) that libgme already includes for the NES VRC7. This one
    package was built outside the Buildroot tree with the same toolchain (Bootlin
    2025.08-1) and Buildroot's flags; the next Buildroot build of the set must have the patch.
  - 2026-11-28, later still: `nz-lib-libgme` 0.2.4 adds `gme_voice_levels()` (patch
    `0002-gme_voice_levels-voice-meters-for-SPC-VGM-and-GYM.patch`), for the voice meters
    of the Media Player 0.5.6: how loud each voice of an SPC, VGM or GYM has been since the
    last call. Built the same way as 0.2.3; the next Buildroot build needs both patches.
  - 2026-11-28, evening: `nz-lib-libgme` 0.2.5 plays VGM files of MSX music, which use the
    AY-3-8910 and the Konami SCC (patch `0003-Vgm_Emu-AY-3-8910-and-Konami-SCC.patch`: the
    KSS player's emulators of the two chips; such files played silence before). Built the
    same way; the next Buildroot build needs all three patches.
  - 2026-11-28, later: `nz-lib-libgme` 0.2.6 plays VGM files of the Yamaha FM chips of arcade
    boards and computers (YM2151, YM2203, YM2608, YM2610/B, YM3526, YM3812, Y8950, YMF262)
    with ymfm (BSD-3-Clause, Aaron Giles): patch `0004-Vgm_Emu-Yamaha-FM-chips-by-ymfm.patch`.
    ymfm is a new definition, `nimblezero-package-definitions/ymfm/` (sources only, git
    commit 81aec25, its own patch for muting and peaks; source in `sources-added/ymfm-81aec25`);
    libgme depends on it and copies its sources into `gme/ext/ymfm` before configuring.
    For the next Buildroot build: the external tree's Config.in must source
    `package/ymfm/Config.in`, and `ymfm.hash` (not written yet: the git tarball is made by
    Buildroot) needs the hash of that tarball and of `LICENSE`
    (sha256 2d2e9213c170a9866c616fa85b6da993a6724e10befc61f468ed9bfb84c4691c).
    libvgm was considered instead and not used: its own code has no licence.
  - 2026-11-29: `nz-lib-xsf` 0.2.1 (libnzxsf.so.1, nz-lib-xsf 1.0.1): PSF, PSF2, 2SF, GSF and
    USF music for the Media Player (its package depends on `libnzxsf1`). NimbleZero's own
    library of the Audacious psf/xsf engines, viogsf, lazyusf2 and psflib; built outside the
    Buildroot build with the set's toolchain. Source and build steps:
    `sources-added/nz-lib-xsf-1.0.1/` (no Buildroot definition yet). A later make-packages
    run must carry it over, or a Buildroot definition be written from BUILD.txt.
    **The sources of the 124 packages that are new or changed on this date are not in
    this directory** (631 MB; one archive is over GitHub's file limit for repositories):
    they are two release assets of the release `sources-0.2` of this repository, each
    package complete in one of them: `nimblezero-0.2-sources-2026-11-28-part1.tar`
    (SHA-256 `b458fe8a0f044ab8e4e2e39f1fd21cb199d49bdab39e3092389fb5786684e43c`) and
    `nimblezero-0.2-sources-2026-11-28-part2.tar`
    (SHA-256 `c00f2f21803b6fd9b289572a285d00ab35398db6a9030c35b6a4dd2cf07e57af`):
    https://github.com/djkaos81/nimblezero-dependencies/releases/tag/sources-0.2
    New: BlueZ 5.79, D-Bus, dbus-python, PyGObject and gobject-introspection, bleak,
    libcamera (Raspberry Pi's fork 0.8.0+rpt20261104, `buildroot-patches/0004`),
    rpicam-apps 1.15.0, picamera2 0.3.39, OpenCV 4.13, Boost, mpv 0.40, GStreamer 1.24
    with base, good and libav plugins, SDL2_mixer 2.8.1, SoX, FluidSynth, PortAudio,
    librtlsdr, rtl_433, HackRF, FFTW, tcpdump, nmap, arp-scan, nftables, ebtables,
    bridge-utils, wireless_tools, lldpd, dnsmasq, Wireshark, scapy, aircrack-ng, reaver,
    hcxtools, hcxdumptool, libgpiod 2, gpiod, RPi.GPIO, gpiozero, OpenSSH (client),
    tmux, git, dosfstools, acl, libcap, fbset, dtc, usb_modeswitch, sshpass, kbd,
    Tesseract with English, ZBar, yt-dlp, PyMuPDF, Noto Color Emoji (Debian's
    fonts-noto-color-emoji 2.051 archive, unmodified font), Python modules (PyYAML,
    psutil, wcwidth, h2, h11, aiofiles, cachetools, jsonschema, markdown-it, pypinyin
    and what they need) and the libraries these need; the full list with versions is
    the archives' `sources/` directories, licences are in `licence-manifest.csv`.
    `licence-manifest.csv`, `licences.tar.gz`, `buildroot.config` and the other build
    files here describe the build of 2026-11-28.
- 2026-11-30: `nz-pipewire-bluetooth` 0.2.1, Bluetooth audio for PipeWire: PipeWire's
  Bluetooth plugin (from PipeWire 1.2.8 as above, built with SBC), SBC 2.1 (new, source in
  `sources-added/sbc-2.1`), and NimbleZero's WirePlumber setting and volume follower
  (`nimblezero-package-definitions/nz-pipewire-conf/files/`). From a build of the same
  tree as 2026-11-28 with SBC added (`buildroot.config`, `groups.conf` updated); the other
  packages of that build were unchanged and are not republished.
- How NimbleZero builds the packages that are not in Buildroot (fonts, pygame, PipeWire
  start-up): `sources-added/nimblezero-package-definitions/`.
- NimbleZero's own files in these packages (start script and settings for PipeWire,
  Snake) are GPL-2.0; their source is the files themselves, or `sdk/examples/snake.c` in
  the NimbleZero repository.
- The Rust compiler used on the build machine (Rust 1.88.0, pre-built) is not part of any
  package.
