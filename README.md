# OpenWrt 25.12 — 小米 AX3000T 路由器自编固件

基于**官方 OpenWrt 25.12**（`openwrt/openwrt` 的 `openwrt-25.12` 分支）为小米路由器 AX3000T（RD03，联发科 MT7981B / mediatek-filogic）定制的固件，GitHub Actions 云编译。

**当前状态**：2026-12-26 的 Release 已刷入实机日常运行。

## 当前版本

| 项目 | 内容 |
| --- | --- |
| Release | `xiaomi_mi-router-ax3000t-2026.12.26-1429` |
| 系统 | OpenWrt 25.12-SNAPSHOT r33566-446ac3d79a |
| 内核 | 6.12.122 |
| 默认 LAN | 192.168.31.1 |
| sysupgrade 包 | 38,267,175 B（36.49 MiB） |
| sysupgrade sha256 | `2fd19a8059690257fab1f5369f2507cec86a2df2e8b60b274d6121f9706d2b5f` |

## 主要软件包

- **代理**：SSR Plus 198-r8（中文界面）+ Xray-core 26.11.9（coolsnowwolf/packages 覆盖版，开启 `CONFIG_XRAY_CORE_NAIVE`，XRay 型节点支持 naive 出站）、dns2tcp、ipt2socks
- **网络**：SmartDNS 48.5、DDNS 2.8.7、TurboACC 1.4、UPnP
- **WireGuard**：kmod-wireguard + wireguard-tools + luci-proto-wireguard + qrencode（页面出二维码扫码导入）
- **SideStore 回环**：luci-app-sidestore-loopback 1.0.0-r2（nftables 反射 10.7.0.1，iPhone 连家里 Wi-Fi 或经 WireGuard 回家即可续签，不用 LocalDevVPN）
- **远程访问**：frpc 0.66.0 + LuCI 面板、cloudflared 2026.12.2（Cloudflare Tunnel）
- **其它**：定时重启（luci-app-autoreboot）

完整清单见 Release 里的 `.manifest` 文件。

相对上一版（2026-11-16）的增删：新增 WireGuard 全套、qrencode、sidestore-loopback；去掉 IPTV/udpxy、vlmcsd、网络唤醒、nlbwmon、文件传输；SSR Plus 198-r4 → 198-r8。

## 仓库文件与编译

- `config-official.seed` — 编译种子配置
- `diy-part1.sh` / `diy-part2.sh` — 定制脚本（feeds 增补、LAN IP 等）
- `build-openwrt.yml` — Actions 工作流副本（实际工作流位于 `.github/workflows/`）
- **触发方式**：Actions 页面手动 Run workflow，可选开启 SSH 调试
- **Feeds**：官方 packages / luci / routing / telephony / video + helloworld + Openwrt-Passwall + coolsnowwolf/packages（详见 Release 的 `feeds.buildinfo`）

> ⚠️ SSR Plus 198-r8 新增的 `INCLUDE_Http_Proxy` 在 aarch64 默认开启、依赖 3proxy，而各 feed 均无 3proxy 包，会导致组装 rootfs 时整炉失败。种子里已钉关 Http_Proxy 及 Mihomo/GeoData/Shadow_TLS/Kcptun/Simple_Obfs/V2ray_Plugin/SSR-Libev 等未用 Include，防上游再翻默认值。

## 刷机路线

### 已在官方/OpenWrt 系统上（正常重刷）

LuCI 或 SSH 直接 sysupgrade Release 的 `squashfs-sysupgrade.bin`，可保留配置。

### 从原厂 MiWiFi 重刷

1. 全程**有线**连接，WiFi 关闭；用 XMiR 工具开 SSH（菜单 2），先做全备份（菜单 4）
2. 菜单 7 刷**官方 25.12.6 的 `factory.ubi`** 作跳板，进入临时系统（192.168.1.1）
3. sysupgrade 本仓库 Release 的 sysupgrade 包（不保留配置）

> ⚠️ **绝不能用本仓库自编的 `initramfs-factory.ubi` 当菜单 7 跳板**——它超过 34 MiB 的 `ubi_kernel` 分区，刷入变砖。跳板只能用官方 factory.ubi。
>
> 刷前红线：sysupgrade 包内 root ≤ 78 MiB（81,788,928 B）、kernel ≤ 34 MiB；哈希核对无误再刷。

## 备注

- 本机型与 lede 布局不兼容、ImmortalWrt 没有 SSR Plus，官方 25.12 是唯一走得通的自编路线。
- 救砖：小米官方修复工具 + 原厂固件 `miwifi_rd03_firmware_14680_1.0.64.bin`。
- 24.10 自编线已弃用，仓库 `openwrt-official` 已于 2026-12-26 删除。
