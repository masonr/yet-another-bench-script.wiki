# Glossary

## In short

A reference of the jargon YABS and these wiki pages use — from IOPS and queue depth to musl and PIE. Each term gets a one-to-three-sentence definition, with links to the pages where it matters.

Terms are grouped by topic. Each entry is 1–3 sentences; deeper explanations link out to the relevant page.

## Disk and storage

**IOPS** — I/O operations per second: how many individual read/write operations a disk completes each second. The metric that matters for small random workloads (databases, OS). Reported in parentheses next to speeds in the fio table; `x.yk` = thousands.

**Block size (`--bs`)** — the size of each individual I/O request. YABS tests 4k, 64k, 512k, and 1m; small blocks stress IOPS, large blocks stress throughput. See [Tests: Disk](Tests-Disk-fio).

**Queue depth / iodepth** — how many I/O requests are allowed to be in flight to a device at once. YABS uses `--iodepth=64` per job; deeper queues let fast devices (and caches) show their parallelism.

**numjobs** — number of parallel fio worker jobs. YABS runs 2, so up to 128 outstanding I/Os combined (2 × 64).

**Direct I/O / O_DIRECT** — I/O that skips the kernel page cache and goes straight to the device. YABS passes `--direct=1` so the guest's own caching doesn't inflate results — but host-side caches still can.

**Page cache** — Linux's in-memory cache of recently read/written file data. Reads served from it are RAM-speed, which is why non-direct disk tests (like YABS's dd read fallback) overstate real disk speed.

**Write-back cache** — a cache that accepts writes and persists them later. Hypervisor write-back, RAID-controller BBU caches, and ZFS ARC can all make benchmark writes look far faster than the underlying media.

**Random vs sequential I/O** — random touches scattered locations (hard for spinning disks, the realistic case for most apps); sequential streams contiguous data (easy, and what `dd` measures). YABS deliberately dropped sequential tests in 2020 as unrepresentative.

**Throughput vs latency** — throughput is how much data per second (MB/s); latency is how long one operation takes (ms). YABS reports disk throughput and IOPS only — no latency percentiles.

**Terse output (`--minimal`)** — fio's machine-parseable output mode: one line of semicolon-separated fields. YABS reads fields 7/8 (read bw KiB/s + IOPS) and 48/49 (write) from terse v3.

**ZFS ARC** — ZFS's adaptive replacement cache, a large RAM read cache. It can inflate apparent disk performance on ZFS systems.

