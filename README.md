# MTKClient-Termux

[English](#english) | [简体中文](#简体中文)

<a id="简体中文"></a>
## 简体中文

这是面向 **Android / Termux** 的 MTKClient 兼容性补丁仓库，配合上游项目 [bkerler/mtkclient](https://github.com/bkerler/mtkclient) 使用。

**本仓库不是完整的 MTKClient 程序，也不是独立安装包。** 它只保存需要覆盖到上游源码中的 Termux 适配文件。它与 MTKClient GUI 项目相互独立，请勿混用两个项目的文件或安装步骤。

### 实机验证状态

目前仅在以下组合上完成验证：

| 项目 | 已验证环境 |
|---|---|
| 手机架构 | ARM64 |
| Android | 17（SDK 37） |
| Termux | GitHub 构建版 |
| Python | 3.14.11 |
| libusb | 1.0.30 |
| 上游 MTKClient | `v2.1.4.1-94-gf591dcf` |
| 目标设备 | MT6580 Preloader |
| USB VID:PID | `0e8d:2000` |
| USB 权限 | Root |
| 已验证功能 | Legacy DA Stage1 + Stage2；成功读取完整 eMMC GPT |

其他 Android 版本、芯片、USB ID 和设备组合尚未验证。以上结果不代表所有 Android 设备都能使用。

### 仓库包含的适配

| 文件 | 适配内容 |
|---|---|
| `mtkclient/Library/Connection/seriallib.py` | Android 下不导入、不枚举 `serial.tools.list_ports`；串口发现返回空列表，USB 通信使用 PyUSB。 |
| `mtkclient/Library/Connection/usblib.py` | 增加已测试 Preloader ID 的 Android sysfs 检查；指定 Termux 的 libusb 动态库路径；延迟初始化 USB backend；处理 backend 异常，并在设备类过滤扫描无结果时进行无过滤扫描。 |
| `mtkclient/Library/DA/mtk_da_handler.py` | FUSE 可选依赖不可用时，同时处理 `ImportError` 和 `OSError`。 |
| `mtkclient/Library/Filesystem/mtkdafs.py` | FUSE 无法导入时使用已有的 fallback filesystem 实现。 |

当前 sysfs 预检查针对 `0e8d:2000`。其他 Preloader/BROM USB ID 可能需要额外适配。

### 安装教程

以下步骤以 Termux 为例。建议先完成**只读 GPT 读取测试**，确认连接稳定后再研究其他操作。

#### 1. 准备 Termux 环境

建议使用 Termux 官方 GitHub 构建版或 F-Droid 版本，不要混装不同签名来源的 Termux 与插件。

打开 Termux，执行：

```sh
pkg update
pkg upgrade
pkg install git python libusb
```

确认架构：

```sh
uname -m
```

本仓库当前验证目标是 `aarch64`（ARM64），不是 ARMv7/32 位环境。

#### 2. 下载上游项目和本仓库

在 Termux 的 home 目录执行：

```sh
cd ~
git clone https://github.com/bkerler/mtkclient.git
git clone https://github.com/zeng133/MTKClient-Termux.git
```

如果目录已经存在，不要重复 clone；进入已有目录并先备份自己的修改。

#### 3. 应用 Termux 适配文件

执行：

```sh
cp -a ~/MTKClient-Termux/mtkclient/. ~/mtkclient/mtkclient/
```

这一步会把本仓库提供的适配文件复制到上游源码对应位置。两个 Git 仓库仍然保持独立。

可以检查适配文件是否已覆盖：

```sh
git -C ~/mtkclient status --short
```

#### 4. 安装 Python 依赖

进入上游项目并创建虚拟环境：

```sh
cd ~/mtkclient
python -m venv ~/mtk-venv
source ~/mtk-venv/bin/activate
python -m pip install --upgrade pip
```

然后按照上游 MTKClient 当前版本的安装说明安装其 Python 依赖。若该版本提供 `requirements.txt`，可执行：

```sh
python -m pip install -r requirements.txt
```

上游依赖可能随版本变化；如安装失败，请以 [上游仓库](https://github.com/bkerler/mtkclient) 的说明为准。本仓库不复制或维护上游完整依赖列表。

#### 5. 连接设备并检查 USB

MTK 设备需要进入 Preloader/BROM 模式。具体按键和连接方式因设备而异，请先查明目标设备的进入方式。

本仓库实测设备的 Preloader USB ID 为 `0e8d:2000`。可以在 Termux 中检查 USB 设备是否出现：

```sh
su -c 'for d in /sys/bus/usb/devices/*; do [ -f "$d/idVendor" ] || continue; echo "$(basename "$d") VID=$(cat "$d/idVendor") PID=$(cat "$d/idProduct")"; done'
```

Root 授权、内核 USB 支持和设备连接状态都会影响检测结果。仅看到 USB ID 并不代表 DA 一定能正常通信。

#### 6. 首次进行只读 GPT 测试

确认设备处于正确的 Preloader/BROM 模式后，使用 Root 启动 MTKClient。以下是已验证设备使用的命令：

```sh
su -c 'cd /data/data/com.termux/files/home/mtkclient && /data/data/com.termux/files/home/mtk-venv/bin/python -u mtk.py printgpt'
```

如果你的 Termux 安装路径或虚拟环境目录不同，请相应修改命令中的路径。也可以先在当前 Termux shell 中激活虚拟环境，再根据实际 Root 环境配置启动方式。

**预期结果：** MTKClient 识别 Preloader，完成 Legacy DA Stage1 / Stage2，并输出 eMMC GPT 分区表。实际输出会因设备而异。

### 常见问题与排查

- **找不到设备：** 确认设备确实进入 Preloader/BROM 模式；检查 USB 线、OTG/转接设备、Root 授权，以及 sysfs 中的 VID:PID。
- **出现不同的 VID:PID：** 当前适配明确验证的是 `0e8d:2000`。不要直接假定其他 ID 已受支持。
- **libusb backend 初始化失败：** 确认已安装 Termux 的 `libusb` 包，并在 Termux 环境中运行。
- **Python 模块缺失：** 检查是否在正确的虚拟环境中安装了上游依赖。
- **DA 阶段失败：** 设备型号、SoC、Preloader、DA 模式和安全配置都会影响结果；GPT 读取成功不能保证其他设备或其他操作也成功。

### 安全与验证边界

- 四个适配模块均已通过 Python 语法编译检查，`git diff --check` 通过。
- 已在上述 ARM64 Android 17 设备上连接 MT6580 Preloader，完成 Legacy DA Stage1 / Stage2，并成功读取完整 eMMC GPT。
- FUSE 适配只处理 FUSE 不可用时的导入异常；**FUSE 实际挂载尚未验证**。
- ARMv7 / 32 位兼容性不属于当前验证范围。
- 当前验证只覆盖 GPT 读取；**不代表分区写入、擦除、格式化或刷机功能已验证**。
- 修改分区或写入固件可能导致设备无法启动或数据永久丢失。操作前应确认设备型号、分区布局和备份，并充分理解所执行命令。

### 上游与许可证

- 上游项目：[bkerler/mtkclient](https://github.com/bkerler/mtkclient)
- 本仓库包含基于 GPLv3 上游项目的代码。再分发时请保留原有版权和许可证声明，详见 [LICENSE](LICENSE)。

---

<a id="english"></a>
## English

This repository provides an **Android / Termux compatibility overlay** for [bkerler/mtkclient](https://github.com/bkerler/mtkclient).

It is **not a standalone MTKClient distribution**. It contains only the Termux-specific files to copy into a separate upstream checkout. It is independent from the MTKClient GUI project.

### Tested configuration

| Item | Tested configuration |
|---|---|
| Architecture | ARM64 |
| Android | 17 (SDK 37) |
| Termux | GitHub build |
| Python | 3.14.11 |
| libusb | 1.0.30 |
| Upstream MTKClient | `v2.1.4.1-94-gf591dcf` |
| Target | MT6580 Preloader |
| USB VID:PID | `0e8d:2000` |
| USB access | Root |
| Verified operation | Legacy DA Stage1 + Stage2; complete eMMC GPT read |

Other Android versions, chipsets, USB IDs, and device configurations have not been validated.

### Included compatibility changes

| File | Change |
|---|---|
| `mtkclient/Library/Connection/seriallib.py` | Avoids importing and enumerating `serial.tools.list_ports` on Android. USB communication uses PyUSB. |
| `mtkclient/Library/Connection/usblib.py` | Adds the tested Android sysfs Preloader check, Termux libusb path, delayed backend initialization, backend error handling, and an unfiltered USB scan fallback. |
| `mtkclient/Library/DA/mtk_da_handler.py` | Handles both `ImportError` and `OSError` when optional FUSE support is unavailable. |
| `mtkclient/Library/Filesystem/mtkdafs.py` | Uses the existing fallback filesystem implementation when FUSE cannot be imported. |

### Quick setup

Install packages in Termux:

```sh
pkg update
pkg upgrade
pkg install git python libusb
```

Clone both repositories:

```sh
cd ~
git clone https://github.com/bkerler/mtkclient.git
git clone https://github.com/zeng133/MTKClient-Termux.git
```

Apply the overlay:

```sh
cp -a ~/MTKClient-Termux/mtkclient/. ~/mtkclient/mtkclient/
```

Create a virtual environment and install the upstream dependencies according to the upstream installation instructions:

```sh
cd ~/mtkclient
python -m venv ~/mtk-venv
source ~/mtk-venv/bin/activate
python -m pip install --upgrade pip
```

If the checked-out upstream version provides `requirements.txt`, install it with:

```sh
python -m pip install -r requirements.txt
```

For the validated device, the read-only GPT command was:

```sh
su -c 'cd /data/data/com.termux/files/home/mtkclient && /data/data/com.termux/files/home/mtk-venv/bin/python -u mtk.py printgpt'
```

Adjust paths for your own Termux installation. The target must be in the appropriate Preloader/BROM mode, and root USB access is required in the tested setup.

### Validation and limitations

- All four adapted Python modules passed syntax compilation; `git diff --check` passed.
- Legacy DA Stage1 and Stage2 and a complete eMMC GPT read were verified on the ARM64 Android 17 / MT6580 setup listed above.
- FUSE import fallback is implemented, but FUSE mounting has not been tested.
- ARMv7/32-bit support is not part of the current validation.
- GPT-read validation does not imply that partition writing, erasing, formatting, or flashing has been tested.

### Upstream and license

- Upstream: [bkerler/mtkclient](https://github.com/bkerler/mtkclient)
- This overlay contains code derived from the GPLv3-licensed upstream project. See [LICENSE](LICENSE) and retain original copyright and license notices when redistributing.
