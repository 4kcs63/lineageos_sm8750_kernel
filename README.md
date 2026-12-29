# LineageOS sm8750 (pista / SM8750) 6.6.164 内核复刻

本仓库用于在 GitHub Actions 上逐字复刻本机（realme RMX5010，代号 `pista`，SoC SM8750）正在运行的内核。

## 目标指纹（来自本机 `/proc/version` 与 `/proc/config.gz`）

| 项 | 值 |
|---|---|
| 版本串 | `6.6.164-4k-g2d6daf0b0524` |
| 源码 | `LineageOS/android_kernel_oneplus_sm8750`，分支 `lineage-24.0` |
| 精确 commit | `2d6daf0b052473a3967e57b2ac3de170656fefe9` |
| 编译器 | `Android (15071444, +pgo, +bolt, +lto, +mlgo, based on r596125) clang version 22.0.2`，LLD 22.0.2 |
| 工具链 | `prebuilts/clang/host/linux-x86` @ `android17-release` / `clang-r596125` |
| 配置基线 | `gki_defconfig` + `vendor/sun_perf.config` + `vendor/oplus/sun_perf.config` |
| 关键配置 | `CONFIG_LOCALVERSION="-4k"`、`CONFIG_LOCALVERSION_AUTO=y`、`CONFIG_LTO_NONE=y`、`CONFIG_CFI_CLANG=y`、`CONFIG_DEBUG_INFO_BTF=y` |

## 使用

Actions → `LineageOS sm8750 6.6.164 内核复刻 (pista / SM8750 / RMX5010)` → Run workflow。

产物 artifact：`lineageos-pista-6.6.164-4k`，包含 `Image`、`.config`、`System.map`、`kernel.release`。
校验步骤会强制检查 `kernel.release == 6.6.164-4k-g2d6daf0b0524` 且 `CONFIG_CC_VERSION_TEXT` 含 `r596125`。

## 本地等价命令

```bash
export PATH=$HOME/toolchains/clang-r596125/bin:$PATH
git init kernel && git -C kernel remote add origin https://github.com/LineageOS/android_kernel_oneplus_sm8750.git
git -C kernel fetch --depth=1 origin 2d6daf0b052473a3967e57b2ac3de170656fefe9
git -C kernel checkout --detach FETCH_HEAD

MAKE="make -C kernel O=$PWD/out ARCH=arm64 LLVM=1 HOSTCC=gcc HOSTCXX=g++"
mkdir -p out
$MAKE gki_defconfig
( cd out && ../kernel/scripts/kconfig/merge_config.sh -m -O . .config ../kernel/arch/arm64/configs/vendor/sun_perf.config )
$MAKE olddefconfig
( cd out && ../kernel/scripts/kconfig/merge_config.sh -m -O . .config ../kernel/arch/arm64/configs/vendor/oplus/sun_perf.config )
$MAKE olddefconfig
$MAKE -j"$(nproc)" Image
```
