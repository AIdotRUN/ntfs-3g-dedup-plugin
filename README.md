# ntfs-3g-dedup-plugin (`v1.2.7`)

High-performance pure-C `ntfs-3g` plugin (`ntfs-plugin-80000013.so`) for transparently reading **Windows Server Data Deduplication** (`IO_REPARSE_TAG_DEDUP` / `0x80000013`) NTFS volumes on Linux — supporting legacy **Windows Server 2012 / 2016 (`0x0201`, `0x0102`)** as well as modern **Windows Server 2019 / 2022 / 2025 (`0x0103`)**, **including multi-partition large files (`> 1 GiB` up to `1 TiB`)**.

在 Linux（Debian / Ubuntu / RHEL / Proxmox VE / PBS / NAS）下通过 `ntfs-3g` 透明读取开启了 **Windows Server 数据去重（Data Deduplication，重解析标签 `0x80000013`）** 的 NTFS 磁盘分区，完整支持 **Windows Server 2019 / 2022 / 2025 的 `0x0103` 格式及 `> 1 GiB` 超大去重文件高速流式读取**。

---

## Why This Fork? / 解决了哪些核心痛点？

When mounting a Windows Server deduplicated NTFS disk on Linux:
* The Linux kernel `ntfs3` driver fails with `ntfs3: ino=..., read deduplicated not supported` (`EOPNOTSUPP`);
* Unpatched `ntfs-3g` exposes deduplicated files as broken symlinks (`unsupported reparse tag 0x80000013`);
* Upstream `ntfs-3g-dedup-plugin` (`v1.2.5`, 2018) only supported formats `0x0201` and `0x0102`, failing on Windows Server 2019+ (`Unexpected dedup format code 0x103`);
* Existing community `0x0103` patches hardcoded a single 64-byte `DEDUP_REPARSE_ENTRY` (`esz == 64` and `acc.n == 1`) and left `-DUSE_DOTNET` enabled in `Makefile.am`, causing:
  1. **All deduplicated files `> 1 GiB` to fail** with `dedup 0x103: expected 1 data entry, got 0` (`EOPNOTSUPP` / `Operation not supported`);
  2. **Severe disk thrashing on multi-GB files** due to the legacy `MAXSMAP = 512` (~32 MiB) sliding window re-reading Stream Maps from disk on every 128 KiB FUSE read + `O(N)` linear chunk lookup + `O(N²)` byte-by-byte CRC32 scanning;
  3. **Out-of-the-box C build failure** due to hardcoded `.NET` host dependencies in `Makefile.am`.

### Key Improvements in `v1.2.7` / 本仓库核心改进

1. **Multi-Partition Dedup `0x0103` Large File Support (`> 1 GiB` up to `1 TiB`)**  
   Windows Server 2019+ splits files larger than `1 GiB` (`0x40000000` bytes) into an array of `N × 64`-byte `DEDUP_REPARSE_ENTRY` records inside a single `DdRp` `ChunkBlob` (`typ == 13`, `esz == 64 * N`). `v1.2.7` parses full multi-entry arrays (up to `1024` partitions / `1 TiB`), clamps partition boundary reads cleanly, and splices reads seamlessly across `1 GiB`, `2 GiB`, `4 GiB+` boundaries.
2. **Thread-Safe 4-Slot LRU Stream Map Cache + Full Partition Smap Loading**  
   Replaces the legacy `MAXSMAP = 512` sliding window (`dedup_fetch_further`) with full-partition Stream Map loading backed by a `pthread_mutex_t` + refcount-protected 4-slot in-memory LRU cache (~3.5 MiB footprint, holding zero `ntfs_inode` pointers across FUSE calls). Reading a 7 GB file drops from **~49 GB of redundant Stream metadata reads** to **< 6 MB**.
3. **`O(log N)` Binary Search & `O(N)` Header-Guided CRC32 Validation**  
   * Replaces linear `O(N)` `DEDUP_SMAP_ENTRY` scanning in `dedup_get_data()` with `O(log N)` binary search (14 comparisons instead of ~14,000 per FUSE read);
   * Validates `FeRp` / `RbRp` / `DdRp` inner CRC32 directly via `ChunkHeader.Size` in `O(N)` time instead of `O(N²)` brute-force prefix scanning.
