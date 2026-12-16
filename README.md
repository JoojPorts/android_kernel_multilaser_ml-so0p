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
## Troubleshooting

### ABI whitelist file not found

During compilation, you may encounter the following error:

```text
ERROR: '/buildbot/src/android/common-android13-5.15-2022-10/out/android13-5.15/common/abi_symbollist.raw' whitelist file not found
```

**Cause:**

The `ml-so0p_halium_defconfig` may contain an inherited `CONFIG_TRIM_UNUSED_KSYMS` setting that references an ABI whitelist file from the original Android Common Kernel build environment.

This file is not available in an independent kernel build.

**Fix:**

Disable `CONFIG_TRIM_UNUSED_KSYMS` in the Halium DefConfig:

```bash
scripts/config \
    --file arch/arm64/configs/ml-so0p_halium_defconfig \
    -d TRIM_UNUSED_KSYMS
```

Regenerate the configuration:

```bash
make O=out-halium ARCH=arm64 ml-so0p_halium_defconfig
make O=out-halium ARCH=arm64 olddefconfig
```

Verify that the option is disabled:

```bash
grep CONFIG_TRIM_UNUSED_KSYMS out-halium/.config
```

Expected output:

```text
# CONFIG_TRIM_UNUSED_KSYMS is not set
```

This change applies only to the Halium configuration. The Stock DefConfig remains unchanged.
```

### OpenSSL ENGINE linker errors

During kernel compilation on Fedora, you may encounter linker errors in `scripts/extract-cert.c`:

```text
undefined reference to `ENGINE_load_builtin_engines'
undefined reference to `ENGINE_by_id'
undefined reference to `ENGINE_init'
undefined reference to `ENGINE_ctrl_cmd_string'
undefined reference to `ENGINE_ctrl_cmd'
collect2: error: ld returned 1 exit status
```

**Cause:**

The older Android Common Kernel 5.15 build scripts use OpenSSL ENGINE functions that are no longer directly available in newer OpenSSL versions.

**Fix:**

Define `OPENSSL_ENGINE_STUBS` in `HOSTCFLAGS` when building the kernel host scripts:

```bash
make -j"$(nproc)" O=out-halium ARCH=arm64 \
    HOSTCFLAGS="-O2 -DOPENSSL_ENGINE_STUBS" \
    scripts
```

Then compile the kernel using the same host compiler flag:

```bash
make -j"$(nproc)" O=out-halium ARCH=arm64 \
    HOSTCFLAGS="-O2 -DOPENSSL_ENGINE_STUBS" \
    Image.gz dtbs modules
```

**Note:** OpenSSL deprecation warnings may still appear. They do not necessarily indicate a build failure.

This workaround was tested with OpenSSL 4.0.4 on Fedora.
```

### ARM64 cross-compiler configuration

During compilation, you may encounter:

```text
gcc: error: unrecognized command-line option '-mlittle-endian'
```

**Cause:**

The build system is using the host GCC (x86_64) instead of an ARM64 cross-compiler.

**Fix:**

Verify that the ARM64 cross-compiler is available:

```bash
command -v aarch64-linux-gnu-gcc
aarch64-linux-gnu-gcc --version
```

Apply the Halium DefConfig and synchronize the configuration:

```bash
make O=out-halium ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu- \
    ml-so0p_halium_defconfig

make O=out-halium ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu- \
    olddefconfig
```

Then compile the kernel:

```bash
make -j"$(nproc)" O=out-halium ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu- \
    HOSTCFLAGS="-O2 -DOPENSSL_ENGINE_STUBS" \
    Image.gz dtbs modules
```

**Explanation:**

- `CROSS_COMPILE` selects the ARM64 cross-compiler.
- `olddefconfig` synchronizes the configuration with the kernel's Kconfig files.
- `HOSTCFLAGS` applies the OpenSSL compatibility workaround to host-side utilities.

No changes to the Stock DefConfig are required.

### OpenSSL signing key generation error

During kernel compilation, you may encounter:

```text
error:03000098:digital envelope routines:do_sigver_init:invalid digest
make[2]: *** [../certs/Makefile:94: certs/signing_key.pem] Error 1
```

**Cause:**

The kernel build system cannot generate its module-signing key using the installed OpenSSL version.

**Fix:**

Disable automatic module signing in the Halium DefConfig:

```bash
scripts/config \
    --file arch/arm64/configs/ml-so0p_halium_defconfig \
    -d MODULE_SIG \
    -d MODULE_SIG_ALL \
    -d MODULE_SIG_FORCE
```

Apply the Halium DefConfig:

```bash
make O=out-halium ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu- \
    ml-so0p_halium_defconfig
```

Synchronize the configuration:

```bash
make O=out-halium ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu- \
    olddefconfig
```

Verify that module signing is disabled:

```bash
grep -E 'CONFIG_MODULE_SIG' out-halium/.config
```

Expected output:

```text
# CONFIG_MODULE_SIG is not set
```

Then run the kernel build:

```bash
make -j"$(nproc)" O=out-halium ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu- \
    HOSTCFLAGS="-O2 -DOPENSSL_ENGINE_STUBS" \
    Image.gz dtbs modules
