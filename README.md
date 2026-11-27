# RTL8812AU USB Wi-Fi driver for RedMagic 9 Pro (Android 14 / kernel 6.1.145 GKI)

Worked-on source tree of the Realtek **RTL8812AU** USB Wi-Fi driver, adapted so the module loads on a
**Nubia RedMagic 9 Pro** with the stock Android 14 kernel. The heavy lifting was two vendor-specific
problems: the `cfg80211_ops` layout of the shipped Nubia/Qualcomm `cfg80211.ko`, and a KCFI type-id
mismatch on a tasklet callback that panicked the phone.

The full source tree is shipped as a single release asset (`rtl8812au-RedMagic9Pro-driver-source.tar.gz`);
this repository holds the documentation: what was changed and why.

## Target environment

| | |
|---|---|
| Device | Nubia RedMagic 9 Pro (NX769J) |
| OS | Android 14 |
| Kernel | `6.1.145-android14-11-g11c274d0441f-ab14259673` (Qualcomm GKI, KCFI enabled) |
| Adapter | Tenda U12, USB ID `2604:0012`, RTL8812AU |
| Driver base | [aircrack-ng/rtl8812au](https://github.com/aircrack-ng/rtl8812au) @ `734485506a30d6237c2deaad666a19f8ca5379f2` |
| Driver version | `v5.6.4.2_35491.20191025` |
| Result | module builds, `wlan1` appears, monitor mode compiled in |

## Repository layout

The **full driver source tree is in this repository** — browse it, clone it, or let GitHub pack it into the
`Source code (zip)` / `Source code (tar.gz)` archives attached to the release.

```
rtl8812au/                    # 587 files, ~57.5 MB — the driver source itself
  hal/ core/ os_dep/ include/ platform/  # driver code (C)
  android/                    # Realtek Wi-Fi SDK reference packages, wpa_supplicant_hostapd sources (JB 4.2 … Android 11)
  ReleaseNotes.pdf            # Realtek release notes
BUILD.md                      # host prerequisites, KMI/Module.symvers notes, exact make invocation
PATCH_NOTES.md                # every device-specific change, with offsets and type-ids
SOURCE_README.md              # provenance of the tree
```

Release asset — **[`rtl8812au-RedMagic9Pro-driver-source.tar.gz`](../../releases/latest)**, 91,607,861 bytes:

```
SHA-256: b8abe567f3a30b5a1f66ba51a0119e9f53905d1d8767f3299a8cddfcfdef65bd
```

That archive is the untouched hand-off package: the same tree **plus the upstream snapshot's `.git`
directory** (43.5 MB of history, which is not tracked inside this repository).

## What was actually changed

Short version; the details and the reasoning are in **[PATCH_NOTES.md](PATCH_NOTES.md)**.

| # | Problem | Fix |
|---|---|---|
| A | Shipped Nubia `cfg80211.ko` has its `cfg80211_ops` fields 16 bytes later than stock 6.1 headers: `+0x1f0/+0x1f8` (remain-on-channel) and `+0x288/+0x290` (P2P device) | two private 8-byte function-pointer slots added to the local `include/net/cfg80211.h`, offsets verified with `pahole` |
| B | KCFI panic in `rtl8812au_xmit_tasklet` — kernel expects type-id `0xaecee44b` | callback signature changed to `void f(unsigned long priv)`, matching declaration in `include/rtl8812a_xmit.h`, cast at `tasklet_init()` removed |
| C | USB binding | upstream already had `{USB_DEVICE(0x2604, 0x0012), .driver_info = RTL8812}`; modalias `usb:v2604p0012` verified in the built module |
| D | GKI symbol and API drift | legacy file-I/O helpers stubbed out in `os_dep/osdep_service.c`, `ioctl_cfg80211.c` adapted to the new `cfg80211_ch_switch_*_notify()` signatures, local `include/linux/wlan_plat.h` shim, `rtw_android.o` included |
| E | Legacy code vs. modern Clang | `-Wno-uninitialized -Wno-attribute-warning -Wno-parentheses-equality`, dropped unsupported `-Wno-stringop-overread` |

Build configuration used:

```make
CONFIG_RTL8812A = y
CONFIG_RTL8821A = n
CONFIG_RTL8814A = n
CONFIG_USB_HCI = y
CONFIG_MP_INCLUDED = n
CONFIG_PLATFORM_I386_PC = n
CONFIG_PLATFORM_ANDROID_ARM64 = y
CONFIG_WIFI_MONITOR = y
```

Full build procedure — host toolchain, KMI/`Module.symvers` handling, the exact `make ... LLVM=1` line and
the checks to run on the resulting `8812au.ko` — is in **[BUILD.md](BUILD.md)**.

## Honest scope

- This is the **upstream base source** used for the work, not a byte-exact snapshot of the final patched
  tree of module 2.8.1 — that directory was not kept. Use `PATCH_NOTES.md` to reproduce the changes.
- The KCFI fix removes the specific crash that was observed; it does not prove the legacy driver is free of
  races elsewhere.
- Monitor mode being compiled in is not proof of working packet injection on every firmware/channel.
- The owner reported `wlan1` coming up and working, plus one random reboot. Long-run stability is **not**
  established.

## License

The driver is Realtek code redistributed under the **GPL-2.0** terms of the aircrack-ng/rtl8812au project;
keep the upstream license headers and notices in every file you modify or redistribute. `ReleaseNotes.pdf`
and the bundled Realtek SDK archives carry their own Realtek terms.

## Disclaimer

Loading out-of-tree kernel modules on a phone with KCFI and verified boot is risky: a bad module can panic
or bootloop the device. Nothing here is a guarantee of fitness; use it at your own risk.