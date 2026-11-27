# Device-specific patch notes

This file records the changes made while producing the working RedMagic 9 Pro module. The exact final patched tree from the 2.8.1 build was not preserved as a standalone archive, so this is a technical change log rather than a claim that the original patch files are all included.

## A. Vendor `cfg80211_ops` layout

The phone's shipped Qualcomm/Nubia `cfg80211.ko` was disassembled. Its `wiphy_new_nm` checks referenced:

- `cfg80211_ops + 0x1f0` / `+0x1f8` for remain-on-channel/cancel;
- `cfg80211_ops + 0x288` / `+0x290` for start/stop P2P device.

The corresponding standard Android common 6.1.90 header placed these pairs 16 bytes earlier. The driver build therefore used a local `include/net/cfg80211.h` compatibility adjustment: two 8-byte reserved function-pointer slots were inserted after `flush_pmksa` and before `remain_on_channel`:

```c
/* Nubia/Qualcomm vendor cfg80211.ko has two private 8-byte ops slots here. */
void (*__vendor_reserved_ops_1)(void);
void (*__vendor_reserved_ops_2)(void);
```

The resulting offsets were checked with `pahole` against the runtime offsets observed in the shipped module. This fix was necessary: without it, `wiphy_new_nm` emitted warnings and USB probe failed before `wlan1` was registered.

## B. KCFI tasklet callback signature

The first driver caused a fatal CFI panic when tasklet processing reached `rtl8812au_xmit_tasklet`. The kernel expected KCFI type-id `0xaecee44b`, while the older driver callback type-id was different.

The source callback was changed from:

```c
void rtl8812au_xmit_tasklet(void *priv)
```

to:

```c
void rtl8812au_xmit_tasklet(unsigned long priv)
```

The matching declaration in `include/rtl8812a_xmit.h` was changed to the same signature, and the cast at the `tasklet_init()` registration site was removed so the compiler could type-check the callback directly.

Related tasklet callback declarations were audited. The working build's `rtl8812au_xmit_tasklet` KCFI type-id was verified as `0xaecee44b`, matching the expected type in the device panic log.

## C. USB / Tenda U12

The upstream source already included:

```c
{USB_DEVICE(0x2604, 0x0012), .driver_info = RTL8812}, /* Tenda U12 */
```

The built module was checked to ensure its USB modalias included `usb:v2604p0012` and that it depended on `cfg80211`.

## D. Android/GKI compatibility edits

The source was configured for Android ARM64 + USB and built against the phone's KMI. The build also required compatibility handling for legacy driver file-I/O helpers that reference symbols not exported by the GKI kernel. In the successful build, legacy helpers (`openFile`, `readFile`, `writeFile`, `isFileReadable`, `rtw_retrieve_from_file`, `rtw_store_to_file`) were stubbed/disabled in `os_dep/osdep_service.c` rather than leaving unresolved GKI symbol references.

`ioctl_cfg80211.c` was adapted to the target kernel's cfg80211 channel-switch notification signatures:

- `cfg80211_ch_switch_started_notify(..., false, 0)`
- `cfg80211_ch_switch_notify(..., 0, 0)`

A local `include/linux/wlan_plat.h` compatibility header was used, and the Android platform build included `rtw_android.o`.

## E. Compiler warning flags / configuration

The working source configuration added warning suppressions needed by the old driver code with the newer Clang toolchain, including `-Wno-uninitialized`, `-Wno-attribute-warning`, and `-Wno-parentheses-equality`; an unsupported `-Wno-stringop-overread` option was removed for the Clang build.

Feature/platform selection:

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

## F. What is not claimed

- The KCFI fix removes the specific callback type mismatch observed in the crash log; it does not prove that every code path in this legacy driver is free of races or crashes.
- Monitor mode being compiled in does not itself prove packet injection works on every firmware/channel/regulatory configuration.
- The 2.8.1 driver was reported by the device owner to create `wlan1` and operate; one random reboot was also reported. Treat long-duration stability as not fully established.