```

**Explanation:**

- `CONFIG_MODULE_SIG` controls kernel module signature support.
- `CONFIG_MODULE_SIG_ALL` controls automatic signing of modules during the build.
- `CONFIG_MODULE_SIG_FORCE` enforces module signature verification.
- Disabling these options avoids the failing automatic signing-key generation step.

**Note:** Modules built with this configuration are not cryptographically signed. This change applies only to the Halium DefConfig; the Stock DefConfig remains unchanged.

### WireGuard format error with GCC 16

During kernel compilation, you may encounter errors similar to:

```text
drivers/net/wireguard/timers.c:47:17: error: format '%d' expects argument of type 'int', but argument has type 'long unsigned int' [-Werror=format=]
cc1: all warnings being treated as errors
```

**Cause:**

The WireGuard timer implementation uses `%d` to print values whose actual type is `unsigned long`.

Since the kernel treats format warnings as errors, compilation stops.

**Fix:**

Edit `drivers/net/wireguard/timers.c` and correct the format specifiers for the affected values:

```diff
- pr_debug("%s: Handshake for peer %llu (%pISpfsc) did not complete after %d attempts, giving up\n",
+ pr_debug("%s: Handshake for peer %llu (%pISpfsc) did not complete after %lu attempts, giving up\n",

- pr_debug("%s: Handshake for peer %llu (%pISpfsc) did not complete after %d seconds, retrying (try %d)\n",
+ pr_debug("%s: Handshake for peer %llu (%pISpfsc) did not complete after %lu seconds, retrying (try %d)\n",

- pr_debug("%s: Retrying handshake with peer %llu (%pISpfsc) because we stopped hearing back after %d seconds\n",
+ pr_debug("%s: Retrying handshake with peer %llu (%pISpfsc) because we stopped hearing back after %lu seconds\n",

- pr_debug("%s: Zeroing out all keys for peer %llu (%pISpfsc), since we haven't received a new one in %d seconds\n",
+ pr_debug("%s: Zeroing out all keys for peer %llu (%pISpfsc), since we haven't received a new one in %lu seconds\n",
```

**Explanation:**

- `%d` is used for `int`.
- `%lu` is used for `unsigned long`.
- The `try %d` field remains unchanged because the corresponding attempt counter is not one of the reported mismatches.

After applying the changes, rebuild the kernel:

```bash
make -j"$(nproc)" O=out-halium ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu- \
    HOSTCFLAGS="-O2 -DOPENSSL_ENGINE_STUBS" \
    Image.gz dtbs modules
```

**Note:** This correction changes only the WireGuard debug messages. It does not disable compiler warnings or alter the kernel's runtime networking behavior.

### Block I/O Cost format error with GCC 16

During kernel compilation, you may encounter:

```text
../block/blk-iocost.c:3046:37: error: format '%u' expects argument of type 'unsigned int', but argument has type 'long unsigned int' [-Werror=format=]

../block/blk-iocost.c:3056:34: error: format '%u' expects argument of type 'unsigned int', but argument has type 'long unsigned int' [-Werror=format=]
```

**Cause:**

The `block/blk-iocost.c` implementation uses `%u` to print expressions that return `unsigned long`.

GCC 16 detects this format mismatch, and `-Werror=format` turns the warning into a compilation error.

**Fix:**

Edit `block/blk-iocost.c` and change the two format specifiers:

```diff
- seq_printf(sf, "%s %u\n", dname, iocg->cfg_weight / WEIGHT_ONE);
+ seq_printf(sf, "%s %lu\n", dname, iocg->cfg_weight / WEIGHT_ONE);

- seq_printf(sf, "default %u\n", iocc->dfl_weight / WEIGHT_ONE);
+ seq_printf(sf, "default %lu\n", iocc->dfl_weight / WEIGHT_ONE);
```

**Explanation:**

- `%u` is used for `unsigned int`.
- `%lu` is used for `unsigned long`.
- The correction matches the format specifiers to the actual expression types.

After applying the changes, rebuild the kernel:

```bash
make -j"$(nproc)" O=out-halium ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu- \
    HOSTCFLAGS="-O2 -DOPENSSL_ENGINE_STUBS" \
    Image.gz dtbs modules
```

**Note:** This patch only corrects the format specifiers in the Block I/O Cost debug output. It does not disable compiler warnings or change the underlying I/O scheduling logic.

### Pahole / BTF generation error

During kernel compilation, you may encounter:

```text
BTF: .tmp_vmlinux.btf: pahole (pahole) is not available
Failed to generate BTF for vmlinux
Try to disable CONFIG_DEBUG_INFO_BTF
```

**Cause:**

The kernel build system attempts to generate BTF (BPF Type Format) information, but the `pahole` utility is not installed or available in the build environment.

**Fix:**

Disable BTF generation in the Halium DefConfig:

```bash
scripts/config \
    --file arch/arm64/configs/ml-so0p_halium_defconfig \
    -d DEBUG_INFO_BTF \
    -d DEBUG_INFO_BTF_MODULES
```

Apply the Halium DefConfig:

```bash
make O=out-halium ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu- \
    ml-so0p_halium_defconfig
```

Synchronize the configuration:

```bash
make O=out-halium ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu- \
    olddefconfig
```

Verify that BTF generation is disabled:

```bash
grep -E 'CONFIG_DEBUG_INFO_BTF' out-halium/.config
```

Expected output:

```text
# CONFIG_DEBUG_INFO_BTF is not set
```

Then rebuild the kernel:

```bash
make -j"$(nproc)" O=out-halium ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu- \
    HOSTCFLAGS="-O2 -DOPENSSL_ENGINE_STUBS" \
    Image.gz dtbs modules
```

**Explanation:**

- `CONFIG_DEBUG_INFO_BTF` enables BTF generation for the kernel.
- `CONFIG_DEBUG_INFO_BTF_MODULES` enables BTF generation for kernel modules.
- Disabling these options avoids the dependency on `pahole` for this build.

**Note:** This change applies only to the Halium DefConfig. The Stock DefConfig remains unchanged. BTF debugging information will not be generated.

## Target Device

- Device: Multilaser ML-SO0P
- Architecture: ARM64
- Kernel base: Android Common Kernel 5.15

## Maintainer

JoojPorts
