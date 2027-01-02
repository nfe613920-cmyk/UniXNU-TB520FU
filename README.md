<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img alt="UniXNU" src="assets/logo-light.svg" width="200">
  </picture>
</p>

<p align="center">
  <a href="https://unixnu.com"><img alt="Documentation" src="https://img.shields.io/badge/docs-unixnu.com-2A5BD7?logo=readthedocs&logoColor=white"></a>
  <a href="https://t.me/unixnu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-@unixnu-26A5E4?logo=telegram&logoColor=white"></a>
  <a href="https://qun.qq.com/universal-share/share?ac=1&authKey=Pubz23DOCY76nxjlGuSms2zesk4jRvas4zrXJRYk7omf7CprXbGQigLEI%2BCoYR8D&busi_data=eyJncm91cENvZGUiOiIxMTI2MTE2NzU5IiwidG9rZW4iOiJwSHJsUDN1UnN2Vi8yM210TjJRbzBIcERmcUpyOS9lb0hHVVpadWdvVFdScVpSYUFLT1YzTk5TWC9mN2xWYmtIIiwidWluIjoiMzE1MTEwOTc0MSJ9&data=_cJgr-jX9yJ2-GXwVjRN5FOhDyk5B-HAfIk5LSunbW_XkkmKqNXbpH33wzP93J0p9DI1fbjgBUrUfTVhwDcxjg&svctype=4&tempid=h5_group_info"><img alt="QQ Group" src="https://img.shields.io/badge/QQ%20Group-join-12B7F5?logo=qq&logoColor=white"></a>
  <a href="https://discord.gg/n6qdhfYPnP"><img alt="Discord" src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white"></a>
  <a href="https://x.com/UniXNU_new"><img alt="X" src="https://img.shields.io/badge/X-@UniXNU__new-000000?logo=x&logoColor=white"></a>
</p>

<p align="center">
  English | <a href="README.zh-CN.md">简体中文</a>
</p>

# macOS 27.3 on Lenovo TB520FU

The Lenovo Yoga Tab Plus / YOGA Pad Pro (`lapis`) boots from internal UFS to the macOS desktop. Tested on **SM8650 · Adreno 750v2 · Tianma 2944 × 1840 · 120 Hz**, build `26C5035r`. Other panels, firmware revisions and OS builds need separate validation.

