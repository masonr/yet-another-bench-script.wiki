# Precompiled Binaries

## In short

YABS ships as one bash script with zero dependencies, but fio and iperf3 still have to come from somewhere. They are downloaded at runtime as fully static, musl-built binaries from the project's GitHub Releases — one per CPU architecture — verified against the release's SHA-256 manifest before they are allowed to execute, and they run on essentially any Linux userland, old or new, glibc or not. If you already have fio/iperf3 installed, YABS uses yours instead (unless you pass `-b`).

## For everyone: the trust model, honestly

Piping a script to bash is already an act of trust, and the `bin/README` has said so plainly since 2020: *"there is a security risk to your machine and its contents by running this script since, after all, this is just a script on the internet. You'll simply have to have confidence that I don't have malicious intent and am semi-competent at writing a bash script."* What you're trusting:

- **The maintainer** — the script, the release assets, and the workflows are all public and reviewable.
- **GitHub Actions** — the binaries are built by public CI workflows from public upstream source, not uploaded by hand. Each release attaches the exact upstream source tarball, SHA-256 checksums, and a VirusTotal scan table. The workflows pin their actions, container image, toolchains, libaio, and upstream source by hash or digest.
- **Your own packages**, optionally — if `fio`/`iperf3` are installed from your distro, YABS prefers them. `-b` does the opposite: forces the repo binaries even when local ones exist.

