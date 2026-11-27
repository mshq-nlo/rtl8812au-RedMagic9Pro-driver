# RTL8812AU driver source — RedMagic 9 Pro work

This archive contains the **actual extracted driver source tree** from the aircrack-ng/rtl8812au v5.6.4.2 snapshot used as the base for the RedMagic 9 Pro external-module work.

- Upstream: https://github.com/aircrack-ng/rtl8812au
- Snapshot commit: `734485506a30d6237c2deaad666a19f8ca5379f2`
- Driver version string: `v5.6.4.2_35491.20191025`
- Target adapter: Tenda U12, USB ID `2604:0012`, RTL8812AU
- Target kernel: `6.1.145-android14-11-g11c274d0441f-ab14259673`

## Important distinction

This is the **upstream base source**, not a claim that every file is the exact patched working source used to build module 2.8.1. The exact final patched source directory was not retained as a standalone artifact. Device-specific changes and build details are documented in the accompanying `PATCH_NOTES.md` and `BUILD.md` in the separate sourcekit archive.

The `.git` directory is retained from the source snapshot. Keep the upstream license and notices when modifying or redistributing.
