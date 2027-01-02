<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img alt="UniXNU" src="assets/logo-light.svg" width="200">
  </picture>
</p>

<p align="center">
  <a href="https://unixnu.com"><img alt="文档" src="https://img.shields.io/badge/docs-unixnu.com-2A5BD7?logo=readthedocs&logoColor=white"></a>
  <a href="https://t.me/unixnu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-@unixnu-26A5E4?logo=telegram&logoColor=white"></a>
  <a href="https://qun.qq.com/universal-share/share?ac=1&authKey=Pubz23DOCY76nxjlGuSms2zesk4jRvas4zrXJRYk7omf7CprXbGQigLEI%2BCoYR8D&busi_data=eyJncm91cENvZGUiOiIxMTI2MTE2NzU5IiwidG9rZW4iOiJwSHJsUDN1UnN2Vi8yM210TjJRbzBIcERmcUpyOS9lb0hHVVpadWdvVFdScVpSYUFLT1YzTk5TWC9mN2xWYmtIIiwidWluIjoiMzE1MTEwOTc0MSJ9&data=_cJgr-jX9yJ2-GXwVjRN5FOhDyk5B-HAfIk5LSunbW_XkkmKqNXbpH33wzP93J0p9DI1fbjgBUrUfTVhwDcxjg&svctype=4&tempid=h5_group_info"><img alt="QQ 群" src="https://img.shields.io/badge/QQ%20Group-join-12B7F5?logo=qq&logoColor=white"></a>
  <a href="https://discord.gg/n6qdhfYPnP"><img alt="Discord" src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white"></a>
  <a href="https://x.com/UniXNU_new"><img alt="X" src="https://img.shields.io/badge/X-@UniXNU__new-000000?logo=x&logoColor=white"></a>
</p>

**本项目始终免费、自由、开源，遵循 BSD-2-Clause-Patent 协议，且不分发 Apple 或任何厂商的私有二进制与固件。请勿分发或销售包含受版权保护镜像的预编译包。**

<p align="center">
  <a href="README.md">English</a> | 简体中文
</p>

# Lenovo TB520FU 上的 macOS 27.3

联想 Yoga Tab Plus / YOGA Pad Pro（`lapis`）已能从内置 UFS 启动到 macOS 桌面。实测平台为 **SM8650 · Adreno 750v2 · 天马 2944 × 1840 · 120 Hz**，系统为 `26C5035r`。其他面板、固件和系统版本需单独验证。

