# ML-SO0P Kernel Configs

Repository containing custom Linux kernel configurations for the **Multilaser ML-SO0P**.

## Available DefConfigs

| File | Description |
|---|---|
| `ml-so0p_defconfig` | Configuration based on the device's Stock kernel. |
| `ml-so0p_halium_defconfig` | Configuration adapted for Halium and Ubuntu Touch. |

## 1. Cloning the Kernel

Clone the Android Common Kernel repository:

```bash
git clone -b deprecated/android13-5.15-2023-02 \
    https://github.com/aosp-mirror/kernel_common.git kernel
```

Enter the kernel source directory:

```bash
cd kernel
```

## 2. Cloning the Configs

Clone this repository inside the kernel source tree:

```bash
git clone https://github.com/JoojPorts/android_kernel_multilaser_ml-so0p-configs.git configs
```

## 3. Installing the DefConfigs

Copy the desired configuration into the kernel's configuration directory.

**Stock:**

```bash
cp configs/ml-so0p_defconfig arch/arm64/configs/
```

**Halium / Ubuntu Touch:**

```bash
cp configs/ml-so0p_halium_defconfig arch/arm64/configs/
```

## 4. Applying a Configuration

**Stock:**

```bash
make ARCH=arm64 ml-so0p_defconfig
```

**Halium / Ubuntu Touch:**

```bash
make ARCH=arm64 ml-so0p_halium_defconfig
```

## Target Device

- Device: Multilaser ML-SO0P
- Architecture: ARM64
- Kernel base: Android Common Kernel 5.15

## Maintainer

JoojPorts
