# rockchip-android-manifest

Manifests for Tinker Board Android builds. Branch `android16-rockchip` holds the Android 16 manifests
(`default.xml` and one file per release, e.g. `tinker_board_3-android16-1.0.1.xml`).

## Android 16: git-lfs is required

`vendor/rockchip/common/apps` stores `Chromium/Chromium.apk` (about 260 MB) with Git LFS.
**Install git-lfs before `repo sync`**, otherwise the checkout contains a small text pointer file instead of the apk and the
build fails.

```sh
sudo apt install git-lfs && git lfs install
repo init -u https://github.com/TinkerBoard-Android/rockchip-android-manifest.git -b android16-rockchip -m tinker_board_3-android16-1.0.1.xml
repo sync -c -j8
# if you synced without git-lfs, fetch the real file afterwards:
git -C vendor/rockchip/common/apps lfs pull
```

GitHub's free LFS quota is limited; if the download is refused with a quota error, retry later.

## Signing key note

`vendor/rockchip/platform/apex/com.rockchip.fwkservices.*` is a **public development key set** (see `apex/DEV_KEY_README.md`
in that repository). Generate your own keys for production builds.