The important runtime mitigation, added in December 2026 ([#137](https://github.com/masonr/yet-another-bench-script/issues/137)/[#139](https://github.com/masonr/yet-another-bench-script/pull/139)), is that `yabs.sh` no longer treats a non-empty download as sufficient. Before `chmod +x`, it downloads `fio-checksums.sha256` or `iperf3-checksums.sha256` from the *same release tag* and compares the binary's SHA-256 hash with the manifest entry. A missing manifest, missing entry, mismatched hash, or missing hash tool all fail closed: the binary is deleted, fio falls back to dd, and iperf3 is skipped. The check uses `sha256sum`, `shasum`, or `openssl` — no new dependency such as `jq`.

Be precise about what that does and does not prove. Because the manifest and binary come from the same release, runtime verification catches truncation, corruption, and replacement of an individual asset inconsistent with the manifest. It cannot catch a fully compromised release in which both were replaced together; the hardened build pipeline is the mitigation for that upstream side. The residual trust — that the maintainer's GitHub account, workflow inputs, and CI secrets aren't compromised — is the same trust you extend to any project's release artifacts, but it is now much more explicit.

To eliminate the download entirely: install `fio` and `iperf3` from your package manager first.

## Why static, prebuilt binaries at all

The design goals (script header comment): "not require any dependencies - either compiled or installed - nor admin privileges to run." In the project's own words from the Jan 2020 LowEndSpirit thread, pre-requisites kill adoption: *"much of bench.sh/nench.sh's success is that you can simply run the one-liner and not have to worry about anything being installed prior."*

Static binaries specifically solve three problems:

- **Parsable, standardized output** — same fio/iperf3 version and flags everywhere, so a terse field or an error string means the same thing on every host.
- **No libc version dependency** — early fio builds kept failing: compiled on a 4.15 kernel they wouldn't run on 2.6, and vice versa ("Issues seem to be coming from the libaio and libc6 libraries"). Building statically on an old base (Debian 7 → then Holy Build Box → now musl) fixed it: *"working on every vps+dedi I've tested so far (even an ancient cociu VM)"*.
- **32-bit and ARM coverage** — no reliance on the distro having packages at all.

### What "static" and "musl" buy you

A normal Linux binary expects to find its libraries (`libc.so`, `libaio.so`, ...) on the system at runtime, and subtly different versions of glibc break binaries built elsewhere — exactly what killed the early fio attempts. A **static** binary has every library compiled in; it needs *nothing* from the host beyond the kernel's syscall interface. And **musl** (the alternative libc used here) is deliberately small and static-linking-friendly — glibc static linking is famously half-broken (NSS, locale, getaddrinfo), musl's just works. Result: the same `fio_x64` runs on an old CentOS box, a current Debian, and an Alpine container with no glibc at all.

Local binaries have been *preferred* when present since Feb 2020 (v2020-02-10) to smooth over edge-case incompatibilities; `-b` (Nov 2021, [#27](https://github.com/masonr/yet-another-bench-script/issues/27)) forces the repo ones for consistency.

## Where the binaries live

Nothing binary is committed to the repo anymore (they were moved out in Sep 2026). Assets are GitHub Releases:

| Release tag | Assets | Contents |
|---|---|---|
| `fio-<ver>` (e.g. `fio-3.42`) | `fio_x64`, `fio_x86`, `fio_aarch64`, `fio_arm`, `fio_riscv64`, `fio-checksums.sha256`, upstream `fio-<ver>.tar.gz` | Static fio + SHA-256 checksums + the exact source (fio is GPL-2.0 — distributing binaries requires offering source) |
| `iperf3-<ver>` (e.g. `iperf3-3.21`) | `iperf3_<arch>` ×5, `iperf3-checksums.sha256`, `iperf-<ver>.tar.gz` | Same shape; iperf3 is BSD-3-Clause |
| `toolchains` | `<triplet>-cross.tgz` + `NOTICE.txt` | Mirrors of the musl.cc cross toolchains — musl.cc blocks GitHub Actions IPs, so CI fetches only the pinned-hash mirror; the manual build script keeps musl.cc as a fallback |

Each release body embeds the VirusTotal scan table (per-binary status, engine counts, and a link to the full VT report).

### How yabs.sh finds them

At startup (only if fio or iperf tests aren't skipped):

1. Fetch `https://github.com/masonr/yet-another-bench-script/releases.atom`.
2. Find the first `fio-X.Y`/`iperf3-X.Y`-looking tag. Since December 2026 the extraction accepts an optional patch component (`X.Y.Z`) — necessary because tags such as `iperf3-3.22.1` exist.
3. Accept the candidate only if the *whole* tag matches `^fio-[0-9]+\.[0-9]+(\.[0-9]+)?$` or the iperf3 equivalent. On a feed failure or an unexpected tag, keep the pins compiled into the script: `FIO_BIN_TAG="fio-3.42"`, `IPERF_BIN_TAG="iperf3-3.21"`.

Download then happens per-arch:

```bash
# curl path (wget -T 5 -t 5 -w 0 equivalent otherwise)
curl -sfL --connect-timeout 5 --retry 5 --retry-delay 0 \
  "https://github.com/masonr/yet-another-bench-script/releases/download/$FIO_BIN_TAG/fio_$ARCH" \
  -o "$DISK_PATH/fio"
```

Before execution, `verify_bin` fetches the matching manifest from the same tag, extracts the exact asset's expected hash, and hashes the downloaded file with `sha256sum` → `shasum` → `openssl`, whichever exists first:

```bash
https://github.com/masonr/yet-another-bench-script/releases/download/$FIO_BIN_TAG/fio-checksums.sha256
```

The binary is deleted and never run if the manifest or entry is missing, the hashes differ, or no hash tool exists. An empty/missing download triggers `Fio binary download failed. Running dd test as fallback....` or `iperf3 binary download failed. Skipping iperf network tests...`; a verification failure triggers the same fallback/skip with `verification failed (<reason>)` in the message.

One pre-existing portability caveat became explicit when this was implemented: the binary download's wget path uses GNU-wget-only `-t`/`-w` options, which BusyBox `wget` does not accept. On a stock curl-less Alpine/BusyBox system the binary download itself therefore fails before verification; install `curl` or distro `fio`/`iperf3` to get the normal path. (The checksum manifest fetch uses only BusyBox-compatible wget flags.)

### Which binary actually runs

| Situation | fio / iperf3 used |
|---|---|
| installed on PATH, no `-b` | the local package |
| installed on PATH, `-b` given | the repo binary |
| not installed | the repo binary |
| repo download fails | dd fallback (fio) / section skipped (iperf3) |
| repo binary fails SHA-256 verification | binary deleted; dd fallback (fio) / section skipped (iperf3) |

## The build recipe

Canonical path: the GitHub Actions workflows (see [GitHub Actions Automation](GitHub-Actions-Automation)). Manual path: `bin/cross-compile.sh` inside Holy Build Box — the same compile recipe, driven by `ARCH`/`CROSS`/`HOST` env vars. The workflow uses a digest-pinned image; the manual examples conventionally use the movable `latest` tag:

```bash
# x86_64 (also plain bin/compile.sh for a native build)
docker run -t -i --rm -v `pwd`:/io phusion/holy-build-box-64:latest bash /io/compile.sh

# cross-compile, e.g. aarch64:
docker run -t -i --rm -v `pwd`:/io \
  --env ARCH=aarch64 --env CROSS=aarch64-linux-musl --env HOST=aarch64-linux-gnu \
  phusion/holy-build-box-64:latest bash /io/cross-compile.sh
```

`bin/compile.sh` is the same recipe minus the cross pieces — a native x86_64 build that produces `fio_x64`/`iperf3_x64`. `bin/cross-compile.sh` generalises it via the three env vars. The workflows embed a close copy in a heredoc rather than calling these files: the manual scripts pin the currently shipped source versions and keep a musl.cc fallback, while the workflows use the latest upstream version, hash the source once in `check-release`, remove the musl.cc fallback, and carry per-matrix toolchain hashes. The two copies therefore still have to be kept in sync by hand — and the workflow copy is what actually produces the published assets.

Matrix mapping (`CROSS` = musl.cc toolchain prefix, `HOST` = the `--host` triplet for autotools):

| `ARCH` | `CROSS` | `HOST` |
|---|---|---|
| `x64` | `x86_64-linux-musl` | `x86_64-linux-musl` |
| `x86` | `i686-linux-musl` | `i686-linux-musl` |
| `aarch64` | `aarch64-linux-musl` | `aarch64-linux-gnu` |
| `arm` | `arm-linux-musleabihf` | `arm-linux-gnueabihf` |
| `riscv64` | `riscv64-linux-musl` | `riscv64-linux-gnu` |

### Step-by-step, with the "why"

| Step | What it does | Why |
|---|---|---|
| `source /hbb/activate` | Enter the Holy Build Box environment | HBB ([Phusion](https://github.com/phusion/holy-build-box)) is a CentOS-based container purpose-built for producing maximally-portable Linux binaries; historically the fix for the libc6/kernel compatibility saga. |
| Remove `CentOS-*.repo` files | Deletes obsolete repo definitions | The base image's repos point at dead URLs; `yum` must work to install tools. |
| `yum install yum-plugin-ovl xz` | Overlay-FS fix + `xz` for tarballs | `yum-plugin-ovl` makes yum work on Docker's overlay filesystem. |
| Download `<CROSS>-cross.tgz`, then `sha256sum -c` | musl cross toolchain from the repo's `toolchains` release, verified against a per-arch pinned hash before extraction | musl.cc blocks GitHub Actions IP ranges, so the mirror is the CI source. The manual script keeps musl.cc as a fallback; the workflow does not. musl is a small libc designed for static linking — the resulting binaries need *no* system libraries at all, so glibc version differences vanish. |
| Download and build `libaio 0.3.113`, `ENABLE_SHARED=0` | Tarball fetched over HTTPS, hash-checked, then static libaio installed into `/hbb_exe` | fio's `libaio` engine needs it; only the static lib is wanted for a fully static binary. Hash-pinning prevents a silently swapped build input. |
| `source /hbb_exe/activate` | Switch to HBB's exe-build env (picks up the just-installed libs) | |
| Download the upstream fio/iperf source tarball, then `sha256sum -c` | Workflow legs verify against the hash computed once in `check-release`; manual scripts verify against their pinned version hashes | Guarantees every architecture — and the source tarball attached to the release — was built from the same bytes. |
| `sed -i '/#include <linux\/prctl.h>/d' backend.c` | Drop the kernel-header include from fio ≥3.42 | fio 3.42+ includes both `linux/prctl.h` and `sys/prctl.h`, redefining `struct prctl_mm_map` under musl. Harmless on glibc too. |
| `CC=<cross>-gcc ./configure --disable-native --build-static` | fio configure | `--disable-native`: no `-march=native` — a native-built fio crashed with illegal instructions on QEMU CPUs in 2020 ([issue #3](https://github.com/masonr/yet-another-bench-script/issues/3)); the binary must run on *any* CPU of the arch. `--build-static`: fully static link. |
| `make EXTLIBS+=' -latomic -no-pie'` | fio link flags | `-latomic`: 32-bit and some ARM targets lack native 64-bit atomics — GCC emits `__atomic_*` calls that need the runtime lib. `-no-pie`: see below. |
| `libcheck fio` | HBB verification | Fails the build if the result links any non-whitelisted shared library — the guarantee that "static" is really static. |
| `LDFLAGS="$LDFLAGS -no-pie" ./configure --disable-shared --disable-profiling --build x86_64-pc-linux-gnu --host $HOST --with-openssl=no --enable-static-bin` | iperf3 configure | `--enable-static-bin` + `--disable-shared`: static binary. `--with-openssl=no`: drops iperf3's authenticated-connection feature so OpenSSL isn't needed. `--build x86_64... --host $HOST`: cross-compile from x86_64 for the target. `-no-pie` via LDFLAGS **at configure time** — passing it to `make` instead would override automake's LDFLAGS and drop `--static`. |
| `rm libatomic.la` then `make` | Remove libtool's .la file first | Otherwise libtool links the *shared* libatomic.so into the "static" binary — this specifically broke arm32 builds. |
| `libcheck src/iperf3` | Same staticity check | |

### The Holy Build Box two-phase trick

Notice the script activates two environments: `source /hbb/activate` for the *library* phase, then `source /hbb_exe/activate` for the *executable* phase. HBB separates "build libraries the old-glibc-compatible way" from "link executables that must stand alone" — libaio is compiled into `/hbb_exe` in phase one so the phase-two link can find it statically. The little chores at the top (deleting dead CentOS repo files, `yum-plugin-ovl` for Docker's overlayfs, `xz` for tarballs) exist because the HBB image is an old CentOS that has to be repaired before `yum` works at all.

### The `-no-pie` story

The musl.cc `riscv64-linux-musl` toolchain (GCC 11.2.1) builds PIE executables **by default**. Combined with `-static` that produces static-PIE binaries — and on RISC-V that goes wrong two ways: fio fails to link outright (`read-only segment has dynamic relocations`), while iperf3 links but **segfaults on its first network I/O**. `-no-pie` forces a classic static executable and is a no-op on the other toolchains, which is why it's passed unconditionally.

## Verifying a binary yourself

YABS now performs the checksum step automatically before running a downloaded binary. For an independent audit — or a binary you downloaded outside YABS — the manual equivalent is:

```bash
# fetch binary + checksums from the release page
sha256sum -c fio-checksums.sha256 --ignore-missing
# fio_x64: OK

file fio_x64
# fio_x64: ELF 64-bit LSB executable, x86-64, ... statically linked, stripped

ldd fio_x64
#         not a dynamic executable
```

`ldd` saying "not a dynamic executable" is the proof the binary carries no shared-library dependencies. Each release's VirusTotal table links the full per-engine report for the exact file hash, so you can cross-check what ~70 scanners said about that precise file.

The same release also carries the exact upstream source tarball the binary was built from (`fio-<ver>.tar.gz` / `iperf-<ver>.tar.gz`), the build scripts are `bin/*.sh`, and the workflow logs are public — the chain from source to binary is auditable end to end.

## A short history of binary delivery

- **Oct 2019:** iperf3 3.1.3 downloaded at runtime from iperf.fr — a dynamic binary plus a shared `libiperf.so.0` dropped in `/tmp`; a static ioping binary shipped in-repo for the brief read-test experiment.
- **Jan 2020:** the static-fio saga — builds failed across kernels/libcs until a Debian 7 build worked ("Deb 7 did the trick"); standardized on Holy Build Box. `fio`/`iperf3` binaries committed to `bin/` (Jan 13, 2020); dd replaced by fio in v2020-02-04 (fio 3.17, iperf3 3.7 at the time).
- **Feb 2020:** local distro installs preferred when present; `-b` came later (Nov 2021) for the opposite preference.
- **Mar 2020:** `--disable-native` after [#3](https://github.com/masonr/yet-another-bench-script/issues/3) crashes on QEMU.
- **Sep 2020:** fio 3.23 OOM-killed on <1 GB CentOS boxes ([issue #11](https://github.com/masonr/yet-another-bench-script/issues/11)) — temporarily reverted to 3.17; 3.25 shipped that December.
- **Jun 2021:** ARM binaries added ([#21](https://github.com/masonr/yet-another-bench-script/issues/21)) — aarch64 and arm builds have existed since.
- **May 2021 / Dec 2024:** routine version bumps (iperf3 3.10, fio 3.27; later fio 3.38, iperf3 3.18) — historically manual rebuilds on the maintainer's machine.
- **Nov 2023:** SHA-256 checksums + VirusTotal links added to `bin/README`.
- **Sep 2025:** first build workflows — automation replaces by-hand rebuilds.
- **Sep 2026:** binaries moved out of the repo into GitHub Releases; workflows rebuilt around musl cross toolchains + VT polling; yabs.sh learned to discover the newest release via the Atom feed.
- **Oct 2026:** `riscv64` assets added — the toolchain's default-PIE quirk required the `-no-pie` workaround described above.
- **Dec 2026:** runtime verification landed: release tags are strictly validated, patch-level tags are understood, and downloaded binaries are checked against the same-release SHA-256 manifest before execution ([#137](https://github.com/masonr/yet-another-bench-script/issues/137)/[#139](https://github.com/masonr/yet-another-bench-script/pull/139)). The same PR hash-pinned build inputs, pinned the CI actions and Holy Build Box image, and made the VirusTotal gate verify the exact scanned file hashes.

The net effect: what began as "a static binary Mason built once and hoped for the best" is now a daily-checked, CI-built, hash-verified, virus-scanned pipeline whose output is verified again on every user's machine — while remaining, at heart, two small binaries on a releases page.

## See also

- [GitHub Actions Automation](GitHub-Actions-Automation) — the workflows that build these
- [Supported Platforms](Supported-Platforms) — the five architecture targets
- [Contributing](Contributing) — reproducing a build locally
- [History](History) — the static-fio saga in context
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ) — binary-download failure messages
