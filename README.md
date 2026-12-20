# Social Harmony 

## this is a fork of HarmonyEmulator, with a focus on the bare-metal port achieved on orange pi 5 plus (rk3588) on 12/19/26. 

An emulator for **HarmonyOS 7 (`7.0.0.107`)**—powered by **Linux 6.6** and open-source **QEMU (`arm64_virt`)**—paired with a standalone management service, **`HarmonyEmulatorDashboard`**. It supports one-click deployment on both **macOS arm64 (Apple Silicon HVF)** and **Linux arm64 (KVM)** platforms. It features a real-time interactive Web console and a standard **MCP (Streamable HTTP)** interface, enabling direct integration with AI coding agents like **Fancy, Claude, or Cursor** for automated, device-level debugging.

---

## Key Features

- **Dual-Platform Hardware Virtualization**: Automatically leverages Apple **HVF** on macOS arm64 and **KVM** on Linux arm64. Achieves a cold boot to the HarmonyOS 7.0.0.107 desktop in approximately 11 seconds (includes support for pre-configured OOBE-bypass images and sparse-file rapid cloning).
- **Phone and PC Form Factors**: Utilizing a unified Linux 6.6 kernel and `initramfs` (with built-in compatibility for `erofs` and PC-based `ext2/ext4` `sys_prod.img` files), the emulator supports both **Phone** mode (modeled after the **Pura 70 Pro+ `7.0.0.107`**, 1080×2340 resolution) and **HarmonyOS PC** mode (modeled after the **MateBook Pro `HAD-W32 207.0.0.107 SP7`**, featuring a 1920×1080 multi-window desktop and SmartDock). - **Separation of Program Files from Large Image Data (Customizable Paths)**: Core programs, scripts, the Dashboard, and LaunchAgents can reside on the local disk (~40 MB). Large-scale image files and instance data disks can be persisted—pointing to an external SSD—via the `--images-dir` / `--instances-dir` flags, the `HMOS7_IMAGES_DIR` / `HMOS7_INSTANCES_DIR` environment variables, or the "Paths & MCP" page in the Web Console (which updates `config.json`).
- **Pixel-Perfect Graphics Stack**: Features a custom `virtio-gpu` DRM/KMS compositor (`native/display/`), 8-byte linear-stride alignment for `buffer_vdi` (eliminating shearing artifacts on odd-width elements like 153×153 desktop icons), and a SwiftShader Vulkan OHOS ICD wrapper layer (`native/vulkan/`).
- **True Layer-2 Ethernet Bridging (Zero NAT)**:
- Internal components—including `dhcp_client` (SA `1126`), `EthernetManager`, `NetConnManager`, `VpnManager`, and `/dev/net/tun`—are initialized independently within the guest. 
- On the host side: macOS uses `socket_vmnet --vmnet-mode=bridged` to bridge the physical network interface (e.g., `en0`), while Linux utilizes `br0` and `qemu-bridge-helper` for the same purpose. The `hdc` management channel operates via a dedicated `hdc0` interface (configured with `restrict=on` for local loopback forwarding, with no default route and no NAT).
- **Standardized Privacy Authorization for AppGallery**: Includes a hot-swappable `@kit.AppGalleryKit` `privacyManager` proxy (`native/framework/privacymanager_napi_qemu.c`). By default, it grants authorization to self-signed debug applications (such as RustDesk/Resk); this can also be toggled via the Web Console or MCP to simulate a "not-yet-consented" state for regression testing. - **One-Click Signing and Installation for Private Developers (PKI)**: Simply drag and drop or specify a local `.hap` file; the tool automatically invokes `hap-sign-tool.jar` for signing and executes `hdc install -r` to install and launch the application.
- **Standalone `HarmonyEmulatorDashboard` + MCP**: Built entirely using the Go standard library with zero external dependencies, this tool features a minimalist web-based console with light and dark themes. It supports adaptive real-time streaming (portrait for phones, landscape for PCs), mouse interactions (click/drag), path configuration, and access to HiLog, HDC Shell, the window tree, network status, and crash logs. It also includes 8 standard MCP (Model Context Protocol) tools. The native QEMU window is configured by default with `full-grab=off` and `show-cursor=on`, ensuring the mouse cursor is not captured/trapped within the window. ---

## One-Click Deployment (Ready to run immediately after cloning the code)

Running `./install.sh` will automatically handle all environment setup and image preparation—no manual copying of images required:
1. Automatically checks for and installs dependencies, such as `qemu-system-aarch64`.
2. Automatically downloads the following from the **GitHub Release (`v0.1.0`)** of this repository:
- Precompiled binaries (`harmony-emulator-dashboard-{darwin,linux}-arm64`) for your platform (~7 MB).
- A custom-developed kernel, initramfs, a 512 MiB `qemu_overlay.img`, and the associated self-signed test PKI (`hmos7-boot-overlay-arm64.tar.gz`, only 62 MB).
3. Automatically invokes `scripts/fetch-donor.sh` to retrieve the Pura 70 Pro+ `7.0.0.107` firmware package from Huawei’s official public OTA CDN. It extracts only the five read-only partitions required for verification (`system`, `vendor`, `sys_prod`, `chip_prod`, and `cust`), performing a SHA-256 checksum for each. (If you already have `update_full_base.zip` locally, you can use the `--donor-zip <path>` flag; if you already have a directory containing the images, use `--images-from <path>`.)
4. Upon the first launch, it automatically creates and formats a 4 GiB sparse `userdata.img` (which is persisted for future use). Subsequent launches will take approximately 11 seconds to reach the desktop. ### macOS arm64 (Apple Silicon)

