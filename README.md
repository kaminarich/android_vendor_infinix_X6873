# Vendor blobs — Infinix GT 30 Pro (X6873)

Proprietary blob tree for the **Infinix GT 30 Pro (X6873)**, MediaTek
**MT6897** (Dimensity 8350 Ultimate). Consumed by
[android_device_infinix_X6873](https://github.com/kaminarich/android_device_infinix_X6873)
at `vendor/infinix/X6873`.

Branch: **`lineage-24.0`** (latest LineageOS). See
[docs/lineage.md](https://github.com/kaminarich/android_device_infinix_X6873/blob/lineage-24.0/docs/lineage.md)
for why that branch is usable with this device's Android 14-generation vendor.

## Blob source

```
https://gitlab.com/rama-firmware-dumps/Infinix/Infinix-X6873
ref: X6873-16.2.0.150SP12(OP003PF001AZ)

vendor fingerprint : transsion/tssi/tssi:14/UP1A.231005.007/201500231:user/release-keys
vendor patch level : 2026-07-01
ro.vndk.version    : 34
board first API    : 34
VINTF target-level : 8
```

The blob **list** is maintained in the device tree at `proprietary-files.txt`
and mirrored here as `blob-list.txt`: **2050 curated entries** (2020 `vendor`,
30 `system_ext`), derived from that dump's own `all_files.txt` inventory.
Nothing was copied from another device.

This is a LineageOS tree, not a stock repack. A full `vendor` + `odm` sweep would
be 3621 entries; everything LineageOS, AOSP or `hardware/mediatek` can build is
built from source instead — including the open MediaTek AIDL HALs for bluetooth,
boot, health, memtrack, thermal, usb, usb gadget and vibrator. The whole `odm`
partition (1339 files) is left stock and never rebuilt.

## Status

The list exists; the **payload is not committed yet**. Extraction has to run on
the build machine, because it needs the dump (multi-GB) and produces a large
tree — neither belongs on the workstation that holds the stock images.

```bash
# on the build machine, with the dump available locally
cd device/infinix/X6873
./extract-files.py /path/to/Infinix-X6873-dump
./setup-makefiles.py
```

That writes `X6873-vendor.mk`, `Android.bp`, `BoardConfigVendor.mk` and
`proprietary/` into this repository, which is then committed and pushed.

## Firmware version mixing — verified

The device's locally supplied boot images are from **145SP03** while these blobs
come from **150SP12**. The combination was proven safe rather than assumed:

| Item | Result |
|---|---|
| `boot.img` kernel | **byte-identical** — sha256 `185c25f88358e5f02e437140f92e3b0c26a9e114971ee83664939fa2e9d0c961` in both builds |
| vendor_boot modules | identical set of 241 modules |
| `modules.load` / `modules.load.recovery` | identical (179 / 234 entries) |
| `vendor/etc/fstab.mt6897` | identical |
| vendor security patch | only difference: `2026-04-01` (145) vs `2026-07-01` (150) |

Same kernel binary and same module set means no KMI or driver skew.

**Recommendation:** have the device on 150SP12 stock before flashing, so the
partitions this project leaves untouched (`vendor_dlkm`, `odm_dlkm`,
`system_dlkm`, `dtbo`, modem and other firmware) match these blobs.

## Not extracted on purpose

| Excluded | Count | Reason |
|---|---|---|
| `odm/**` | 1339 | left stock, never rebuilt |
| `system_ext/**` except MediaTek telephony | 1204 | Transsion framework and apps |
| `vendor/etc/security/cacerts/**` | 134 | AOSP ships the CA store |
| `vendor/etc/permissions/**` | 99 | AOSP permission XMLs via `device.mk` |
| 8 stock HAL services | 56 | open MediaTek AIDL HALs used instead |
| `vendor/etc/selinux/**` | 37 | policy compiled from source |
| overlays / `*ResOverlay` | 12 | AOSP/LineageOS RROs |
| `libmtkperf_client`, `libaedv` | 3 | open reimplementations |
| `GpuGameDriver.mt6897` | 1 | updatable driver package |

## What is covered

Audio · Bluetooth · Camera (MediaTek ISP + Transsion) · DRM (Widevine L1) ·
**Fingerprint (Goodix GW9598 under-display, AIDL HAL v3)** · GNSS ·
Graphics/GPU (Mali) · Media codecs · NFC (NXP) · Neural/APU · Power · Thermal ·
RIL/IMS/telephony (dual SIM) · Sensors · TEE (Trustonic Kinibi, `mcRegistry`) ·
USB · Wi-Fi (connac2 `gen4m_6897`) · MT6897 platform libraries · VINTF
manifests · init scripts · permissions · firmware files · Transsion `vconfig`
and assets from `odm`.

Kernel modules are **not** here:

- vendor_ramdisk modules (241 + 4 for recovery touch/haptics) live in
  [android_kernel_infinix_X6873](https://github.com/kaminarich/android_kernel_infinix_X6873)
- `vendor_dlkm` (216), `odm_dlkm` (~60) and `system_dlkm` (59) are left **stock**;
  the fingerprint driver `tran_fp_v2.ko` is in stock `odm_dlkm`

## Flashing rule

Because `odm`, the DLKM partitions and the Transsion `tr_*` partitions are left
stock, **never flash a rebuilt full `super.img`** — it would wipe them. Sideload
the LineageOS package from recovery (it writes only `AB_OTA_PARTITIONS`), or
flash individual logical partitions in `fastbootd`.

## Fingerprint stack (verified, not inferred)

```
vendor/bin/hw/android.hardware.biometrics.fingerprint-service
vendor/lib64/hw/tran_fingerprint.default.so
vendor/lib64/android.hardware.biometrics.fingerprint-V3-ndk.so
vendor/lib64/android.hardware.biometrics.extension.fingerprint-V1-ndk.so
vendor/lib64/vendor.transsion.hardware.biometrics.fingerprint-V1-ndk.so
odm/etc/init/fingerprint-default.rc
odm/etc/vintf/manifest/fingerprint-default.xml       (aidl IFingerprint/default v3)
odm/etc/permissions/android.hardware.fingerprint.xml
odm/etc/vconfig/tran_fp/tran_fp_project_info.json    (GW9598, X=612, Y=2469)
odm/etc/vconfig/tran_fp/tran_fp_X6873_GW9598_tm_vtdr6126a.json
```

`system_ext/framework/fingerprintservice.jar` and
`system_ext/app/GFLincoln-aidl-apk-v400` are included as **candidates**: if the
Transsion HAL turns out to need them for UDFPS illumination, keep them; if
LineageOS SystemUI drives the AIDL HAL directly, drop them.

## TEE / Trustonic

Stock uses Trustonic Kinibi with a signed `mcRegistry` set (44 files in
`vendor/app/mcRegistry`) loaded by `mcDriverDaemon`, and the fingerprint TA is
loaded from the ODM path (`tran_fp_load_ta_from_odm_path = 1`). These are
device-family specific: take them from X6873 firmware only, and preserve the
init load order exactly. Widevine L1 and fingerprint both depend on this stack,
so an incomplete TEE extraction breaks DRM *and* fingerprint at once.

## Rules

1. Never fabricate a blob path — every entry traces to the dump inventory.
2. Blobs come only from matching X6873 firmware, never from another MT6897
   device (`duchamp`/POCO X6 Pro shares the SoC, not the vendor image).
3. Keep the firmware build recorded in the `proprietary-files.txt` header.
4. Prune the list after the first successful build instead of adding shims.

## License

Repository documentation: Apache-2.0 (see `LICENSE`).
The proprietary blobs remain the property of their respective owners
(MediaTek, Transsion/Infinix, Goodix, ARM, Trustonic and others) and are not
covered by that licence. They are redistributed only as needed to build Android
for this device.
