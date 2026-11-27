# Build notes

## 1. Host prerequisites

A Linux x86_64 build host with:

- Clang/LLVM 17 (including `clang`, `ld.lld`, `llvm-ar`, `llvm-nm`, `llvm-objcopy`, `llvm-strip`)
- GNU make, bc, bison, flex, perl, python3, pahole, zstd, xz, tar, unzip
- A working Android kernel `modules_prepare` output tree

Use Clang/LLVM, not GCC. One earlier attempt with GCC failed because it did not support the KCFI instrumentation required by this kernel.

## 2. Unpack inputs

The source archive is nested in `vendor/`. Unpack it and the kernel source/prepared output. The kernel source base used during the work was Android common commit `6f645aac97064a41a0bdcb18f1646427fd7ad6b9`; the device's exact GKI identity is recorded in the root README and KMI bundle.

Example layout:

```text
work/
  kernel/       # extracted Android common source
  out/          # extracted modules_prepare output
  driver/       # rtl8812au source
  kmi/          # extracted rtl8812au-kmi-6.1.145.zip
```

The prepared output archive is an `O=` build directory, not a complete kernel source tree. Keep it paired with the corresponding source tree.

## 3. KMI / Module.symvers

Use `vmlinux.symvers` and the reconstructed `Module.symvers` from `rtl8812au-kmi-6.1.145.zip`. The composite symbol table was assembled from the exact `vmlinux.symvers` plus exported symbol CRCs from the phone's shipped `cfg80211.ko` and `mac80211.ko`.

The source build's modpost did not accept the namespace-extended format in the raw symbol data. The successful build setup normalized the combined module symbol list to the classic five-column format with an empty namespace column. Do not blindly replace the supplied `Module.symvers` with a random kernel build's file: CRCs must match the target device's KMI.

## 4. Driver configuration used

The working configuration was based on aircrack-ng RTL8812AU v5.6.4.2 and selected:

- RTL8812A enabled; RTL8821A and RTL8814A disabled
- USB HCI enabled
- Android ARM64 platform selected
- PC/i386 platform disabled
- monitor mode enabled (`CONFIG_WIFI_MONITOR=y`)
- MP/test mode disabled (`CONFIG_MP_INCLUDED=n`)

Additional source compatibility edits are listed in `PATCH_NOTES.md`.

## 5. Build invocation

After preparing the source and output trees and applying the device-specific changes, the module build invocation used was:

```sh
make -C "$K" O="$O" ARCH=arm64 M="$D" LLVM=1 NM=/usr/bin/nm CONFIG_88XXAU=m -j8 modules
```

Where:

- `K` is the Android common kernel source directory
- `O` is the matching prepared output directory
- `D` is the RTL8812AU driver source directory

Use the correct `NM` for the host toolchain if `/usr/bin/nm` is not GNU nm or if the kernel build expects `llvm-nm`. Keep `LLVM=1` enabled. The successful invocation was run with the prepared output tree and exact device KMI inputs; it is not sufficient to run this command against arbitrary headers.

## 6. Validate the output before installing

At minimum:

```sh
modinfo 8812au.ko
readelf -sW 8812au.ko | grep '__kcfi_typeid_rtl8812au_xmit_tasklet'
sha256sum 8812au.ko
```

Check:

- vermagic matches `6.1.145-android14-11-g11c274d0441f-ab14259673` plus the target's SMP/preempt/modversions/arm64 flags;
- dependency on `cfg80211` is present;
- USB alias for `2604:0012` is present;
- KCFI type-id for `rtl8812au_xmit_tasklet` matches the kernel's expected value `0xaecee44b` observed in the device crash report;
- the vendor `cfg80211_ops` layout fix is present.

Then test first with adapter enumeration and normal managed mode. Only after stable `wlan1` creation should monitor mode / injection be tested. A single successful module load does not prove probe, registration, monitor mode, or injection are stable.

## 7. Safety

This is an external kernel module workflow. It does not require flashing boot, init_boot, vendor_dlkm, or changing A/B slots. Keep a known-good recovery path and remove/disable the systemless module if the phone becomes unstable.