```bash
git clone https://github.com/FrankHan052176/HarmonyEmulator.git
cd HarmonyEmulator

# 1. One-click deployment (automatically pulls binaries, initializes images, and sets up data partitions along with 5 firmware partitions)
./install.sh

# 2. (Recommended, run once) Enable Layer 2 bridged networking on `en0` (zero NAT)
sudo ./scripts/setup-bridged-macos.sh

# 3. Launch the standalone Web dashboard and MCP service (or run `./scripts/install-service.sh` to register as a persistent service)
./bin/harmony-emulator-dashboard --listen 127.0.0.1:18555
```

### Linux arm64 (Ubuntu / Debian / Fedora / Arch)

```bash
git clone https://github.com/FrankHan052176/HarmonyEmulator.git
cd HarmonyEmulator

# 1. One-click deployment (automatically installs QEMU/KVM dependencies and pulls all runtime images)
./install.sh

# 2. Grant the current user access to `/dev/kvm` (requires re-login to take effect)
sudo usermod -aG kvm "$USER"

# 3. (Recommended, run once) Configure Layer 2 bridged networking on `br0` (zero NAT)
sudo ./scripts/setup-bridged-linux.sh

# 4. Launch the standalone Web dashboard and MCP service (or run `./scripts/install-service.sh` to register as a `systemd` service)
./bin/harmony-emulator-dashboard --listen 127.0.0.1:18555
```

---

## Instructions for Obtaining and Placing `hdc` and the Signing Tool `hap-sign-tool.jar`

While running the emulator itself does not require any proprietary tools, you will need them for tasks such as communicating with the emulated device, executing shell commands, and installing `.hap` packages. **`hdc`** and the automatic signing of unsigned `.hap` files rely on **`hap-sign-tool.jar` + `UnsgnedDebugProfileTemplate.json`** (along with Java 17+).

### 1. Source of the Tools (Official Huawei Command Line Tools / DevEco Studio / OpenHarmony SDK)

- **Method A (Recommended: Official Command Line Tools Package)**:
Download the **Command Line Tools for HarmonyOS** for your specific platform (macOS ARM64 or Linux ARM64/x86_64) from the Huawei Developer Alliance. Alternatively, you can extract these tools from the SDK bundled with your existing **DevEco Studio** installation. Once extracted, the tools can be found here:
```text
command-line-tools/sdk/default/openharmony/toolchains/
├── hdc                                   # Platform-specific (ensure you use the version matching your OS, e.g., macOS ARM64 or Linux ARM64)
└── lib/
├── hap-sign-tool.jar                 # A pure Java package; compatible across all platforms (macOS, Linux, and Windows)
└── UnsgnedDebugProfileTemplate.json  # A plain-text template; compatible across all platforms
```
- **Method B (Compiling from Open Source Source Code)**:
The `hdc` tool corresponds to the OpenHarmony open-source repository [`developtools_hdc`](https://gitee.com/openharmony/developtools_hdc), while `hap-sign-tool.jar` corresponds to [`developtools_hapsigner`](https://gitee.com/openharmony/developtools_hapsigner). Both are licensed under Apache-2.0, allowing you to compile your own versions (e.g., `hdc` for Linux ARM64 or the `hap-sign-tool.jar` file). > **Regarding Cross-Platform Compatibility**: `hap-sign-tool.jar` and `UnsgnedDebugProfileTemplate.json` are standard Java/JSON files; they can be shared directly between **macOS arm64** and **Linux arm64** systems. You simply need to have Java 17+ installed on the host machine (e.g., via `brew install openjdk` or `apt install openjdk-17-jre-headless`). Only `hdc` is a native executable, so you must use the version specific to your operating system.

### 2. How to Integrate into Your Project (Choose one method; the system will automatically detect them based on priority)

#### Method 1: Place directly in the project's `tools/` directory (the most convenient option; no environment variable configuration required)

```bash
mkdir -p tools/signing

# 1) Add the `hdc` binary for your current platform (use the macOS version for macOS arm64, or the Linux version for Linux arm64).
#    Note: For the macOS version of `hdc`, you must also copy `libusb_shared.dylib` (located in the same directory)!
cp /path/to/sdk/default/openharmony/toolchains/hdc tools/hdc
cp /path/to/sdk/default/openharmony/toolchains/libusb_shared.dylib tools/libusb_shared.dylib
```
