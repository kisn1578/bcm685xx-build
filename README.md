# BCM685xx 纯云端编译仓库（GitHub Actions）

面向 **Broadcom BCM685xx** 系列光猫/网关的纯云端构建入口。本仓库**不存放任何源码、补丁或预编译工具**，
所有源码与工具均在 GitHub Actions 云端运行时直接拉取上游
[crysister](https://github.com/crysister) 项目编译；本地只需一个浏览器，不需要安装 Linux、Docker、Rust
或交叉编译工具链。

上游主线已合并 **FiberHome HG5382A3** 支持，并把 TEWA-1108V / HG5382A3 / NSD-G3000T 统一为同一套
单系统大分区 UBI 布局，因此本仓库从「HG5382A3 专用」升级为**覆盖全部已支持的 BCM685xx 设备**。

## 支持的设备与编译矩阵

| 设备 | SoC | U-Boot defconfig | ImmortalWrt 配置 | 设备 CONFIG |
|---|---|---|---|---|
| 天邑 TEWA-1108V (2.5G) | `BCM68560_B1` | `tewa_1108v_defconfig` | `configs/bcm685xx.config` | `tianyi_tewa_1108v` |
| 烽火 HG5382A3 (2.5G, `968560REF`) | `BCM68560_B1` | `fiberhome_hg5382a3_defconfig` | `configs/fiberhome-hg5382a3.config` | `fiberhome_hg5382a3` |
| 索尼 NSD-G3000T (10G, `968580XREF`) | `BCM68580_B0` | `sony_g3000t_defconfig`、`sony_g3000t_vmlinux_defconfig` | `configs/sony-g3000t.config` | `sony_nsd_g3000t` |

- U-Boot 按 **4 个 defconfig** 矩阵并行编译（G3000T 有 `cferam` 与 `vmlinux.lz` 两个加载地址版本）。
- ImmortalWrt 按 **3 款设备** 矩阵并行编译，每板生成 `*-squashfs-sysupgrade.itb` 与
  `*-initramfs-recovery.itb`，输出在 `bin/targets/bcmbca/generic/`。
- 路由端工具为 **aarch64-unknown-linux-musl 静态二进制**，三板通用（自动识别设备），只编译一次。

## 上游源码（全部直接拉取 crysister）

| 仓库 | 默认 ref | 在本项目中的用途 |
|---|---|---|
| [`crysister/bcm685xx-uboot`](https://github.com/crysister/bcm685xx-uboot) | `main` | U-Boot 2026.07；直接调用上游 `scripts/build-bcm685xx.sh` 分板构建，输出 `output/<board>/u-boot.bin` 与 `SHA256SUMS` |
| [`crysister/bcm685xx-immortalwrt`](https://github.com/crysister/bcm685xx-immortalwrt) | `master` | ImmortalWrt / Linux 6.18 纯源码树；`configs/*.config` 为各板配置，`feeds.conf.default` 已指向 `crysister/bcm685xx-packages` |
| [`crysister/bcm685xx-migration-tools`](https://github.com/crysister/bcm685xx-migration-tools) | `main` | `bcm685xx-migration-tools`：设备检测、分区备份、U-Boot/OpenWrt 迁移、回滚及 HG5382A3 OEM UDP 救援 |
| [`crysister/bcm685xx-factory`](https://github.com/crysister/bcm685xx-factory) | `main` | `bcm685xx-factory`：64 KiB `factory` 分区备份、解包、生成与校验（MAC / GPON SN / 光模块校准等） |

> 所有 ref 默认为上游默认分支，保证始终拉取最新上游代码；也可以在 Run workflow 时填任意分支、tag 或 commit
> （例如指向自己的 fork）来复现特定版本。

## 编译产物

| Job | Artifact | 内容 | 首次耗时（参考） |
|---|---|---|---|
| `uboot` | `uboot-<board>`（共 4 个） | `u-boot.bin`、`u-boot.dtb`、`SHA256SUMS` | 2~4 分钟/板 |
| `firmware` | `immortalwrt-<board>`（共 3 个） | `*-squashfs-sysupgrade.itb`、`*-initramfs-recovery.itb`、`sha256sums` 等 | 2~4 小时/板（单 job 上限 6 小时） |
| `tools` | `tools-bcm685xx` | `bcm685xx-migration-tools`、`bcm685xx-factory`（静态 ARMv8.0-A / cortex-a53，零 LSE 指令） | 3~6 分钟 |
| `release`（可选） | GitHub Release | 汇总以上全部产物并生成 `SHA256SUMS.txt` | <1 分钟 |

## 使用方法

1. 打开本仓库 **Actions** → 左侧选择 **Build BCM685xx (Cloud)** → **Run workflow**。
2. 选择目标设备 `board`（默认 `all`，即编译全部设备），其余开关默认全开：
   - 只想快速出 U-Boot 或工具：取消勾选 `build_firmware`；
   - 只想编译某一款设备：把 `board` 改为对应设备名，矩阵会自动跳过其它设备；
   - 想直接获得 Release 下载链接：勾选 `publish_release`，`release_tag` 留空会自动生成 `bcm685xx-YYYYMMDD-HHMM`。
3. 运行结束后，在本次运行页面底部的 **Artifacts** 下载对应产物；勾选了 `publish_release` 时也可在
   **Releases** 下载汇总包与 `SHA256SUMS.txt`。

### 运行参数

| 参数 | 默认值 | 说明 |
|---|---|---|
| `board` | `all` | `all` / `tewa-1108v` / `fiberhome-hg5382a3` / `sony-g3000t` |
| `build_uboot` | true | 编译 U-Boot（按所选设备矩阵） |
| `build_firmware` | true | 编译 ImmortalWrt（按所选设备矩阵） |
| `build_tools` | true | 编译两款路由端静态工具 |
| `publish_release` | false | 汇总产物发布到 Release |
| `release_tag` | 空 | 留空自动生成 |
| `uboot_ref` / `firmware_ref` / `tools_ref` / `factory_ref` | `main` / `master` / `main` / `main` | 对应上游仓库的分支、tag 或 commit |

## 刷机与迁移说明

- 具体分区布局、备份、迁移、回滚与救援命令，请以各上游仓库的 README 为准：
  - U-Boot 与统一 UBI 布局：[`bcm685xx-uboot/README.bcm685xx.md`](https://github.com/crysister/bcm685xx-uboot/blob/main/README.bcm685xx.md)
  - 固件与内核：[`bcm685xx-immortalwrt/README.bcm685xx.md`](https://github.com/crysister/bcm685xx-immortalwrt/blob/master/README.bcm685xx.md)
  - 迁移工具：[`bcm685xx-migration-tools/README.md`](https://github.com/crysister/bcm685xx-migration-tools/blob/main/README.md)
  - factory 分区：[`bcm685xx-factory/README.md`](https://github.com/crysister/bcm685xx-factory/blob/main/README.md)
- **刷机前务必先全量备份原厂 `loader` / `image` / `factory` 等分区**，并保存 `factory.bin`（含 MAC、GPON SN
  和光学校准数据）；本仓库产物由云端自动构建，**未经实机验证**。

## 注意事项

- **仓库建议设为 Public**：公开仓库 Actions 免费、不限分钟数且为标准 4 vCPU runner；私有仓库每月仅 2000 分钟
  且为 2 vCPU，不足以完成一次全量固件编译。
- **超时**：ImmortalWrt 单 job 设 355 分钟（GitHub 硬上限 6 小时）。`dl/` 源码包走 Actions 缓存，
  多设备并行构建时也会复用缓存以加速后续编译。
- **失败排查**：`firmware` job 内置「失败诊断」步骤，会打印 `openwrt/logs` 中最近失败包的日志尾部；
  U-Boot / 工具 job 会输出实际拉取的 upstream commit，便于定位问题。
- **自定义源码**：fork 对应的 `crysister` 仓库并提交改动，然后在 Run workflow 时把对应 `*_ref` 填成你的
  分支或 commit，无需在本仓库存放源码。