[Hardware support](#hardware-support) · [Developer build guide](#developer-build-guide) · [Device repository · dev](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/tree/dev)

**dev · B-221** pairs framework [4732fa2](https://github.com/nfe613920-cmyk/UniXNU-TB520FU/commit/4732fa2) with device [12362e9](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/commit/12362e9). This build uses DEBUG firmware, a 6 GiB memory window and 120 Hz output. USB CDC-ACM and SSH over USB are confined to `dev`.

B-221 pairs upstream `042e974` with the corresponding GOP and VBlank callbacks. A temporary boot verified a persistent NativeUfs desktop, GPU operation, enumeration of all three cameras and one macro stream cycle. Memory expansion and the B-220 macro changes remain separate.

> Weather launched in B-209 and B-221. Window restoration and extended use still need testing. Connecting power after sleep may leave the tablet uncharged. Back up first and use a test device.

## Hardware support

These results combine targeted tests on one tablet across several revisions.

| Area | Verified on hardware | Limits and open work |
| --- | --- | --- |
| Boot and OS | UEFI, UFS/APFS, desktop, Apple Account sign-in, App Store downloads | Requires matching system and Data volumes and local device identity |
| Display and input | NativeMetal, dual backlight, touch, active pen, buttons, magnetic keyboard and trackpad | Use 120 Hz. The pen stops working at 144 Hz |
| CPU and power | Eight cores, EPSS scaling, thermal control, battery gauge, shallow sleep and power-key wake | Charging after sleep is unreliable. Deep sleep and long idle tests remain open |
| Wi-Fi and Remote Login | Native menu, WPA2, DHCP, auto-join, SSH and settings across reboot | Hidden networks and group rekeying need tests |
| Audio and Bluetooth | Six speaker channels, internal mic, Bluetooth pairing, playback and reconnect after wake | Keep amplifier limits. Voice quality is poor and two-way calls need testing |
| Iris33 video | Hardware encode/decode for H.264 720p and HEVC 720p/1080p/4K, idle suspend/resume | 10-bit, VP9, Safari and extended playback unverified |
| Sensors | Ambient light, acceleration, gravity and orientation reports | Hall events unverified. ADSP failure detection is in place, crash cause still open |
| USB-C | A USB-C keyboard powered up, enumerated as HID and accepted typing in B-197. B-198 includes the fixes | DP and USB DAC unverified |
| Cameras | Rear GC13A0, macro SC202CS and front GC13A2 enumerated via kernel UVC 1.1 in B-221. Macro preview started and stopped once | Repeated switching was tested on B-207. Fixed-focus macro clarity remains open |

## Developer build guide

Follow the [device build guide](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/blob/dev/BUILD.md) to prepare matching branches, UEFI, the 23-entry addon and separate input configurations and output trees. Run the following from the workspace root. This builds DEBUG firmware with DEVELOPMENT XNU and 16 KiB pages.

```bash
export TB520FU_CAMERA_DIR="$PWD/repos/proprietary_vendor_lenovo_TB520FU/proprietary/vendor/lib64/camera"
export TB520FU_LIVE_DTB="$PWD/inputs/tb520fu/device-dump/live.dtb"
./work/tb520fu/build-tb520fu.sh dev
```

Use matching CamX modules and the live device tree. The B-221 dual-boot test used `native-ufs-root=1`, `data-persist=2` and 120 Hz. Check local settings for an older Weather restriction.

<details>
<summary>Historical walkthrough for the older dev build with 23 addon entries</summary>

The steps below pin older development revisions and retain their Weather restriction. Use a separate directory. Keep these settings out of current builds and release packages.

### 1. Pin the sources

Use a fresh directory on a Linux filesystem and one Bash session on Ubuntu 24.04 x86_64. On Windows, run `wsl.exe -d Ubuntu-24.04` from PowerShell 7 first. Keep existing builds separate. Check free disk space and memory and reduce parallelism if needed.

```bash
set -euo pipefail
umask 077
sudo apt-get update
sudo apt-get install -y git curl ca-certificates python3 python3-venv python3-pip \
  build-essential cmake ninja-build clang-18 llvm-18 lld-18 nasm acpica-tools \
  device-tree-compiler mtools dosfstools gzip xz-utils zstd unzip patch
ROOT="$HOME/lapis-build"
mkdir "$ROOT"
F="$ROOT/work/dev"
I="$ROOT/inputs/tb520fu"
T="$ROOT/build/linux-mach-o"
export UNIXNU_DEVICE="$ROOT/work/tb520fu" UNIXNU_OUT="$ROOT/build/tb520fu-dev"
D="$UNIXNU_DEVICE"
U="$UNIXNU_OUT/uefi-sheng"
export TMPDIR="$UNIXNU_OUT/tmp" PYTHONDONTWRITEBYTECODE=1
mkdir -p "$ROOT/work" "$I" "$T" "$TMPDIR"
checkout_pin() {
  git clone --no-checkout "$1" "$2"
  git -C "$2" checkout --detach "$3"
}
checkout_pin https://github.com/nfe613920-cmyk/UniXNU-TB520FU.git "$F" 3de9aa3c3f7d85db5a03e8f38a7c7552c939a116
checkout_pin https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device.git "$D" 88a410cbdda511466cc20c1f9eeb80fcc07a5a2f
checkout_pin https://github.com/UniXNU/uefi-sheng.git "$U" 66421cb7bb5694843aec8de1ca3d1de4c20cca38
git -C "$F" submodule update --init --recursive
git -C "$D" submodule update --init --recursive
cd "$F"
```

### 2. Supply local inputs

Under `$I`, supply your own binary live device tree from stock Android, matching Apple IPSW, ZUI Bluetooth and Iris firmware, and a packed `data.dbr` seed for the installed Data layout. You also need the original nonzero 64-bit platform seed and signed runtime from step 5. These private inputs are excluded from Git. Confirm the device tree reports `qcom,lapis-qrd`.

```bash
export TB520FU_BT_FW="$I/firmware/vendor/bt_firmware/image"
for file in "$I/device-dump/live.dtb" "$I/UniversalMac_27.3_26C5035r_Restore.ipsw" \
  "$TB520FU_BT_FW/hmtbtfw20.tlv" "$TB520FU_BT_FW/hmtnv20_Lapis.bin" "$I/data.dbr"; do
  test -s "$file" || { echo "Missing $file"; exit 1; }
done
fdtget -t s "$I/device-dump/live.dtb" / compatible
(cd "$D" && python3 -B tests/check_wifi_dtb.py "$I/device-dump/live.dtb" &&
 python3 -B tests/check_bt_dtb.py "$I/device-dump/live.dtb")
export TB520FU_VPU_FW="$I/firmware/vendor/firmware/vpu33_4v.mbn"
test -s "$TB520FU_VPU_FW"
```

### 3. Prepare the arm64e toolchain

Review the [installer](scripts/linux/setup-toolchain.py) and its package list before running it in a dedicated environment. Build a separate patched Clang for the kernel. If the `0xc0000002` check fails, inspect `CROSS_CLANG` and the LLVM patches.

```bash
cd "$F"
export UNIXNU_TOOLCHAIN=/opt/unixnu-linux
python3 scripts/linux/setup-toolchain.py --print-packages
sudo env TMPDIR="$T" PYTHONUNBUFFERED=1 python3 scripts/linux/setup-toolchain.py \
  --package-manager apt -j 4 2>&1 | tee "$T/setup.log"
python3 scripts/linux/setup-toolchain.py --check
for tool in clang ld libtool nm lipo mig iig; do xcrun --find "$tool"; done
```

```bash
L="$T/llvm-project"
git clone --filter=blob:none --no-checkout https://github.com/llvm/llvm-project.git "$L"
git -C "$L" checkout --detach 58c46bae21181fb4240cf964461bea738d96d50e
for p in "$F/scripts/linux/llvm-xnu-builtin-type.patch" \
  "$D/patches/llvm/0001-llvm-ptrauth-null-values.patch" \
  "$D/patches/llvm/0002-arm64e-kernel-abi.patch"; do
  git -C "$L" apply --check "$p"
  git -C "$L" apply "$p"
done
cmake -G Ninja -S "$L/llvm" -B "$T/obj" -DCMAKE_BUILD_TYPE=Release \
  -DLLVM_ENABLE_PROJECTS=clang -DLLVM_TARGETS_TO_BUILD=AArch64 \
  -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_INCLUDE_TESTS=OFF -DLLVM_INCLUDE_EXAMPLES=OFF \
  -DLLVM_INCLUDE_BENCHMARKS=OFF -DLLVM_PARALLEL_LINK_JOBS=1 \
  -DCMAKE_INSTALL_PREFIX="$T/llvm-arm64e"
ninja -C "$T/obj" -j4 install-clang install-clang-resource-headers
export CROSS_CLANG="$T/llvm-arm64e/bin/clang"
echo 'int probe(void) { return 42; }' | "$CROSS_CLANG" -target arm64e-apple-macos26.0 \
  -mllvm -arm64e-kernel-abi -x c -c - -o "$T/probe.o"
python3 - "$T/probe.o" <<'PY'
import struct, sys
with open(sys.argv[1], 'rb') as f:
    assert struct.unpack('<III', f.read(12)) == (0xfeedfacf, 0x100000c, 0xc0000002)
print('arm64e kernel ABI OK')
PY
```

### 4. Configure UEFI and XNU

Apply these patches once in the fresh UEFI checkout. Enter the existing platform seed privately. Relative TOML paths resolve from the config directory. Check the selected target is `tb520fu_macos` for `26C5035r`.

```bash
cd "$F"
cp -a "$D/firmware/overlay/." "$U/"
for p in "$D/firmware/0001-simplefb-validate-region-and-propagate-gop-errors.patch" \
         "$D/firmware/0002-bootshim-unxnfat1-mailbox.patch"; do
  git -C "$U" apply --check "$p"
  git -C "$U" apply "$p"
done
test -f "$U/Resources/Configs/tb520fu.toml"
export CLANG_BIN=/usr/lib/llvm-18/bin
OS=macos-27.3-26C5035r
CFG="$I/unixnu.local.toml"
read -rsp 'Local platform seed (1-16 hex digits, no 0x): ' seed
echo
[[ "$seed" =~ ^[[:xdigit:]]{1,16}$ && "$seed" =~ [1-9a-fA-F] ]] || exit 1
export UNIXNU_UNIQUE_CHIP_ID="$seed"
unset seed
cat > "$CFG" <<'TOML'
[build]
device = "../../work/tb520fu"
dtb = "device-dump/live.dtb"
ipsw = "UniversalMac_27.3_26C5035r_Restore.ipsw"
kernelcache = "../../build/tb520fu-dev/ipsw/26C5035r/kernelcache.decompressed"
gpu_backend = "native"
jobs = 4
target = "DEBUG"
uefi = "../../build/tb520fu-dev/uefi-sheng"
data_ramdisk = "data.dbr"
TOML
./unixnu defconfig tb520fu_macos_defconfig -D "$D" --os "$OS" --config "$CFG"
./unixnu fetch --os "$OS" --config "$CFG"
./unixnu status --json --os "$OS" --config "$CFG"
./unixnu ipsw info --os "$OS" --config "$CFG"
./unixnu ipsw fetch KernelCache --os "$OS" --config "$CFG"
KC="$UNIXNU_OUT/ipsw/26C5035r/kernelcache.decompressed"
echo "d1003b5143ffd88439b4d45b6017f587171cfe6855660bed05370a2ea5db9fe9  $KC" | sha256sum -c -
```

### 5. Assemble the 23-entry addon

If you already have a matching `$I/runtime/addon.bin` and `$I/runtime/owner.bin`, skip to the manifest check. Otherwise expand the steps below.

<details>
<summary>Assemble from your signed graphics package</summary>

Supply `$I/gpu-addon.bin` with NativeMetal and Adreno firmware and the corresponding `$I/owner-trust-cache.bin`. Provide the MacOSX26.1 SDK, arm64e ld64, rcodesign, stock vendor ADSP segments, amplifier config and `etc/sensors`, plus WCN7850 `amss.bin`, `board-2.bin` and `m3.bin` from linux-firmware 20260916. See the [HAL build script](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/blob/dev/scripts/build-tb520fu-audio-hal.sh). Sign the current audio driver before adding Wi-Fi and sensor files.

```bash
R="$I/runtime"
mkdir "$R"
test -x "$T/apple-ld64/bin/aarch64-apple-darwin-ld"
test -x "$T/apple-ld64/bin/rcodesign"
bash "$D/scripts/build-tb520fu-audio-hal.sh" "$F" "$T" "$I/sdk/MacOSX26.1.sdk" \
  "$I/owner-trust-cache.bin" "$R/hal"
python3 -B "$D/scripts/make-tb520fu-audio.py" "$F" "$I/gpu-addon.bin" \
  "$I/firmware/vendor" "$R/audio.bin" --hal "$R/hal/Tb520fuAudio.driver"
python3 -B "$D/scripts/make-tb520fu-wifi.py" "$F" "$R/audio.bin" \
  "$I/wcn7850/amss.bin" "$R/bdf.bin" --wcn7850
cp "$R/hal/owner.bin" "$R/owner.bin"
python3 -B "$D/scripts/make-tb520fu-sensor-pack.py" \
  --vendor-sensors "$I/firmware/vendor/etc/sensors" --out "$R/sensors/sensors.pack"
python3 -B "$F/scripts/addon-add-dir.py" "$R/bdf.bin" "$R/addon.bin" Adsp "$R/sensors"
```

</details>

Check the paths, uniqueness and hashes. Signing or changing inputs affects the hashes.

```bash
R="$I/runtime"
test -s "$R/owner.bin"
python3 - "$F" "$R/addon.bin" <<'PY'
from pathlib import Path
import runpy, sys
items = runpy.run_path(str(Path(sys.argv[1]) / 'scripts/addon-add-dir.py'))['read'](Path(sys.argv[2]))
paths = [name for name, _, _ in items]
print(*paths, sep='\n')
assert len(paths) == len(set(paths)) == 23
assert {'Adsp/sensors.pack','Wifi/amss.bin','Wifi/board.elf','Wifi/regdb.bin','Wifi/m3.bin'} <= set(paths)
PY
sha256sum "$R/addon.bin" "$R/owner.bin"
```

### 6. Compile and package

Keep `board.toml` unchanged. The test configuration below restricts mobileactivationd, cryptexd and Weather. Continue only with inputs matching your tablet.

```bash
cd "$F"
OUT="$UNIXNU_OUT/tb520fu/$OS/tb520fu_macos"
./unixnu kernel --config "$CFG" 2>&1 | tee "$UNIXNU_OUT/kernel.log"
./unixnu build package --config "$CFG"
./unixnu build firmware --config "$CFG" 2>&1 | tee "$UNIXNU_OUT/firmware.log"
test -s "$OUT/kernel/kernel.macho"
FD="$U/Build/tb520fuPkg/DEBUG_CLANGPDB/FV/SILICIUM_UEFI.fd"
test "$(stat -c %s "$FD")" = 3145728
./unixnu payload --config "$CFG" --out "$UNIXNU_OUT" \
  --gpu-addon "$R/addon.bin" --owner-trust-cache "$R/owner.bin" \
  --kernel-arg deny-exec=/usr/libexec/mobileactivationd,/usr/libexec/cryptexd,/System/Applications/Weather.app/Contents/MacOS/Weather
./unixnu bootimg --config "$CFG" --out "$UNIXNU_OUT"
```

### 7. Verify the image

Compare the generated reports and FAT contents. The last path printed, `$IMG`, is the boot image. If boot arguments exceed 1000 bytes, check for duplicates instead of truncating them.

```bash
IMG="$OUT/boot/boot.img"
FAT="$OUT/payload/payload.img"
python3 - "$OUT" "$I" <<'PY'
from pathlib import Path
import hashlib, json, sys
out, inputs = map(Path, sys.argv[1:])
boot = json.loads((out/'boot/boot.json').read_text())
payload = json.loads((out/'payload/payload.json').read_text())
def digest(path):
    return hashlib.sha256(path.read_bytes()).hexdigest()
assert digest(out/'boot/boot.img') == boot['image_sha256']
assert digest(out/'payload/payload.img') == payload['payload_sha256']
assert digest(inputs/'data.dbr') == payload['data_ramdisk_sha256']
args = payload['kernel_args']
assert len(args.encode()) <= 1000
assert {'vsync=120','platform-sleep=1','wifi=6','bt=4'} <= set(args.split())
assert '/System/Applications/Weather.app/Contents/MacOS/Weather' in args
print(len(args.encode()), 'bytes', boot['image_sha256'])
PY
P=::/EFI/UniXNU/Payloads
mtype -i "$FAT" "$P/kernel.macho" | cmp - "$OUT/kernel/kernel.macho"
mtype -i "$FAT" "$P/kernel.macho.gpuaddon" | cmp - "$R/addon.bin"
mtype -i "$FAT" "$P/kernel.macho.trustcache" | cmp - "$R/owner.bin"
mtype -i "$FAT" "$P/scratch-data.img" | cmp - "$I/data.dbr"
sha256sum "$IMG"
printf '%s\n' "$IMG"
```

</details>

**Hardware tests.** For optional hardware testing, back up first and verify the model, serial and image hash. On a provisioned tablet supporting temporary boot, use `fastboot -s "$SERIAL" boot "$IMG"` with the verified target serial. On Windows, copy the image locally and verify its hash again. Temporary boot can still write to Data. Do not flash or erase partitions or share images containing personal data.

Include both commit IDs, panel, reproduction steps and redacted logs in reports or [pull requests](CONTRIBUTING.md). See [Building](docs/building.md) and [Porting](docs/porting/index.md) for framework details.

## Upstream projects and license

[UniXNU](https://github.com/UniXNU/UniXNU) provides the build tools, XNU patches and UEFI loader. Graphics support builds on [Adreno740](https://github.com/UniXNU/Adreno740) and [NativeMetal](https://github.com/UniXNU/NativeMetal).

BSD-2-Clause-Patent. See [LICENSE](LICENSE). The macOS 27 profile builds on kernel and Data seed ideas from [macOS-DroidVM](https://github.com/Droid-VM/macOS-DroidVM).