[功能可用性](#功能可用性) · [开发者构建教程](#开发者构建教程) · [设备仓 dev](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/tree/dev)

**dev · B-221**　框架 [4732fa2](https://github.com/nfe613920-cmyk/UniXNU-TB520FU/commit/4732fa2) 搭配设备 [12362e9](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/commit/12362e9)。DEBUG 固件，6 GiB 内存窗口，120 Hz。USB CDC-ACM 和 USB SSH 仅限 `dev`。

B-221 使用上游 `042e974` 的框架适配和配套的 GOP/VBlank 回调。临时引导实测 NativeUfs 持久化桌面、GPU、三摄枚举和微距开关流。未纳入内存扩容和 B-220 微距优化。

> 睡后插电仍可能无法充电。B-209 和 B-221 均验证过天气启动。自动恢复窗口和长时间运行仍待验证。请先备份，仅在测试设备上使用。

## 功能可用性

下表汇总同一台设备的分项实测。各项验证来自不同版本。

| 模块 | 已通过实测 | 限制与待办 |
| --- | --- | --- |
| 启动与系统 | UEFI、UFS/APFS、桌面、Apple 账号登录、App Store 下载 | 需要匹配的系统卷、Data 和设备身份 |
| 显示与输入 | NativeMetal、双背光、触摸、主动笔、实体键、磁吸键盘和触控板 | 144 Hz 下主动笔失效，保持 120 Hz |
| 性能与电源 | 八核 SMP、EPSS 调频、温控、电池显示、浅睡和电源键唤醒 | 睡后插电不可靠，深睡和长期功耗未验收 |
| Wi-Fi 与远程登录 | 原生菜单、WPA2、DHCP、自动加入、SSH 和重启后保留开关 | 隐藏热点和组密钥轮换待测 |
| 音频与蓝牙 | 六路扬声器、内置麦克风、蓝牙配对、播放和唤醒重连 | 保留功放限幅。蓝牙语音音质欠佳，双向通话待测 |
| Iris33 视频 | H.264 720p、HEVC 720p/1080p/4K 硬编硬解，空闲挂起和恢复 | 10-bit、VP9、Safari 和长播放待测 |
| 传感器 | 环境光、加速度、重力、方向上报 | 霍尔联动待测。曾发生 ADSP 崩溃，已加失效检测，根因未定 |
| USB-C | USB 2.0 Host 已在 B-197 用双 Type-C 键盘验证供电、HID 枚举和实际输入，B-198 已纳入发布包 | DP 和 USB DAC 待测 |
| 摄像头 | 后主摄 GC13A0、微距 SC202CS、前摄 GC13A2 通过内核虚拟 UVC 1.1 接入系统。B-221 三路枚举成功，微距预览和关流各一次 | B-221 未复测连续三摄切换。微距为定焦，近摄清晰度仍待改善 |

## 开发者构建教程

请按[设备仓构建说明](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/blob/dev/BUILD.md)准备同名分支、匹配的 UEFI 和 23 项 addon，分别配置输入和输出目录。在工作区根目录执行以下命令。构建目标为 DEBUG 固件和 DEVELOPMENT XNU，页大小为 16 KiB。

```bash
export TB520FU_CAMERA_DIR="$PWD/repos/proprietary_vendor_lenovo_TB520FU/proprietary/vendor/lib64/camera"
export TB520FU_LIVE_DTB="$PWD/inputs/tb520fu/device-dump/live.dtb"
./work/tb520fu/build-tb520fu.sh dev
```

相机输入须与实机匹配。B-221 双系统临时引导使用 `native-ufs-root=1` 和 `data-persist=2`，保留 120 Hz。请核对本地配置，旧配置可能仍限制天气启动。

<details>
<summary>历史复现 · 旧版 dev 的 23 项 addon 构建步骤</summary>

以下步骤固定到旧版开发提交，包含当时的天气限制。请使用独立目录，勿将旧参数用于当前分支或发布包。

### 1. 固定源码版本

在 Ubuntu 24.04 x86_64 上使用同一个 Bash 会话和全新 Linux 目录。Windows 可先在 PowerShell 7 执行 `wsl.exe -d Ubuntu-24.04`。已有工作区请保留原配置和产物。先检查可用磁盘与内存，资源有限时调低并行度。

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

### 2. 准备本机输入

在 `$I` 下放置本人有权使用的文件。需要原厂环境导出的二进制实时设备树、匹配的 Apple IPSW、ZUI vendor 蓝牙与 Iris 固件，以及与现有布局匹配的打包 Data 种子 `data.dbr`。另需本机原有的非零 64 位平台种子和第 5 步的签名运行时。仓库不提供这些私有输入。确认设备树包含 `qcom,lapis-qrd`。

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

### 3. 配置 arm64e 工具链

先审阅 [安装器](scripts/linux/setup-toolchain.py) 和系统包清单，再在专用环境运行。内核另用打过补丁的 Clang。探针必须通过 `0xc0000002` 检查，否则核对 `CROSS_CLANG` 和 LLVM 补丁。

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

### 4. 准备 UEFI 和内核配置

以下补丁在全新 UEFI 目录只应用一次。按提示输入原平台种子，不要公开该值。TOML 中的相对路径以配置文件目录为准。核对配置为 `tb520fu_macos` 和 `26C5035r`。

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

### 5. 组装 23 项 addon

若已有匹配的 `$I/runtime/addon.bin` 与 `$I/runtime/owner.bin`，可直接执行下方清单校验。否则展开以下步骤。

<details>
<summary>从本人签名的基础图形包组装</summary>

准备含 NativeMetal 与 Adreno 固件的 `$I/gpu-addon.bin` 和对应的 `$I/owner-trust-cache.bin`。需自行准备 MacOSX26.1 SDK、arm64e ld64、rcodesign、原厂 vendor 下的 ADSP 分片、功放配置和 `etc/sensors`，以及 linux-firmware 20260916 的 WCN7850 三个文件 `amss.bin`、`board-2.bin`、`m3.bin`。参阅 [HAL 构建脚本](https://github.com/nfe613920-cmyk/UniXNU-tb520fu-device/blob/dev/scripts/build-tb520fu-audio-hal.sh)。先签入当前音频驱动，再加入 Wi-Fi 和传感器。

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

核对路径、重复项和摘要。签名或输入不同会改变摘要。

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

### 6. 编译并打包

保持 `board.toml` 原样。下方复用测试版的进程限制，同时限制 mobileactivationd、cryptexd 和天气。仅在所有输入与本机匹配时继续。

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

### 7. 验收镜像

对照本轮报告并逐字节核对 FAT 内容。最后打印的 `$IMG` 即引导镜像。若启动参数超出 1000 字节，检查重复项，勿直接截断。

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

**实机测试。** 如需实机测试，先备份并核对设备型号、序列号与镜像哈希。仅在支持临时引导、已有匹配系统的测试机上使用 `fastboot -s "$SERIAL" boot "$IMG"`，其中 `SERIAL` 为本人核对的目标序列号。Windows 端先将镜像复制到本地并复核哈希。临时引导仍可能写入 Data。禁止刷写或擦除分区，不要分享含个人数据的镜像。

提交问题或 [PR](CONTRIBUTING.md) 时请附两仓提交号、面板、复现步骤和脱敏日志。框架说明见 [构建](docs/zh/building.md) 和 [移植](docs/zh/porting/index.md)。

## 上游项目与许可

[UniXNU](https://github.com/UniXNU/UniXNU) 提供共享构建工具、XNU 补丁和 UEFI 加载器。图形栈基于 [Adreno740](https://github.com/UniXNU/Adreno740) 与 [NativeMetal](https://github.com/UniXNU/NativeMetal)。

BSD-2-Clause-Patent，详见 [LICENSE](LICENSE)。macOS 27 配置参考了 [macOS-DroidVM](https://github.com/Droid-VM/macOS-DroidVM) 的内核补丁与 Data 种子方案。
