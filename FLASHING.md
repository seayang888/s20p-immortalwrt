# CLX-S20P ImmortalWrt 25.12 刷机教程（闭源 mt_wifi 版）

本教程对应 **`s20p-immortalwrt`** 仓库产出的 CLX-S20P（MT7986A / 2GB RAM / 128GB eMMC / 2×2.5G + 5×1G / Wi-Fi 6）固件，无线使用 **MTK 闭源 `mt_wifi 7.6.7.3` + `mtwifi-cfg`**，不是开源 mt76。

> **适用范围**：CLX-S20P。
> - 首次从原厂 OpenWrt 21.02 迁移：需要先备份原厂分区、把 `s20p-uboot` 的 FIP 写入 p3，再进 U-Boot 网页刷 4G GPT 和本固件。
> - 已经是我们这套 U-Boot + 4G GPT：后续升级只看第 5 节，不用再刷 FIP 和 GPT。
> - S20P 固件不能刷到 S20L / S20M。

---

## 1. 文件下载

### U-Boot FIP 与 4G GPT

以下文件已同步上传到本仓库 **`clx-s20p-immortalwrt-r6`** Release，也可以从 `s20p-uboot` 官方 Release 下载：

| 文件 | 用途 | 本仓库 Release（r6） | 上游 `s20p-uboot` |
|---|---|---|---|
| `fip-mt7986_clx_s20_SP2-Yuzhii-dhcpd_md5-05fb41d35b4b4d0808c414d33735129b.bin` | U-Boot v1.6 FIP，写入 p3 | [下载](https://github.com/seayang888/s20p-immortalwrt/releases/download/clx-s20p-immortalwrt-r6/fip-mt7986_clx_s20_SP2-Yuzhii-dhcpd_md5-05fb41d35b4b4d0808c414d33735129b.bin) | [s20p-uboot v1.6](https://github.com/seayang888/s20p-uboot/releases/tag/v1.6) |
| `GPT-clx-s20p-4096M-uboot-34s.bin` | 4G GPT 分区表（p5=4096MiB，p6 后移） | [下载](https://github.com/seayang888/s20p-immortalwrt/releases/download/clx-s20p-immortalwrt-r6/GPT-clx-s20p-4096M-uboot-34s.bin) | [最新固定链接](https://github.com/seayang888/s20p-uboot/releases/latest/download/GPT-clx-s20p-4096M-uboot-34s.bin) |

校验值（与 `s20p-uboot v1.6` 的 `SHA256SUMS.txt` 一致）：

```text
FIP  fip-mt7986_clx_s20_SP2-Yuzhii-dhcpd_md5-05fb41d35b4b4d0808c414d33735129b.bin
     size   725160 bytes
     sha256 25f8556a0194001d7e9db849f1c7b8926cb0a0b2b9b7fef97049e4681f664f45

GPT  GPT-clx-s20p-4096M-uboot-34s.bin
     size   17408 bytes
     sha256 31dff02da6e58b8bfd9c4bc8933ddd823e611e2bbe5c9e910986b15b672aa0ab
```

- U-Boot 仓库（FIP/GPT 上游，最新版以 Releases 为准）：<https://github.com/seayang888/s20p-uboot/releases>
- U-Boot / FIP 写入与救砖详细教程：<https://github.com/seayang888/s20p-uboot/blob/clx-s20p/FLASHING.md>

> 如果 `s20p-uboot` 发布了比 v1.6 更新的 FIP，文件名里的 md5 会变化，请从 Releases 或 `latest` 页面下载最新 FIP；GPT 文件名固定，最新链接是：
> <https://github.com/seayang888/s20p-uboot/releases/latest/download/GPT-clx-s20p-4096M-uboot-34s.bin>
>
> 4G GPT 必须匹配本机 eMMC 几何。本 GPT 的 `last_usable_lba = 239682559`（对应总扇区数 239682593）。写 GPT 前先核对 `blockdev --getsz /dev/mmcblk0`，不一致就不要写。

### 固件

打开本仓库 Releases：<https://github.com/seayang888/s20p-immortalwrt/releases>，下载最新版本的：

| 文件 | 用途 |
|---|---|
| `immortalwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin` | **正式刷机包**（U-Boot 网页 / LuCI / `sysupgrade` 都刷它） |
| `immortalwrt-mediatek-filogic-clx_s20p-initramfs-kernel.bin` | 内存验证/救砖包（RAM 启动，不写 eMMC） |
| `immortalwrt-mediatek-filogic-clx_s20p.manifest` | 包清单，可核对版本与 kmod |
| `sha256sums` / `SHA256SUMS.txt` | 哈希校验 |

电脑端校验示例：

```bash
sha256sum immortalwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin
```

Windows PowerShell：

```powershell
Get-FileHash .\immortalwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin -Algorithm SHA256
Get-FileHash .\fip-mt7986_clx_s20_SP2-Yuzhii-dhcpd_md5-05fb41d35b4b4d0808c414d33735129b.bin -Algorithm SHA256
Get-FileHash .\GPT-clx-s20p-4096M-uboot-34s.bin -Algorithm SHA256
```

哈希与 Release 一致再刷。

---

## 2. 首次迁移前的备份（必做）

如果设备还在原厂 OpenWrt 21.02，**在写 FIP / GPT 之前必须先把原厂分区备份到电脑**。`/tmp` 是内存盘，重启后备份全部丢失。

### 2.1 登录原厂系统

原厂地址一般是 `192.168.8.1`。SSH 22 端口进不去时先 Telnet 开启 Dropbear：

```sh
telnet 192.168.8.1
```

```sh
uci set dropbear.@dropbear[0].enable='1'
uci commit dropbear
/etc/init.d/dropbear restart
```

电脑上 SSH 登录：

```bash
ssh root@192.168.8.1
```

### 2.2 备份 p1–p5、GPT、BL2、permanent_config

```sh
mkdir -p /tmp/s20p-backup
cd /tmp/s20p-backup

# 原厂 p1-p5
dd if=/dev/mmcblk0p1 of=mmcblk0p1_uboot-env.bin bs=1M conv=fsync
dd if=/dev/mmcblk0p2 of=mmcblk0p2_factory.bin bs=1M conv=fsync
dd if=/dev/mmcblk0p3 of=mmcblk0p3_fip.bin bs=1M conv=fsync
dd if=/dev/mmcblk0p4 of=mmcblk0p4_kernel.bin bs=1M conv=fsync
dd if=/dev/mmcblk0p5 of=mmcblk0p5_rootfs.bin bs=1M conv=fsync

# 原厂 GPT（前 34 扇区）
dd if=/dev/mmcblk0 of=mmcblk0_gpt.bin bs=512 count=34 conv=fsync

# BL2（只备份，绝不要用 dd 重写）
dd if=/dev/mmcblk0boot0 of=mmcblk0boot0_bl2.bin bs=1M conv=fsync

# p6 permanent_config 里需要保留的小文件
if [ -d /permanent_config ]; then
  tar -czf permanent_config.tar.gz -C /permanent_config . 2>/dev/null || true
fi

sha256sum * > SHA256SUMS
sync
ls -lh
```

**重启前**把备份拉到电脑并核对 SHA-256（Linux / macOS / WSL）：

```bash
mkdir -p s20p-backup
for f in mmcblk0p1_uboot-env.bin mmcblk0p2_factory.bin mmcblk0p3_fip.bin \
         mmcblk0p4_kernel.bin mmcblk0p5_rootfs.bin mmcblk0_gpt.bin \
         mmcblk0boot0_bl2.bin permanent_config.tar.gz SHA256SUMS; do
  ssh root@192.168.8.1 "cat /tmp/s20p-backup/$f" > "s20p-backup/$f"
done
cd s20p-backup && sha256sum -c SHA256SUMS
```

Windows 请使用二进制安全方式（`scp -O` 或 Python/paramiko），不要用 PowerShell 文本重定向传二进制。

> `mmcblk0p2_factory.bin` 是每台机器独有的校准数据，绝不能丢，也不要写别人的备份。
> 后续刷 4G GPT 会重建 p6，原 p6 数据会丢失。

---

## 3. 首次写入 U-Boot FIP（p3）

如果机器已经是我们的 `s20p-uboot`，跳过本节。

把 FIP 上传到设备 `/tmp/uboot.bin`：

```bash
scp -O ./fip-mt7986_clx_s20_SP2-Yuzhii-dhcpd_md5-05fb41d35b4b4d0808c414d33735129b.bin root@192.168.8.1:/tmp/uboot.bin
```

SSH 登录设备，核对哈希和目标分区后只写 p3：

```sh
# 1) 校验 FIP 哈希
sha256sum /tmp/uboot.bin
# 应为 25f8556a0194001d7e9db849f1c7b8926cb0a0b2b9b7fef97049e4681f664f45

# 2) 确认 fip 分区是 /dev/mmcblk0p3
dev=$(blkid -t PARTLABEL=fip -o device)
echo "fip device = $dev"
[ "$dev" = "/dev/mmcblk0p3" ] || { echo "意外目标，中止"; exit 1; }

# 3) 哈希确认
[ "$(sha256sum /tmp/uboot.bin | cut -d' ' -f1)" = "25f8556a0194001d7e9db849f1c7b8926cb0a0b2b9b7fef97049e4681f664f45" ] || { echo "FIP 哈希不符，中止"; exit 1; }

# 4) 只写 p3
dd if=/tmp/uboot.bin of="$dev" bs=1M conv=fsync

# 5) 回读校验 725160 字节
sync
head -c 725160 /dev/mmcblk0p3 | sha256sum
```

回读哈希必须仍是 `25f8556a...f664f45`，不一致就停下不要重启。

> 不要用 `dd` 写 GPT，也不要动 `mmcblk0boot0`（BL2）。完整 U-Boot/TTL 救砖流程见：
> <https://github.com/seayang888/s20p-uboot/blob/clx-s20p/FLASHING.md>

---

## 4. 刷机方式 A：U-Boot 网页刷写（首次迁移 / 救砖推荐）

1. 路由器**断电**。
2. 电脑用网线直连路由器 LAN 口，关闭 Wi-Fi、代理、VPN。
3. 按住机身 **Reset 键**，同时上电，保持约 **6 秒** 后松开。
4. 电脑网卡设为自动获取 DHCP，或手动设为 `192.168.1.2/24`。
5. 浏览器打开 `http://192.168.1.1`，进入 **S20P Firmware Lab** 页面。
6. **先上传 4G GPT**（只在原厂 256M rootfs 或 GPT 损坏时需要）：
   - 文件：`GPT-clx-s20p-4096M-uboot-34s.bin`
   - 校验 SHA-256：`31dff02da6e58b8bfd9c4bc8933ddd823e611e2bbe5c9e910986b15b672aa0ab`
   - 刷 GPT 会重建 p6，原 p6 数据丢失。
7. **再上传固件 sysupgrade**：
   - 文件：`immortalwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin`
   - 上传并等待刷写完成。
8. 刷完后路由器自动重启。电脑网卡改回自动获取 DHCP，或手动 `192.168.8.2/24`。
9. 浏览器打开 `http://192.168.8.1`，用户名 `root`，密码 `password`。

> 刷写期间不要断电、不要拔网线、不要关闭页面。首次启动创建 f2fs overlay 会稍慢，等 1–2 分钟。

---

## 5. 后续升级：在现有 ImmortalWrt 里升级

适用于已经运行本仓库固件、U-Boot 和 4G GPT 都已就位的设备。

### 5.1 LuCI 网页升级

1. 打开 `http://192.168.8.1` 登录 LuCI。
2. 进入 **系统 → 备份/升级**。
3. 选择 `immortalwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin`。
4. 是否保留配置：
   - **不勾选保留配置**：干净安装，应用固件默认值（IP `192.168.8.1`、密码 `password`、Pulse 主题、默认开启无线）。
   - **勾选保留配置**：保留当前 IP/密码/无线/网络配置，不会应用新固件默认值。
5. 点击刷写，等待自动重启（约 1–2 分钟）。

### 5.2 SSH 命令行升级

```bash
scp -O immortalwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin root@192.168.8.1:/tmp/sysupgrade.bin
```

SSH 登录后：

```sh
sha256sum /tmp/sysupgrade.bin   # 与 Release 哈希一致

# 不保留配置（应用默认值；会清空当前配置）
sysupgrade -n /tmp/sysupgrade.bin

# 保留当前配置则去掉 -n：
# sysupgrade /tmp/sysupgrade.bin
```

### 5.3 使用 U-Boot 网页升级

已经是我们这套 U-Boot 时：断电 → 按住 Reset 上电 6 秒 → `http://192.168.1.1` → 直接上传新的 `sysupgrade.bin`，**不需要再刷 GPT**。

---

## 6. 固件默认值与首次检查

### 默认值

| 项目 | 默认值 |
|---|---|
| LAN IP | `192.168.8.1/24` |
| 用户名 / 密码 | `root` / `password` |
| 默认主题 | Pulse（另有 Cream / Rose） |
| 2.4G AP | 开启，SSID `ImmortalWrt-2.4G`，默认无加密 |
| 5G AP | 开启，SSID `ImmortalWrt-5G`，默认无加密 |
| 有线映射 | `lan1`–`lan5` 千兆 LAN，`lan6` 2.5G LAN，`eth1` 2.5G WAN |
| 无线驱动 | 闭源 `mt_wifi 7.6.7.3` + `mtwifi-cfg` |
| 管理服务 | SSH 22（Dropbear），Web 80（uhttpd） |
| 包管理器 | `apk`（ImmortalWrt 25.12） |

首次登录后请立即：

1. 修改 root 密码。
2. 给 2.4G/5G 设置 WPA2/WPA3 密码（默认是开放网络）。

### 检查清单

1. **登录**：`http://192.168.8.1`，`root` / `password`。
2. **主题**：默认 Pulse 深色玻璃主题，系统里可切换 Cream / Rose。
3. **端口**：概览端口状态 / `网络 → 接口` 应显示 `br-lan` 包含 `lan1 lan2 lan3 lan4 lan5 lan6`，WAN 为 `eth1`。
4. **闭源无线**：
   ```sh
   lsmod | grep mt_wifi
   ls /etc/wireless/l1profile.dat
   iw dev
   ```
   应能看到 `mt_wifi` 模块和两个无线接口；不应出现 `mt7915e` / `mt76` 开源驱动。
5. **系统信息**：
   ```sh
   cat /etc/openwrt_release
   apk list --installed | grep -E 'mtwifi|mt_wifi|luci-app-diskman|luci-app-ttyd'
   ```
6. **插件与主题**：系统菜单应有挂载点、磁盘管理、终端（在“系统 → 终端”下）、重启；主题为 Pulse / Cream / Rose。

---

## 7. 常见问题

### 刷完进不去 `192.168.8.1`

- 确认电脑网卡在 `192.168.8.0/24` 或自动获取 DHCP，关闭代理/VPN。
- 首次启动创建 f2fs overlay，等 1–2 分钟再刷新。
- 没先刷 4G GPT 就直接刷 sysupgrade，overlay 可能创建失败：回 U-Boot 网页先传 4G GPT，再传 sysupgrade。
- 保留了旧配置时 IP 可能还是旧的；用 `sysupgrade -n` 或 U-Boot 网页清配置重刷。

### 没有无线 / 无线起不来

- 本固件是闭源 `mt_wifi`，不是 mt76：
  ```sh
  lsmod | grep mt_wifi
  dmesg | grep -iE 'mt_wifi|wifi|eeprom|conninfra|warp'
  cat /etc/wireless/l1profile.dat
  ```
- 检查 p2 `factory` 分区还在、没有写坏；Wi-Fi 校准数据来自原厂 p2 factory。
- 若保留旧配置导致无线配置异常，用 `sysupgrade -n` 清配置重刷最新 Release。

### 概览端口不对 / 没有 lan5、lan6

- 确认刷的是最新 `clx-s20p-immortalwrt` Release。
- 检查：
  ```sh
  cat /etc/board.json
  ls /sys/class/net/br-lan/brif/
  ```
  `lan.ports` 应为 `lan1 lan2 lan3 lan4 lan5 lan6`，`wan.device` 为 `eth1`。
- 保留旧配置升级可能带旧映射，用 `sysupgrade -n` 重刷。

### 忘记密码 / Web 打不开

进 U-Boot 网页（断电 → 按住 Reset 上电 6 秒 → `http://192.168.1.1`）重新上传 `sysupgrade.bin`，恢复默认 `root` / `password`。也可以用 `initramfs-kernel.bin` 做 RAM 启动验证。

### 升级后 IP/密码/主题没变

因为勾选了保留配置或用了不带 `-n` 的 `sysupgrade`。用 `sysupgrade -n` 或 U-Boot 网页重刷清配置。

### 刷机失败 / 变砖

1. 不要反复断电；重新进 U-Boot 网页（Reset 6 秒）重传 `sysupgrade.bin`。
2. 进不去 U-Boot 网页：TTL 115200 8N1 看启动日志。
3. GPT 问题：在 U-Boot 网页重传 `GPT-clx-s20p-4096M-uboot-34s.bin`；不要用官方 `mt798x-gpt emmc` 或其他机型 GPT。
4. 详细救砖流程见 <https://github.com/seayang888/s20p-uboot/blob/clx-s20p/FLASHING.md>。

---

## 8. 源码与构建

本仓库是 ImmortalWrt 25.12 + MTK OpenWrt Feeds 的完整源码快照，构建由 GitHub Actions 自动完成：

- `.github/workflows/build.yml`：生成配置（闭源 `mt_wifi 7.6.7.3`、`mtwifi-cfg`、`warp`、`conninfra`、`hnat`，排除 mt76）、编译、门禁校验并自动发布 Release。
- `target/linux/mediatek/dts-ext/mt7986a-clx-s20p.dts` + `mt7986a-clx-s20-common.dtsi`：S20P 设备树。
- `target/linux/mediatek/image/filogic-ext.mk`：`clx_s20p` 设备定义。
- `target/linux/mediatek/filogic/base-files/etc/board.d/02_network`：7 口映射。
- `files/`：Pulse / Cream / Rose 主题、`99-s20p-defaults`（默认 IP、密码、无线启用、默认主题）。

触发方式：推送到 `25.12` 分支或手动 `workflow_dispatch`。构建成功后自动发布 `clx-s20p-immortalwrt-rN`。

---

## 9. 相关仓库

- 本仓库（S20P 闭源固件）：<https://github.com/seayang888/s20p-immortalwrt>
- U-Boot / FIP / GPT 仓库：<https://github.com/seayang888/s20p-uboot>
- 旧版开源 mt76 固件仓库：<https://github.com/seayang888/s20p-openwrt>
