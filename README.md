# OpenWRT-CI（自用云编译固件）

> 本仓库 fork 自 [VIKINGYFY/OpenWRT-CI](https://github.com/VIKINGYFY/OpenWRT-CI)，**仅用于给自己手上的几台设备云编译自用固件**，不是通用发行版。
> 感谢 VIKINGYFY 大佬以及所有上游源码、插件作者的无私分享。刷机有风险，自用为主，不提供任何商业支持。
> 最近更新：2027-01-01

---

## 一、编译目标（开源 / 闭源分开）

### 1. 开源固件（无线用开源 mac80211 驱动，源码仓库公开）

| 固件 / 工作流 | 机型 | 上游源码 | 分支 | 默认主题 | 触发方式 |
|---|---|---|---|---|---|
| S20P（`MTK-ALL.yml`） | Super Gateway S20P | [VIKINGYFY/immortalwrt](https://github.com/VIKINGYFY/immortalwrt) | `owrt` | maofan | Auto-Clean 后自动 + 手动 |
| AGS21（`MTK-AGS21.yml`） | 爱国者 AGS21（MT7981B / eMMC） | [dailook/immortalwrt-24.10](https://github.com/dailook/immortalwrt-24.10) | `24.10.7` | maofan | 仅手动 |

### 2. 闭源固件（含联发科 MTK 闭源无线驱动）

| 固件 / 工作流 | 机型 | 上游源码 | 分支 | 默认主题 | 触发方式 |
|---|---|---|---|---|---|
| S20P 闭源版（`MTK-S20P237.yml`） | Super Gateway S20P（MT7986A / eMMC） | [padavanonly/immortalwrt-mt798x-6.6](https://github.com/padavanonly/immortalwrt-mt798x-6.6) | `openwrt-24.10-6.6` | maofan | 仅手动 |
| UAX3000E（`MTK-UAX3000E.yml`） | UMI UAX3000E（MT7981B / eMMC） | [padavanonly/immortalwrt-mt798x-6.6](https://github.com/padavanonly/immortalwrt-mt798x-6.6) | `openwrt-24.10-6.6` | maofan | 仅手动 |

> 这两个源码仓库本身公开，但无线部分用的是**联发科原厂闭源驱动** `kmod-mt_wifi`（7.6.6.1）以及 `mtwifi-cfg`、`eqos-mtk`、`turboacc-mtk`、`mtkhqos` 等 MTK SDK 组件，不是开源 mac80211 驱动，所以单独归到闭源一栏。S20P 同时有开源版（`MTK-ALL.yml`，VIKINGYFY 源）和闭源版（`MTK-S20P237.yml`，padavanonly 源），按需选择。

### 3. fork 保留的上游通用工作流（非自用主力）

`AIROHA-ALL`、`OWRT-ALL`、`QCA-ALL`、`QCB-ALL`：仍跟随上游 `VIKINGYFY/immortalwrt`（主题 vantage），每天随 Auto-Clean 自动跑，仅作备用。

---

## 二、固件里有什么（插件清单）

### 2.1 三套自用固件共有

| 类别 | 插件 / 包 | 作用 |
|---|---|---|
| 主题 | `luci-theme-maofan`、`luci-app-maofan`、`maofan-data`、`maofan-stun` | 猫饭（MaoFan）LuCI 主题、主题设置页、数据与依赖 |
| 容器 | `docker`（或 `docker-ce`）、`dockerd`、`docker-compose`、`luci-app-dockerman`、`luci-i18n-dockerman-zh-cn` | Docker 引擎、compose、LuCI 管理面板（「Docker / Dockerman」菜单） |
| 中文 | `luci-i18n-base-zh-cn` | LuCI 简体中文 |
| 基础工具 | `curl`、`htop`、`iperf3`、`openssh-sftp-server` | 下载、进程查看、内网测速、SFTP 传文件 |
| 代理/容器依赖 | `kmod-tun`、`kmod-fuse`、`kmod-nft-tproxy`、`kmod-inet-diag`、`kmod-netlink-diag` | TUN 虚拟网卡、FUSE、nft 透明代理、网络诊断 |
| 存储 | `kmod-fs-btrfs`、`block-mount` | btrfs 文件系统、挂载管理 |
| 兼容 | `luci-compat`、`luci-lib-ipkg` | 老插件兼容层、LuCI 内安装 ipk |
| 精简 | `luci-app-attendedsysupgrade` 关闭 | 不启用在线固件升级（ASU） |
| 说明 | homeproxy / sing-box | S20P 的 `GENERAL.txt` 里仍启用 `luci-app-homeproxy`；AGS21、UAX3000E 用独立配置未启用（24.10 源 Go 1.23 编不过） |

### 2.2 S20P（MTK-ALL）额外启用的通用包

| 类别 | 插件 / 包 | 作用 |
|---|---|---|
| 代理 | `luci-app-homeproxy` | sing-box 内核代理（HomeProxy） |
| 无线 AC | `luci-app-gecoosac` | 集客无线 AC 控制器，统一管理集客 AP |
| 远程管理 | `luci-app-autoreboot` | 定时自动重启 |
| 远程管理 | `luci-app-wolultra` | 网络唤醒（WOL）增强版 |
| 端口映射 | `luci-app-upnp` | UPnP 自动端口映射 |
| 内网穿透 | `luci-app-natmapt`、`stuntman-client` | NAT 打洞端口映射 + STUN 客户端（P2P 直连） |
| 共享 | `luci-app-samba4`、`kmod-fs-ksmbd` | SMB 文件共享（Samba4 / ksmbd） |
| 磁盘 | `luci-app-diskmanager` | 磁盘/分区管理（格式化、挂载） |
| USB 存储 | `kmod-usb-storage`、`kmod-usb-storage-extras`、`kmod-usb-storage-uas`、`exfat-fsck`、`exfat-mkfs`、`kmod-fs-btrfs` | U 盘/移动硬盘、exFAT/btrfs 支持 |
| USB 网卡/蜂窝 | `kmod-usb-net`、`kmod-usb-net-asix`、`kmod-usb-net-asix-ax88179`、`kmod-usb-net-cdc-eem`、`kmod-usb-net-cdc-ether`、`kmod-usb-net-cdc-mbim`、`kmod-usb-net-cdc-ncm`、`kmod-usb-net-cdc-subset`、`kmod-usb-net-huawei-cdc-ncm`、`kmod-usb-net-ipheth`、`kmod-usb-net-rndis`、`kmod-usb-net-rtl8150`、`kmod-usb-net-rtl8152`、`kmod-usb-net-sierrawireless`、`usb-modeswitch` | USB 有线网卡、4G/5G 模块、iPhone 共享网络等拨号 |
| USB 其他 | `kmod-usb3`、`kmod-usb-core`、`kmod-usb-dwc3`、`kmod-usb-ehci`、`kmod-usb-ohci`、`kmod-usb-uhci`、`kmod-usb-audio`、`kmod-sound-core`、`usbutils`、`usbmuxd`、`libimobiledevice` | USB 3.0 控制器、USB 声卡、USB 设备查看、iOS 设备通信 |
| 硬盘接口 | `kmod-ata-ahci`、`kmod-ata-core`、`kmod-nvme`、`nvme-cli`、`libnvme`、`smartmontools`、`smartmontools-drivedb` | SATA 硬盘、NVMe SSD、硬盘健康检测 |
| VPN/组网 | `kmod-wireguard` | WireGuard VPN |
| 网络内核 | `kmod-bonding`、`proto-bonding`、`kmod-dsa`、`kmod-dummy`、`kmod-veth`、`kmod-mtd-rw`、`kmod-nf-nat`、`kmod-nf-nat6`、`kmod-nft-core`、`kmod-nft-nat`、`kmod-nft-netdev`、`kmod-nft-offload`、`kmod-nft-tproxy`、`kmod-nft-fib`、`kmod-nft-bridge`、`kmod-nft-arp`、`kmod-nft-connlimit`、`kmod-nft-dup-inet`、`kmod-nft-queue`、`kmod-nft-socket`、`kmod-nft-xfrm`、`kmod-inet-mptcp-diag` | 链路聚合、DSA 交换机、虚拟网卡、nft 全功能/硬件卸载/透明代理等 |
| 加速/NAT | `fullconenat-sonic`、`kmod-cryptodev`、`kmod-tls` | FullCone NAT、加密/ TLS 卸载 |
| 系统工具 | `autocore`、`cpufreq`、`coremark`、`dmesg`、`ip-full`、`openssh-keygen`、`openssl-util`、`xz-utils`、`blkid`、`lsblk`、`fdisk`、`cfdisk`、`gdisk`、`sfdisk`、`sgdisk`、`mmc-utils`、`nand-utils`、`luci-lib-base`、`luci-lua-runtime`、`luci-proto-relay`、`luci-base` | 状态监控、调频、跑分、磁盘工具、eMMC/NAND 工具等 |

### 2.3 AGS21 / S20P 闭源版 / UAX3000E

- 只包含 2.1 的共有部分（独立配置 `Config/AGS21.txt`、`Config/S20P237.txt`、`Config/UAX3000E.txt`），不含 2.2 的通用扩展包，体积更精简。
- AGS21 用 dailook 源，包名为 `docker`/`dockerd`（Docker 27.x），`luci-app-dockerman 0.5.26`（旧版，顶级「Docker」菜单）。
- S20P 闭源版与 UAX3000E 用 padavanonly 源，除共有部分外还会带入该源码的设备定义与 MTK 闭源无线相关组件（`kmod-mt_wifi`、`mtwifi-cfg`、`eqos-mtk`、`turboacc-mtk`、`mtkhqos` 等）。

---

## 三、上游源码与致谢

| 项目 | 地址 | 用途 |
|---|---|---|
| OpenWRT-CI（模板） | https://github.com/VIKINGYFY/OpenWRT-CI | CI 模板来源 |
| VIKINGYFY/immortalwrt | https://github.com/VIKINGYFY/immortalwrt | S20P 及上游通用工作流的源码 |
| dailook/immortalwrt-24.10 | https://github.com/dailook/immortalwrt-24.10 | AGS21 源码 |
| padavanonly/immortalwrt-mt798x-6.6 | https://github.com/padavanonly/immortalwrt-mt798x-6.6 | UAX3000E 源码（含 MTK 闭源无线驱动） |
| immortalwrt/immortalwrt | https://github.com/immortalwrt/immortalwrt | 底层 ImmortalWrt 主线 |
| huladabang/luci-theme-maofan | https://github.com/huladabang/luci-theme-maofan | 猫饭主题 |
| VIKINGYFY/packages | https://github.com/VIKINGYFY/packages | 自用修改版插件（homeproxy、upnp、wolultra、gecoosac 等） |

`Scripts/Packages.sh` 里还引用了以下第三方插件仓库（仅在对应配置选中时才会编入）：OpenClash（vernesong/OpenClash）、PassWall / PassWall2（Openwrt-Passwall）、Nikki / MoMo（nikkinikki-org）、EasyTier、QModem（FUjr/QModem）、diskman、mosdns、openlist2、qbittorrent、quickfile（sbwml）、ddns-go / netspeedtest / netwizard / timecontrol（sirpdboy）、natmapt / stuntman（muink）、argon / aurora / fluent / footstrap / kucat / shadcn / vantage 主题等。感谢以上所有作者。

---

## 四、怎么用

- **自动编译**：每天 `Auto-Clean` 完成后自动触发 `MTK-ALL`（S20P）等上游工作流；`Upstream-Check` 每天 12:30 检查 AGS21 / S20P237 / UAX3000E 的上游源码与配置是否有新提交，有更新才自动触发对应编译，无更新跳过。
- **手动编译**：Actions → 选 `MTK-AGS21`、`MTK-S20P237` 或 `MTK-UAX3000E` → Run workflow（可填 `PACKAGE` 临时加减插件，`TEST=true` 只出配置文件不编固件）。
- **产物**：在 Releases，标签格式为 `配置名-源码-分支-日期`。
- **刷机**：都是 eMMC 的 `sysupgrade-tar` 镜像（`kernel` + `rootfs` 两个分区），Web 后台或 `sysupgrade` 直接刷；UAX3000E 与第三方同 board 的 `umi_uax3000e` 固件可互相升级。

## 五、目录说明

| 目录 | 说明 |
|---|---|
| `.github/workflows/` | CI 工作流（`MTK-ALL`、`MTK-AGS21`、`MTK-S20P237`、`MTK-UAX3000E` 等） |
| `Config/` | 各机型编译配置（`GENERAL.txt` 通用包 + 设备配置；`#STANDALONE` 开头的不合并 GENERAL） |
| `Scripts/` | 自定义脚本（`Packages.sh` 拉取第三方包、`Settings.sh` 改默认主题/IP/主机名等） |
| `assets/` | 刷机/首次安装用到的补丁与脚本 |

## 六、更新记录

| 日期 | 更新内容 |
|---|---|
| 2027-01-01 | AGS21 正式固件编译成功并发布（dailook/immortalwrt-24.10 @ 24.10.7，maofan 主题 + Docker） |
| 2027-01-01 | UAX3000E 闭源固件编译成功并发布（padavanonly/immortalwrt-mt798x-6.6，MTK 闭源无线驱动，maofan 主题） |
| 2027-01-01 | S20P237 闭源固件编译成功并发布（padavanonly/immortalwrt-mt798x-6.6，MTK 闭源无线驱动，maofan 主题） |
| 2027-01-01 | 重写 README（开源/闭源分开、插件清单、上游源码致谢）；`prepare-build-host.sh` 兼容 uutils coreutils 与无 `ci-host-python-args` 的 feed；新增 `Upstream-Check.yml`（每天检查上游源码/配置更新，有变化才触发编译） |
