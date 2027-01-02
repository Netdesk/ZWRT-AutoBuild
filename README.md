# ZWRT 光猫固件配置（项目已停止）

> **项目状态**：历史已发布产物保留不变；已恢复 **GitHub Actions 手动编译**，可在同一工作流中手动选择编译 F7005TV3 或 F7005MV3（以及 G7615 / G7615V2 / 全部机型）。未配置定时触发。

## 手动编译（单库双机型）

仓库只有一个工作流 `.github/workflows/build-firmware.yml`。在 GitHub 页面进入 **Actions → Build ZWRT Firmware (F7005TV3 / F7005MV3) → Run workflow**：

| 输入项 | 说明 |
|---|---|
| `device` | 选择 `zte_f7005tv3`（默认，电信）、`zte_f7005mv3`（移动）、`zte_g7615`、`zte_g7615v2` 或 `all` |
| `variant` | `both`（默认，full + lite）、`full`、`lite` |
| `publish_release` | 勾选后按机型合并 full + lite 共 10 个资产发布 Release |
| `upstream_sha` | 留空按机型使用下方锁定基准；填 40 位 SHA 可统一覆盖 |

按机型自动匹配上游 `fxfall/ZWRT` 提交：

| 机型 | 上游提交 | 依据 |
|---|---|---|
| `zte_f7005tv3` / `zte_g7615` / `zte_g7615v2` | `780d98e20c50f27b3e0e79171797d2314e2309d0` | 历史 `next` 分支末次提交，保持已发布产物基准一致 |
| `zte_f7005mv3` | `c30d78536dc16669bb247e85bb5248e023d63c21` | `master` HEAD，`target/linux/zte/image/pon-onus.mk` 含 `define Device/zte_f7005mv3` 与 DTS |

编译前会校验 `targets.conf` 固定排序、上游设备定义存在、必需插件全部生效以及强制关闭项未被重新启用；任一失败立即终止。构建流程已按参考库加固：释放 Runner 磁盘空间、安装完整 OpenWrt 构建依赖、`CONFIG_CCACHE=y` 并缓存 `$(TOPDIR)/.ccache` 与 `dl/`、先 `make download` 预下载、编译失败时打印日志尾部并 `make -j1 V=s` 串行重试。

> 相对原 `Netdesk/ZWRT-AutoBuild-full`：本文件夹已修正工作流调用脚本的路径（`.github/scripts/*.sh`，改为 `bash` 调用并赋予执行权限），原仓库中 `./scripts/*.sh` 与实际目录不符会导致 Actions 直接失败。
>
> MaoFan / 指定网关 / hostupdater 等 6 个包不在 `fxfall/ZWRT` 源码及 feeds 中，已通过 `packages.extra.conf` 接入对应外部仓库并固定提交：`huladabang/luci-theme-maofan`（MaoFan 4 包）、`redfrog999/openwrt-packages`（`luci-app-device-gateway`）、`GxxkX/hostupdater`（`hostupdater`），由 `prepare-source.sh` 在编译前注入 `package/extra/`。另有两个上游未收录的包以固定版本 Makefile 内置在 `packages/`：`rtp2httpd`、`luci-app-rtp2httpd`（`stackia/rtp2httpd` v3.19.0）。另在 `plugins.conf` 中显式启用 `xz-utils`，以满足 `tar` 的 `PACKAGE_TAR_XZ → xz-utils` 依赖条件。
>
> **iStore 已移除**（2027-01-02）：`luci-app-store` / `luci-lib-taskd` / `luci-lib-xterm` / `taskd` 四个包及其 `istoreos/istore` 外部仓库不再接入，固件不再编译 iStore 应用商店；`luci-compat` / `luci-lua-runtime` 保留，供 hostupdater 等 Lua 插件使用。
>
> Design 主题改用 `Netdesk/luci-theme-design`（OpenWrt/LuCI 25.12 适配修正版，版本号规则 `7.<n>-r<生成日期>`，`ref=main` 跟随最新），同样经 `packages.extra.conf` 注入 `package/extra/`。由于上游 `fxfall/ZWRT` 自带 `package/fxfall/luci-theme-design`（7.2-r20261226），`prepare-source.sh` 在注入前会移除该上游目录，避免 `tmp/.packageinfo` 出现重复包名。
>
> `apply-config.sh` 显式关闭 `CONFIG_RUBY_ENABLE_YJIT`：aarch64 上该符号默认 `y`，`feeds/packages/lang/ruby` 的 `PKG_BUILD_DEPENDS:=ruby/host RUBY_ENABLE_YJIT:rust/host` 会把 `rust/host` 拉入编译，而 rust 1.96.0 的 `x.py` 下载的 CI LLVM（`rust-dev-1.96.0-x86_64-unknown-linux-gnu.tar.xz`）已失效返回 404，会导致 `package/feeds/packages/rust [host]` 编译失败。YJIT 仅为 Ruby 的 JIT 优化，关闭不影响功能。

