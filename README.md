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

GitHub's free LFS quota is limited.

### Fallback if Git LFS fails (quota exceeded, no git-lfs)

The same file is attached to a GitHub Release. Download it, check the checksum and put it in place:

```sh
cd vendor/rockchip/common/apps
curl -L -o Chromium/Chromium.apk https://github.com/TinkerBoard-Android/rockchip-android-vendor-rockchip-common-apps/releases/download/tinker_board_3-android16-1.0.1/Chromium.apk
echo "921e0d0e2c7509781430f6fee0bb40dc16e820d095e3d6ebda1ca85fb98faa38  Chromium/Chromium.apk" | sha256sum -c -
```

The file must be exactly 259563749 bytes (not a ~130 byte text pointer). `repo sync` may later report the file as modified;
that is expected and harmless.

## Tinker Board 3N (Android 16)

Tinker Board 3N uses its own release manifests (the sources differ from Tinker Board 3 in a few repositories; the branches
`android16-rockchip-3N` / `android14-rockchip-3N` hold those commits). The steps are the same as above (install git-lfs first,
place both trees side by side in the same parent directory):

```sh
# Android 16 tree
repo init -u https://github.com/TinkerBoard-Android/rockchip-android-manifest.git -b android16-rockchip -m tinker_board_3N-android16-1.0.1.xml
repo sync -c -j8

# Android 14 tree (vendor-side sources)
repo init -u https://github.com/TinkerBoard-Android/rockchip-android-manifest.git -b android14-rockchip -m tinker_board_3N-android16-1.0.1-vendor.xml
repo sync -c -j8
```

## Signing key note

`vendor/rockchip/platform/apex/com.rockchip.fwkservices.*` is a **public development key set** (see `apex/DEV_KEY_README.md`
in that repository). Generate your own keys for production builds.
