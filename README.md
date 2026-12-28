# rockchip-android-manifest

Manifests for Tinker Board Android builds. Branch `android16-rockchip` holds the Android 16 manifests
(`default.xml` and one file per release, e.g. `tinker_board_3-android16-1.0.1.xml`).

## Android 16: git-lfs is required

`vendor/rockchip/common/apps` stores `Chromium/Chromium.apk` (about 260 MB) with Git LFS.
Install git-lfs **and pass `--git-lfs` to `repo init`**. By default Repo skips Git LFS files, so the checkout would contain a
small text pointer file instead of the apk and the build fails.

```sh
sudo apt install git-lfs && git lfs install
repo init --git-lfs -u https://github.com/TinkerBoard-Android/rockchip-android-manifest.git -b android16-rockchip -m tinker_board_3-android16-1.0.1.xml
repo sync -c -j8
ls -l vendor/rockchip/common/apps/Chromium/Chromium.apk   # about 260 MB, not about 130 bytes
```

Keep `-m` whenever you run `repo init` again. Without it Repo switches back to `default.xml`, which follows the branch tip instead of the release.

If the apk is only a few bytes, the project was checked out without LFS. `repo init --git-lfs` only affects projects that are
checked out afterwards, so fix the existing one by hand:

```sh
cd vendor/rockchip/common/apps
git config --unset-all filter.lfs.smudge
git config --unset-all filter.lfs.process
git lfs install --local --force
git lfs pull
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

## Signing key note

`vendor/rockchip/platform/apex/com.rockchip.fwkservices.*` is a **public development key set** (see `apex/DEV_KEY_README.md`
in that repository). Generate your own keys for production builds.