> **严禁混刷**：F7005MV3（移动，vid=5，16M kernel @0x700000 + 233M UBI @0x1700000）与 F7005TV3（电信，216M UBI）分区布局不同，固件不可互换。F7005MV3 首次刷机请按上游 `docs/flashing/ttl-flash-f7005mv3.md` 通过 TTL/TFTP 内存启动并修改 U-Boot 环境变量。

## 最后一次产物

三款已发布机型各 1 个 Release，每个 Release 包含 full + lite 两套固件共 10 个资产；F7005MV3 为本次新增机型，待手动编译后产出：

| 机型 | SoC | Release | 插件数（full / lite） |
|---|---|---|---|
| ZTE ZXHN G7615（电信/联通） | ZX279132 | `zte_g7615-261230-1650` | 26 / 19 |
| ZTE ZXHN G7615V2（电信/联通 FTTR 主网关，电信版已实机验证） | ZX279133 | `zte_g7615v2-261230-1650` | 26 / 19 |
| ZTE ZXHN F7005TV3（电信 10G-EPON 光猫） | ZX279133 | `zte_f7005tv3-261230-1650` | 25 / 19 |
| ZTE ZXHN F7005MV3（移动，HW V3.0，vid=5，🟢 上游已验证） | ZX279133 | 待编译 | 40 / 34 |

> 上表为各 Release 当时的实际数量。2027-01-02 移除 `xupnpd`、`luci-app-xupnpd`、`luci-app-udpxy` 后，full 版清单比上一版少 3 项（lite 版不变，这三项原本只在 full 版）；同期还新增了 `luci-theme-maofan` 系列、`luci-app-device-gateway`、`hostupdater`、`rtp2httpd` / `luci-app-rtp2httpd`、`zte-audit` / `luci-app-zte-audit` 等，下一次编译的最终数量以 Release 附带的 `packages-<机型>-<变体>.txt` 为准。

每机型的 10 个资产为：`*-squashfs-sysupgrade-full.bin`、`*-initramfs-full.itb`、`*-squashfs-sysupgrade-lite.bin`、`*-initramfs-lite.itb`、`SHA256SUMS-full.txt`、`SHA256SUMS-lite.txt`、`packages-<机型>-full.txt`、`packages-<机型>-lite.txt`、`build-info-<机型>-full.txt`、`build-info-<机型>-lite.txt`。

固件源码基准：F7005TV3/G7615/G7615V2 为 `fxfall/ZWRT` `780d98e20c50f27b3e0e79171797d2314e2309d0`，F7005MV3 为 `c30d78536dc16669bb247e85bb5248e023d63c21`；SQM 应用规则库 SHA256 `17acf74a571f871799a23eaef022290bc9837e4aac4304ddc21806e166b7314d`。

## 固件构成

