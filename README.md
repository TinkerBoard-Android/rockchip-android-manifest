# rockchip-android-manifest

Branch `android14-rockchip` holds the Android 14 manifests (one file per release).

## `tinker_board_3-android16-1.0.1-vendor.xml`

Android 14 sources that provide the **vendor-side images** (vendor, odm, boot, kernel, dtbo, vendor-sepolicy) used by the
Tinker Board 3 **Android 16** build (merged by `rkbuild_merge`, see the Android 16 branch for that build).

```sh
repo init -u https://github.com/TinkerBoard-Android/rockchip-android-manifest.git -b android14-rockchip -m tinker_board_3-android16-1.0.1-vendor.xml
repo sync -c -j8
```

Every project is pinned to the tag `tinker_board_3-android16-1.0.1-vendor`.

### Differences from `tinker_board_3-android14-1.0.19.xml`
- Not included: `hardware/rockchip/usb/udc_set`, `hardware/rockchip/vman_module`, `hardware/rockchip/rknn-toolkit2`
  (PC-side NPU tool, not used by any Android build).
- Added: `hardware/rockchip/rk1820`, `hardware/rockchip/vendor_storage_service`,
  `vendor/rockchip/hardware/interfaces/power_aidl`, `vendor/rockchip/hardware/modules/power_ext`.
- Some repositories (`vendor/rockchip/common`, `device/rockchip/rk3588`, `RKTools`, `system/core`,
  `packages/modules/Connectivity`) only carry the tag; their `android14-rockchip` branch is not the tagged content.
  Always sync through the tag (the manifest does).
- Files larger than 100 MB were removed from the history of some repositories (GitHub limit).

### `Chromium.apk`
`vendor/rockchip/common/apps/Chromium/Chromium.apk` is **not** in this tree (260 MB). It is not needed to produce the vendor
images for the Android 16 build (Chromium is part of the Android 16 system image and comes from the Android 16 manifest).
If you build the **complete Android 14 image** from this tree, download it first (same file as the Android 16 one):

```sh
curl -L -o vendor/rockchip/common/apps/Chromium/Chromium.apk \
  https://github.com/TinkerBoard-Android/rockchip-android-vendor-rockchip-common-apps/releases/download/tinker_board_3-android16-1.0.1/Chromium.apk
echo "921e0d0e2c7509781430f6fee0bb40dc16e820d095e3d6ebda1ca85fb98faa38  vendor/rockchip/common/apps/Chromium/Chromium.apk" | sha256sum -c -
```

### AOSP projects replaced by Rockchip/ASUS versions
`prebuilts/sdk`, `prebuilts/r8` and `kernel/prebuilts/6.1/arm64` differ from the AOSP `android-14.0.0_r27` versions that the
included `android-14.0.0_r27.xml` provides (for example `prebuilts/sdk` carries the `framework-pdf` / `framework-photopicker`
API tracking files; without them the Android 14 build stops with "missing tracking files for previously released library versions").
This manifest removes the AOSP entries and uses TinkerBoard-Android repositories instead. Their history is a single commit
(identical tree, author and message to the internal tree) because the internal checkouts are shallow.

### Signing keys
`hardware/rockchip/rk1820`, `hardware/rockchip/vendor_storage_service` and `vendor/rockchip/hardware/modules/power_ext` contain
a **public development key set** in their `apex` directories instead of the vendor's original apex signing keys
(see `DEV_KEY_README.md` there). Do not use these keys for production.
