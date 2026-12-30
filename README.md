# HG5382A3 云端编译仓库（GitHub Actions）

给 FiberHome HG5382A3（Broadcom BCM68560_B1 / BCM6856 / 968560REF）用 GitHub 托管 runner
编译以下产物，本机不需要装 Linux、Docker 或 Rust：

| Job | 产物 | 首次耗时（参考） |
|---|---|---|
| `uboot` | `u-boot.bin`（`fiberhome_hg5382a3_defconfig`） | 2~4 分钟 |
| `firmware` | ImmortalWrt `bin/targets/bcmbca/generic/*`（`*-sysupgrade.itb`、`*-initramfs-recovery.itb` 等） | 2~4 小时（上限 6 小时） |
| `tools` | 路由端静态二进制 `bcm685xx-migration-tools`、`bcm685xx-factory`（`aarch64-unknown-linux-musl`） | 3~6 分钟 |
| `release`（可选） | 把以上产物汇总发到本仓库 Release，并生成 `SHA256SUMS.txt` | <1 分钟 |

## 源码来源（默认锁定提交，可在运行时改）

| 仓库 | 默认 ref | 说明 |
|---|---|---|
| `zt406600/bcm685xx-uboot` | `06bdc1767f05ae1ae0d7590d5d5e3957a0617ecb`（main） | 含 `configs/fiberhome_hg5382a3_defconfig` + `hg5382a3.dts` |
| `zt406600/bcm685xx-immortalwrt` | `97ece8f0977007e2c516b662cada64bc2bef81aa`（master） | PR #2 合并提交：HG5382A3 DTS、`image/Makefile` 设备定义、`configs/bcm685xx.config` |
| `zt406600/bcm685xx-migration-tools` | `324a78a4230f3a39e81c07ded70104fb1dc655c3`（main） | 含 `--install-hg` 迁移流程 |
| `zt406600/bcm685xx-factory` | `11b9dc39959d4607f4466632b0caa6bd08548b9e`（main） | factory 分区备份/生成/校验 |

> 默认值是写 workflow 时（2026-12-30）各仓库的 HEAD。想追新就把对应 ref 改成 `main` / `master`，
> 或填自己的 fork 的 commit。

## 部署步骤

1. 在 GitHub 新建一个仓库（**建议 Public**：公开仓库 Actions 免费且不限分钟数，标准 runner 4 vCPU；
   私有仓库每月只有 2000 分钟额度，这个构建一次就要 2~4 小时，而且只有 2 vCPU）。
2. 把本目录内容传到仓库根目录，关键是 `.github/workflows/build.yml` 这个路径：
   - 网页方式：仓库页 `Add file` → `Create new file`，文件名填 `.github/workflows/build.yml`，
     粘贴 `build.yml` 全部内容，Commit；
   - 或命令行：
     ```bash
     git clone https://github.com/<你>/<仓库>.git
     cp -r hg5382a3-build/. .
     git add . && git commit -m "add HG5382A3 build workflow" && git push
     ```
3. 打开仓库的 **Actions** 页 → 左侧选 **Build HG5382A3 firmware** → **Run workflow**（默认参数即可）。
4. 跑完后在本次运行页面的 **Artifacts** 下载：
   - `uboot-hg5382a3`
   - `immortalwrt-hg5382a3`
   - `tools-hg5382a3`
   如果想直接拿 Release 下载链接，勾选 `publish_release`。

## 运行参数

| 参数 | 默认 | 说明 |
|---|---|---|
| `build_uboot` | true | 编译 U-Boot |
| `build_firmware` | true | 编译 ImmortalWrt 固件 |
| `build_tools` | true | 编译 aarch64 静态工具 |
| `publish_release` | false | 汇总产物发 Release |
| `release_tag` | 空 | 留空自动生成 `hg5382a3-YYYYMMDD-HHMM` |
| `uboot_ref` / `firmware_ref` / `tools_ref` / `factory_ref` | 见上表 | 分支 / tag / commit 均可 |

只想快速验证 U-Boot 或工具时，把 `build_firmware` 取消勾选即可，几分钟出结果。

## 注意

- **未实机验证**：这套源码（zt406600 的 fork + PR #2）宣称支持 HG5382A3，但编译出的固件
  没有在你这台机器上跑过；刷机前务必先全量备份 `loader` / `image` / `ipg` / `factory`。
- **超时**：单个 job 硬上限 6 小时（该 workflow 设的是 355 分钟）。首次全量编译一般 2~4 小时；
  之后 `dl/` 源码包走了 Actions 缓存，会快一些。
- **失败排查**：运行页面里 `firmware` job 有一步「失败诊断」，会打印 `openwrt/logs` 里最近
  失败的包日志尾部；把那段贴给我就能继续调。
- 想改代码自己出固件：fork `zt406600/bcm685xx-immortalwrt`，把改动提交后，
  在 Run workflow 时把 `firmware_ref` 填成你的分支/commit 即可，不需要把 workflow 搬进源码仓库。
  （若想直接把 workflow 放进 fork 里，记得删掉 fork 自带的 `.github/workflows/openwrt-builder.yml`，
  那是原作者 RTL9617C 的旧模板；此外 `on: push` 的旧 workflow 会在每次推送时触发。）
- 本目录可以整个当仓库根目录用：`.github/workflows/build.yml` + `README.md`。
