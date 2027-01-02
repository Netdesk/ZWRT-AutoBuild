# 当前固件配置基准

本文件只记录当前固件配置，不含历史变更记录。**项目已停止**：不再执行定时或手动编译，仅保留最后一次发布的产物与当前配置。

- 项目状态：已停止；仓库仅保留最后一次产物（`zte_g7615-261230-1650`、`zte_g7615v2-261230-1650`、`zte_f7005tv3-261230-1650`，每机型 10 个资产），单条初始提交，无历史版本与历史产物
- 上游基准：fxfall/ZWRT `next` 分支 @ `780d98e20c50f27b3e0e79171797d2314e2309d0`
- 机型：`zte_g7615`（ZX279132）、`zte_g7615v2`（ZX279133）、`zte_f7005tv3`（ZX279133）；每机型 full / lite 双变体
- 插件数：以各 Release 附带的 `packages-<机型>-<变体>.txt` 为准。2027-01-02 变更：
  移除 iStore 4 个包；新增 `hostupdater`、`rtp2httpd` + `luci-app-rtp2httpd`、`zte-audit` + `luci-app-zte-audit` 共 5 个包；
  再移除 `xupnpd`、`luci-app-xupnpd`、`luci-app-udpxy` 共 3 个包（外部仓库 `Kuron88/luci-app-xupnpd` 同步停用）
- 主题：Lusion（默认，玻璃拟态风格），系统默认 bootstrap 兜底
- 代理：仅 OpenClash（LuCI「服务 → OpenClash」），内置 Mihomo(Meta) arm64 预编译内核 `/etc/openclash/core/clash_meta`
- iStore：**已移除**（2027-01-02）。`luci-app-store` / `luci-lib-taskd` / `luci-lib-xterm` / `taskd`
  连同 `istoreos/istore` 外部仓库不再接入；`luci-compat` / `luci-lua-runtime` 保留供 Lua 插件使用
- IPTV 直播：`rtp2httpd` + `luci-app-rtp2httpd`（`stackia/rtp2httpd` v3.19.0，组播 RTP/RTSP → 单播 HTTP，
  服务端默认 `disabled=1`；以固定版本 Makefile 形式内置在 `packages/`，仅 full 版编入）
- NPU 审计：`zte-audit` + `luci-app-zte-audit`（上游 `package/zte`，零轮询七层行为审计，依赖 `kmod-zte-fnoffload`）
- hosts 加速：`hostupdater`（`GxxkX/hostupdater` @ `28092299`，多源定时抓取并写入 `/etc/hosts`，LuCI「服务 → Host Updater」）
- 中文界面与基础工具：`luci`、`luci-i18n-base-zh-cn`、`luci-i18n-firewall-zh-cn`、`luci-app-ttyd`、`curl`、`ca-bundle`
- IPTV：`luci-app-zte-iptv`（上游 `package/zte`，组播/桥接管理）；`xupnpd` 与 `luci-app-xupnpd`、`luci-app-udpxy`
  已于 2027-01-02 移除，full / lite 均不编入，`packages.extra.conf` 不再拉取 `Kuron88/luci-app-xupnpd`
- ZTE 功能：`luci-app-zte-pon`、`luci-app-zte-sqm`、`luci-app-fwupdate`、`luci-app-zte-oc`（NPU / CCI / NPPT 频率调节，默认 `enabled=0` 带 20 秒回滚）
- SQM 应用规则库：`files/etc/sqm-npu/oaf.db` 内置到 `/etc/sqm-npu/oaf.db`（M-OS 26.12.08 ZOAF v2，887 应用 / 1466 条域名规则 / 16 分类，SHA256 `17acf74a571f871799a23eaef022290bc9837e4aac4304ddc21806e166b7314d`）
- 去广告：`adguardhome` + `luci-app-adguardhome`（官方 v1.0.3 arm64 预编译二进制 + LuCI「服务 → AdGuard Home」界面；UCI 默认 `enabled=0`）
- 运维：`luci-app-lumen`、`luci-app-nlbwmon`（流量图表）、`luci-app-arpbind`（IP/MAC 绑定）、`luci-app-autoreboot`（定时重启）、`luci-app-filemanager`（网页文件管理）
- Mesh 主控（仅 full）：`zmeshd` + `luci-app-zmesh`（LuCI「网络 → Mesh Network」，`91_zmesh_default_off` 默认关闭）；**lite 精简版不含 zmeshd / luci-app-zmesh**
- 关闭项：`plugins.conf` 显式关闭 `-prplmesh`、`-prplmesh-helper`、`-xupnpd`、`-luci-app-xupnpd`、`-luci-app-udpxy`；lite 按 `plugins-lite.exclude.conf` 另剔除 `rtp2httpd`、`luci-app-rtp2httpd`、`luci-app-lumen`、`luci-app-zte-fttr`、`zte-fttrd`、`zmeshd`、`luci-app-zmesh` 共 7 项
- 机型专属：G7615V2 与 G7615 的 **full 全插件版** 含 `luci-app-zte-fttr`（依赖 `zte-fttrd`）；F7005TV3 与所有 lite 版不含
- 本地补丁：`zte_g7615v2` 电信版 DTS 灯位修正（#414，电源 `gpio1.6` / 无线 `gpio1.13` / WPS `gpio0.6`）