**spa_asize_inflation** — a ZFS kernel parameter (default 24) that multiplies the accounted size of inflight writes. On a nearly-full pool it causes drastic write throttling, which is why YABS warns when free space is under `inflation × 2 GB`. See [Tests: Disk](Tests-Disk-fio) and [issue #13](https://github.com/masonr/yet-another-bench-script/issues/13).

## Network

**TCP streams / parallelism** — the number of simultaneous TCP connections in one test (`-P 8` in YABS). More streams better fill a link — and better represent many-connection workloads — than a single stream.

**Goodput** — application-level throughput as actually achieved by TCP, i.e. what iperf3 reports. Always below raw line rate due to protocol overhead and congestion control.

**Bandwidth-delay product (BDP)** — `bandwidth × round-trip time`: how much data must be in flight to fill a link. On high-latency paths a single TCP flow can't fill the pipe — why distant iperf servers show lower numbers than your port allows.

**Send vs Recv speed** — YABS's columns: send is your server → the iperf server ("upload"), recv is the reverse ("download"). Both directions are named from your server's point of view; the value is what iperf3 measured at the receiving end. See [Tests: Network](Tests-Network-iperf3).

**busy** — YABS's marker when a public iperf server gave no usable result after 3 attempts. Means the donated far-end server was saturated or refused, not that your link is slow.

**NAT VPS** — a virtual server without its own public IPv4 address, sitting behind carrier NAT on a shared IP. All YABS tests work, but iperf numbers reflect the shared gateway and geolocation shows the egress IP.

## CPU and virtualization

**Steal time (`%st`)** — CPU time your VM wanted but couldn't get because the hypervisor gave it to another guest. Visible in `top`/`vmstat`; sustained high steal depresses every CPU benchmark number during that window.

**Oversubscription / overselling** — when a host allocates more vCPU/RAM to guests than it physically has. Common on budget VPSes; manifests as steal time and wildly variable benchmark results.

**vCPU / core / thread** — a vCPU is the CPU slice the hypervisor presents to your VM; it may map to a physical core or to one SMT sibling (half a core). "4 vCPU" is not necessarily 4 real cores.

**SMT (hyperthreading)** — two hardware threads per physical core. A "4 vCPU" plan on an SMT host may be 2 physical cores — visible when multi-core scores don't scale with vCPU count.

**Geekbench single-core / multi-core score** — Geekbench's two headline numbers: one-thread speed and all-threads-together throughput. Calibrated to fixed reference hardware per version, and never comparable across versions. See [Tests: CPU](Tests-CPU-Geekbench).

**Baseline** — the reference machine a Geekbench version is normalised against (e.g. Core i7-12700 = 2500 for GB6). Lets you compare scores as ratios within one version.

**KVM / LXC / OpenVZ** — virtualization flavours: KVM is full hardware virtualization (your own kernel); LXC and OpenVZ are containers (shared host kernel, shared resources). YABS's `VM Type` line reports whichever `systemd-detect-virt` detects.

## Units and numbers

**KiB vs KB** — KiB = 1024 bytes (binary); KB = 1000 bytes (decimal). YABS displays fio speeds converted to decimal KB/s–GB/s, but raw JSON values labelled `"KB"`/`"KBps"` are actually KiB/KiB-s. See [JSON Output](JSON-Output-and-Integrations).

**Gbit vs GB** — network speeds are in bits (iperf3's `Mbits/sec`/`Gbits/sec`); file/disk sizes are in bytes. 8 bits = 1 byte; a 1 Gbit/s port moves ~1.25 GB in 10 seconds.

**`receiver` line** — the `[SUM] ... receiver` summary in iperf3 output, from which YABS parses speed ($6) and unit ($7). Present only on successful tests, which is how YABS detects a good run.

## Software and build terms

**musl** — a small C standard library designed for clean static linking, alternative to glibc. YABS's fio/iperf3 binaries are musl-linked so they run on any distro regardless of its glibc version.

**Static binary** — an executable with all libraries compiled in; needs nothing from the system to run. `ldd` on one reports "not a dynamic executable".

**PIE** — position-independent executable, a security feature where code is loaded at a random address. The musl.cc riscv64 toolchain builds PIE by default, and the resulting static-PIE binaries either fail to link (fio) or crash at runtime (iperf3) — hence the `-no-pie` flag in the builds. See [Precompiled Binaries](Precompiled-Binaries).

**libaio** — Linux's native asynchronous I/O library; the fio engine YABS uses (`--ioengine=libaio`) to get real queue depth with direct I/O.

**Holy Build Box** — Phusion's CentOS-based Docker environment for producing portable Linux binaries; the container all YABS binaries are compiled inside.

**libcheck** — Holy Build Box's verification tool: fails a build if the produced binary links any non-whitelisted shared library. The guarantee that "static" stayed static.

**SHA-256 checksums** — `fio-checksums.sha256` / `iperf3-checksums.sha256` release assets. YABS downloads the matching manifest and verifies a downloaded binary before executing it; for a manual audit, use `sha256sum -c`.

**VirusTotal gate** — the CI step that scans every built binary and blocks the release if any engine reports malicious or suspicious, if scanning/uploading fails, or if VirusTotal's analysed-file hash differs from the local build. See [GitHub Actions Automation](GitHub-Actions-Automation).

**Geekbench claim URL** — the second `browser.geekbench.com` URL printed by `geekbench --upload`; visiting it attaches the result to a Geekbench account. YABS appends it to `./geekbench_claim.url`.

**iperf3** — ESnet's active network measurement tool; YABS uses it as the client against donated public servers. (iperf2 exists but is a different tool.)

**`yabs.sh` (the domain)** — convenience shortlink: curl/wget user agents get 301'd to the raw script on GitHub; browsers get the repo page.

**Release asset** — a file attached to a GitHub Release (the `fio_x64`/`iperf3_x64` binaries live as assets on `fio-*`/`iperf3-*` tags), as opposed to a file committed to the repo.

**Releases Atom feed** — GitHub's `releases.atom` endpoint; YABS greps it at startup to discover the newest strictly validated `fio-X.Y[.Z]`/`iperf3-X.Y[.Z]` tags without calling the API.

**Cross toolchain** — a compiler that runs on one architecture (here x86_64) but emits binaries for another (aarch64, riscv64...). The builds use musl.cc `<triplet>-cross` toolchains.

**NVMe / SATA** — storage interfaces: SATA SSDs top out ~550 MB/s per device; NVMe drives range from ~3.5 GB/s (PCIe 3.0) upward. Useful context when judging whether a YABS "Total" could be a single device.

**MTR** — a combined ping/traceroute tool; the usual next step when a YABS ping or iperf number looks off and you want to see the actual path and loss.

**binfmt / QEMU user-mode** — kernel mechanism letting a host run foreign-architecture binaries via emulation. Handy for testing (e.g. riscv64 containers on x86), but emulated syscalls don't cover everything — fio's libaio needs `io_setup`, which user-mode QEMU lacks.

## See also

- [Tests: Disk (fio)](Tests-Disk-fio) / [Tests: Network (iperf3)](Tests-Network-iperf3) / [Tests: CPU (Geekbench)](Tests-CPU-Geekbench)
- [Understanding the Output](Understanding-the-Output)
- [Interpreting Results](Interpreting-Results)