4. **Pure-C Out-of-the-Box Build & 64-Bit Offset Hardening**  
   Builds pure-C `ntfs-plugin-80000013.so` by default (`--enable-dotnet` is now strictly opt-in), raises chunk decompression buffer safety ceiling to `256 KiB`, and hardens 64-bit (`> 4 GiB`) offset casts across uncompressed and XPRESS-compressed chunks.

---

## Quick Start / 编译与安装指南

### 1. Install Build Dependencies (Debian / Ubuntu / Proxmox)

```bash
sudo apt update
sudo apt install -y ntfs-3g ntfs-3g-dev build-essential autoconf automake libtool pkg-config libfuse-dev
```

*(On RHEL / Rocky / Alma / Fedora, install `ntfs-3g`, `ntfs-3g-devel`, `fuse-devel`, `gcc`, `make`, `autoconf`, `automake`, `libtool`, `pkgconfig`.)*

### 2. Build & Install Plugin

Determine the exact plugin directory expected by your system's `ntfs-3g` binary:

```bash
strings $(which ntfs-3g) | grep ntfs-plugin
# Example on Debian/Ubuntu x86_64:
#   /usr/lib/x86_64-linux-gnu/ntfs-3g/ntfs-plugin-%08lx.so
# Example on RHEL/Fedora x86_64:
#   /usr/lib64/ntfs-3g/ntfs-plugin-%08lx.so
```

Compile and install (adjust `--libdir` to match the parent directory of `ntfs-3g` above):

```bash
git clone https://github.com/AIdotRUN/ntfs-3g-dedup-plugin.git
cd ntfs-3g-dedup-plugin

autoreconf -fi
./configure --libdir=/usr/lib/x86_64-linux-gnu
make -j$(nproc)

sudo mkdir -p /usr/lib/x86_64-linux-gnu/ntfs-3g
sudo install -m 0755 .libs/ntfs-plugin-80000013.so /usr/lib/x86_64-linux-gnu/ntfs-3g/ntfs-plugin-80000013.so
```

### 3. Mount the NTFS Volume via `ntfs-3g`

> **Important:** Make sure you mount with **`ntfs-3g`** (FUSE), **not** the in-kernel `ntfs3` driver (`mount -t ntfs3` does not support userspace reparse plugins). If remounting an already-mounted volume after updating `.so`, unmount and mount again so `ntfs-3g` reloads the shared library.

Manual mount:

```bash
sudo umount /mnt/sdb 2>/dev/null || true
sudo mount -t ntfs-3g -o rw,big_writes,noatime /dev/sdb1 /mnt/sdb
```

`/etc/fstab` persistent mount example (e.g. for Samba / NAS sharing):

```fstab
UUID=<YOUR-NTFS-UUID>  /mnt/sdb  ntfs-3g  uid=1000,gid=1000,dmask=0007,fmask=0007,big_writes,noatime,nofail  0  0
```

When the first deduplicated file is accessed, `journalctl` / syslog will confirm:

```text
ntfs-3g[...]: Deduplication plugin 1.2.7 for ntfs-3g
```

---

## Credits & License

* **Original Author**: [Jean-Pierre André](https://github.com/jpandre) (`ntfs-3g` & `ntfs-3g-dedup-plugin` `v1.0.0` – `v1.2.5`, 2016–2018)
* **Format `0x0103` Reverse Engineering**: [Stefano Moioli (`smx-smx`)](https://github.com/smx-smx/ntfs-3g-dedup-plugin) (`FeRp` / `RbRp` / `DdRp` structure analysis)
* **Initial Single-Entry `0x0103` C Port**: [`princeshaw-Druva`](https://github.com/smx-smx/ntfs-3g-dedup-plugin/pull/1) (`v1.2.6`)
* **Multi-Partition `0x0103` (`>1 GiB`–`1 TiB`), Thread-Safe Stream Map LRU Cache, `O(log N)` Binary Search & Pure-C Build (`v1.2.7`)**: [`AIdotRUN`](https://github.com/AIdotRUN)

Licensed under the **GNU General Public License v2.0 or later (GPL-2.0-or-later)** — see [COPYING](COPYING) for details.
