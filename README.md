# OpenWrt x86_64 固件构建

GitHub Actions 自动编译 x86_64（Proxmox 虚拟机）OpenWrt 固件。基于 [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) 模板。

## 本仓库身份

| 项 | 值 |
|---|---|
| 管理地址 | 192.168.1.1 |
| 运行硬件 | Proxmox 虚拟机，AMD Ryzen 7 8745H，2GB 内存，单网口 eth0 |
| WAN | 单臂 PPPoE（eth0 同时承载 LAN 与 PPPoE，有意为之） |
| 主要服务 | OpenVPN（192.168.10.0/24）、WireGuard（192.168.9.0/24）、ZeroTier、samba4、vsftpd、DDNS（dynv6）、nlbwmon、upnp |
| 固件文件名前缀 | `x86_64-YYYYmmdd-HHMM-` |

**凭据不在本仓库**：PPPoE 账号、WireGuard/ZeroTier/DDNS/cloudflared 凭据、root 口令哈希全部存于私有仓库 [mmc1987/Openwrt_etc](https://github.com/mmc1987/Openwrt_etc)，编译时注入。本仓库公开，切勿把任何凭据提交进来。

姊妹仓库 [k2p_2.1](https://github.com/mmc1987/k2p_2.1) / [k2p_7.1](https://github.com/mmc1987/k2p_7.1)：K2P 路由器固件，架构不同（lede fork + 闭源双频驱动），配置不互通。

## 源码选择

- 源码：**官方 openwrt/openwrt @ openwrt-25.12**（apk 包管理）
- x86 无 K2P 的双频并发约束，直接用官方源；实机运行的就是本仓库产物
- 包选择见 `.config`：openvpn-openssl/easy-rsa、transmission、samba4-server、filebrowser、watchcat、cloudflared、miniupnpd-nftables、bind-host（防 DDNS 死锁）等
- `CONFIG_TARGET_ROOTFS_PARTSIZE=2000`（overlay 约 1.9G）

## 配置注入机制（重要）

workflow 的 "Load private files overlay" 步骤用 token 克隆私有仓库 `Openwrt_etc`：

1. 优先取仓库根 `etc/`（固件构建源），回退 `backup-OpenWrt/etc/`（路由器同步快照）
2. rsync 进 `openwrt/files/etc/`，**排除 dropbear 主机密钥与 uhttpd TLS 私钥**（设备首启自行生成，避免镜像外泄被中间人）
3. 口令哈希与 ZeroTier 身份文件保留注入（release 为 draft，仅仓库所有者可见）

所需 secret：`CONFIG_REPO_TOKEN` 或 `ACTIONS_TRIGGER_PAT`（对 Openwrt_etc 有读权限的 PAT）。未配置时跳过注入并告警，固件按默认配置出厂。

**Release 一律 draft**：固件烧有凭据，公开发布等于泄露。历史上 94240e8 曾改公开，已恢复。

配置修改流程：改 `Openwrt_etc/etc/` → 提交推送 → 重新编译。实机备份用 `Openwrt_etc/update-openwrt-backup.sh` 同步到 `backup-OpenWrt/`，再人工合并进 `etc/`（见该仓库 README）。

## 编译

### 云端（GitHub Actions，推荐）

- 触发：Actions → **OpenWrt Builder** → Run workflow（push 不自动触发；Update Checker 每 18 小时检测上游更新，有变化自动 dispatch）
- 流程：初始化环境 → 克隆官方源码 → 更新/安装 feeds → 注入私有配置 → 载入 `.config` → `make defconfig`（日志打印包符号差异）→ 下载源码包 → 编译 → 固件重命名 → 发布 **draft** Release
- 失败时进对应 run 看日志（重点看 Compile the firmware 步骤）
- 产物：`x86_64-时间戳-x86-64-generic-squashfs-combined-efi.img.gz`（刷盘用）等，sha256sums 按新文件名生成

### 本地

依赖（Ubuntu/Debian，勿用 macOS 直接编译）：

```sh
sudo apt install build-essential clang flex bison g++ gawk gettext git \
  libncurses-dev libssl-dev python3-setuptools rsync unzip zlib1g-dev file wget
```

步骤：

```sh
git clone https://github.com/openwrt/openwrt -b openwrt-25.12
cd openwrt
./scripts/feeds update -a
./scripts/feeds install -a
cp /path/to/OpenWrt-x86_64-firmware/.config .config
# 配置注入（需要 Openwrt_etc 读权限 token）：
git clone https://github.com/mmc1987/Openwrt_etc private-config
mkdir -p files/etc
rsync -a --exclude='/dropbear/dropbear_*_host_key' --exclude='/uhttpd.key' --exclude='/uhttpd.crt' \
  private-config/etc/ files/etc/
make defconfig
make download -j8
make -j$(nproc)        # 失败时改用 make -j1 V=s 看详细错误
```

产物在 `bin/targets/x86/64/`。

### .config 维护

- 目标机型：x86/64/generic，由 `make menuconfig` 生成
- 源码更新后 `make defconfig` 自动修正失效符号；workflow 日志会打印包符号差异，注意静默丢包
- 改包选择：本地 menuconfig 调整后提交新 `.config`，或直接编辑符号行

## 刷机（Proxmox 虚拟机）

1. 解压 `combined-efi.img.gz` 得到 raw 镜像
2. Proxmox 宿主机上写入虚拟磁盘（如 `qm importdisk <vmid> openwrt-...img local-lvm`），VM 设为 EFI 启动、磁盘挂为第一启动项
3. 单网口即可（单臂 PPPoE）；VM 网卡桥接的物理口需能收到光猫桥接后的 PPPoE 报文
4. 刷后电脑接 LAN 侧自动获取 IP，浏览器进 192.168.1.1，root 口令见 Openwrt_etc（哈希内置）
5. sysupgrade 保留配置：`/etc/sysupgrade.conf` 已含 `/etc/openvpn/`、`/root/WireGuard/`、`/etc/config/zero/`（ZeroTier 身份）

## 维护规则

- **凭据只进 Openwrt_etc（私有），本仓库与 README 不出现任何明文/哈希凭据**
- Release 必须 draft；overlay 的主机密钥排除列表不要删
- 实机配置漂移后：先跑同步脚本更新 backup-OpenWrt，再合并进 etc/，最后重新编译
- OpenVPN 为文件式管理（`/etc/openvpn/server.conf` 自启，不依赖 uci 段），改配置直接改该文件
- transmission/cloudflared 包已编译但 uci 停用，启用改 uci enabled 即可

## 已知问题

- WireGuard 对端若为 road-warrior（主动连入方），服务端 peer 不要配 endpoint_host
- DDNS ipv6 检测 URL（checkipv6.dyndns.com）可能连不上，用 `ip_source='network'` + `interface='wan_6'` 取接口地址
- ZeroTier 身份：uci `config_path` 必须指向实际存放 identity.secret 的目录（`/etc/config/zero`），否则重启换 node ID 需重新授权
- LAN 内 IoT 设备若解析矿池域名（DNS-rebind 警告），开 dnsmasq 查询日志定位排查
- 2GB 内存充裕，无需 K2P 式精简

## 致谢

模板 [P3TERX/Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt)（MIT），源码 [openwrt/openwrt](https://github.com/openwrt/openwrt)。