- **双变体**：**full 全插件版**保留全部插件，含 Mesh 主控 `zmeshd` + `luci-app-zmesh`（LuCI「网络 → Mesh Network」，首次启动默认关闭保护，需时手动启用）；G7615 / G7615V2 的 full 版额外含 `luci-app-zte-fttr`（FTTR 下行与光拓扑管理）。**lite 精简版**不含直播链路（`rtp2httpd` / `luci-app-rtp2httpd`）、`luci-app-lumen`、`luci-app-zte-fttr`、`zte-fttrd`、`zmeshd`、`luci-app-zmesh`（共 7 项）。`xupnpd` / `luci-app-xupnpd` / `luci-app-udpxy` 已于 2027-01-02 从固件移除，full 与 lite 均不再编入。
- **代理**：仅 OpenClash（LuCI「服务 → OpenClash」），内置 Mihomo(Meta) arm64 预编译内核 `/etc/openclash/core/clash_meta`，刷机后离线可直接启动。
- **主题**：Lusion 玻璃拟态主题为默认主题，保留系统默认 bootstrap 兜底。
- **SQM 应用识别**：`/etc/sqm-npu/oaf.db` 为 ZOAF v2 外部应用特征库（M-OS 26.12.08，887 应用 / 1466 条域名规则 / 16 分类，由上游 `compile-oaf-db.py` 编译），随固件内置，刷机即启用七层应用识别与 Q0–Q7 队列划分；可在 LuCI「网络 → ZTE SQM → 规则中心」替换或补充 `custom_oaf.cfg`。
- **去广告**：AdGuard Home（官方 v1.0.3 arm64 预编译二进制 + LuCI「服务 → AdGuard Home」界面），UCI 默认 `enabled=0`，不影响原 DNS，启用时由 AGH 接管 DNS 53 端口。
- **ZTE 功能**：`luci-app-zte-pon`、`luci-app-zte-sqm`、`luci-app-zte-oc`（NPU / CCI / NPPT 频率调节，默认 `enabled=0` 带 20 秒回滚保护）、`luci-app-zte-iptv`、`luci-app-fwupdate`；full 版 G7615 / G7615V2 另含 `luci-app-zte-fttr`。
- **本地补丁**：`zte_g7615v2` 电信版 DTS 灯位修正（上游 issue #414）：电源 `gpio1.6`、无线 `gpio1.13`、WPS `gpio0.6`。

## 内置插件清单（full）

以下为 full 全插件版清单；精确包列表以各 Release 的 `packages-<机型>-full.txt` / `packages-<机型>-lite.txt` 为准。所有 `luci-app-*` 均带 LuCI 管理界面。

| 类别 | 插件 / 包 | 说明 |
|---|---|---|
| 基础 | `luci`、`luci-i18n-base-zh-cn`、`luci-i18n-firewall-zh-cn` | LuCI 管理界面与中文语言 |
| 工具 | `luci-app-ttyd`、`curl`、`ca-bundle` | 网页终端、下载工具、CA 证书 |
| 流量监控 | `luci-app-nlbwmon` | 按 IP/端口/接口统计流量并出图（状态 → 流量监控） |
| 家庭网络 | `luci-app-arpbind` | IP/MAC 绑定防蹭网（网络 → IP/MAC 绑定） |
| 系统运维 | `luci-app-autoreboot`、`luci-app-filemanager` | 定时重启；网页上传/下载文件 |
| 代理 | `luci-app-openclash`、`/etc/openclash/core/clash_meta` | OpenClash 代理与内置 Mihomo(Meta) 内核 |
| IPTV | `luci-app-zte-iptv` | IPTV 组播/桥接管理（XUPnP 与 udpxy 已移除） |
| ZTE 功能 | `luci-app-zte-pon`、`luci-app-zte-sqm`、`luci-app-zte-oc`、`luci-app-fwupdate` | PON 光链路、NPU 硬件 SQM、频率调节、在线升级 |
| ZTE 功能（G7615 / G7615V2 full 专属） | `luci-app-zte-fttr`（依赖 `zte-fttrd`） | FTTR 下行与光拓扑管理 |
| 应用识别 | `/etc/sqm-npu/oaf.db` | ZOAF v2 外部应用特征库，887 应用 |
| Mesh 主控（仅 full） | `zmeshd`、`luci-app-zmesh` | Wi-Fi Mesh 主控，LuCI「网络 → Mesh Network」，首次启动默认关闭 |
| 运维 | `luci-app-lumen` | DDNS / 证书 / 反代 / 端口转发 / 备份一体面板 |
| hosts 加速 | `hostupdater` | 多 hosts 订阅源管理（GitHub / TMDB / Cloudflare 等），定时抓取并写入 `/etc/hosts`，LuCI「服务 → Host Updater」 |
| IPTV 直播（仅 full） | `rtp2httpd`、`luci-app-rtp2httpd` | 组播 RTP/RTSP 转单播 HTTP，国内 IPTV 专用；服务端默认 `disabled=1`，LuCI「服务 → rtp2httpd」 |
| NPU 审计 | `zte-audit`、`luci-app-zte-audit` | 零轮询 NPU 协同七层行为审计（DNS / HTTP / TLS SNI / QUIC），依赖 `kmod-zte-fnoffload`，LuCI「网络 → ZTE Audit」 |
| 去广告 | `adguardhome`、`luci-app-adguardhome` | DNS 级广告/追踪拦截，LuCI「服务 → AdGuard Home」，默认 `enabled=0` |

当前配置显式关闭 `-prplmesh`、`-prplmesh-helper`（不编入上游板级默认 prplMesh），Mesh 主控为 `zmeshd`。

## 仓库结构

```
ZWRT-AutoBuild-full/
├── .github/workflows/build-firmware.yml           # 单工作流：手动选择机型 × 变体
├── .github/scripts/                       # 源码准备 / 配置校验 / 产物打包公共脚本
├── targets.conf                           # 机型矩阵（唯一数据源）
├── plugins.conf                           # full 通用插件清单
├── plugins-lite.exclude.conf              # lite 剔除清单
├── plugins-<机型>.conf                    # 机型专属插件
├── packages.extra.conf                    # 外部包源与 ref
├── packages/adguardhome/                  # AdGuardHome arm64 预编译本地包
├── files/etc/sqm-npu/oaf.db               # SQM ZOAF v2 应用特征库
├── build-info-zte_f7005tv3-full.txt       # 历史产物元信息（参考）
├── packages-zte_f7005tv3-full.txt         # 历史产物插件清单（参考）
├── CHANGELOG.md                           # 当前固件配置基准（不含历史变更）
└── README.md
```

## 刷机要点

1. 核对文件名里的机型与你的设备一致
2. 备份原厂固件与当前配置（`sysupgrade -b`）
3. `*-squashfs-sysupgrade.bin` → 系统内升级（LuCI 或 `sysupgrade`）
4. `*-initramfs.itb` → U-Boot 首次刷入 / 救砖（内存引导，不写闪存）
5. 刷后首次登录**立即修改密码**（默认 `192.168.1.1`，root，空密码）

> **G7615V2 电信版与联通版通用**：同一 `zte_g7615v2` 固件 profile，上游刷机文档记载中国电信版（原厂 `V3.0.0P1N7`）已实机完整五步刷机验证通过，中国联通版（`V3.0.5P1N25`）分区与引导结构一致。两版仅原厂 `mtdparts` 中 `0x01100000` 处分区命名（`dbus` / `preplugin`）及 U-Boot 版本不同，前 23 MiB 与尾部 1 MiB BBT 只读保护红线、ZWRT 重划的 `kernel 16 MiB + ubi 216 MiB` 完全一致。刷机前务必以本机 `printenv` 与 `mtd list` 实测为准，**严禁刷写 `mtd0`（u-boot）**，建议先用 `initramfs.itb` 内存启动验证。

> 刷机有风险。F7005TV3 为无 Wi-Fi 光猫；G7615 上游标注"测试中"，请确认能自行救砖再刷。F7005MV3 与 F7005TV3 分区不同，严禁交叉刷写；刷 F7005MV3 前请阅读上游 `docs/flashing/ttl-flash-f7005mv3.md`。

固件按"原样"提供，不对设备损坏或数据丢失负责。
