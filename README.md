# CLX-S20P ImmortalWrt 25.12（闭源 mt_wifi）

本仓库用于构建 **CLX-S20P**（MT7986A / 2GB RAM / 128GB eMMC / 2×2.5G + 5×1G / Wi-Fi 6）的 ImmortalWrt 25.12 固件，无线采用闭源 **MTK `mt_wifi 7.6.7.3` + `mtwifi-cfg`**。

- **刷机教程（含 U-Boot / 4G GPT 下载链接）**：[FLASHING.md](FLASHING.md)
- **固件 Releases**：<https://github.com/seayang888/s20p-immortalwrt/releases>
- **U-Boot / GPT 仓库**：<https://github.com/seayang888/s20p-uboot>

> 仅适用于 CLX-S20P；不能刷到 S20L / S20M。首次从原厂迁移需先备份，并按 `FLASHING.md` 写入 U-Boot FIP 和 4G GPT。

---

# ImmortalWrt - MT798x

```
This repository is worked on ImmortalWrt with MTK OpenWrt Feeds patches imported.
```

## Commit Cutoff Revisions

### ImmortalWrt: [8ad73ba](https://github.com/immortalwrt/immortalwrt/commit/8ad73ba681cad9344e94cd4ca2093d681fe28471)

```
projectsmirrors: drop dead kernel mirror

Signed-off-by: Tianling Shen <cnsztl@immortalwrt.org>
(cherry picked from commit 6e4641e185d08dc48298c32157fbcb12aa831d08)
```

### MTK OpenWrt Feeds: [dc15e8a](https://github.com/mediatek/mtk-openwrt-feeds/commit/dc15e8aadeace4d739cade5d11907559b9bb1bcc)

```
[kernel-6.12][common][eth/ppe][Fix build warnings and errors for 32-bit and config compatibility]

[Description]
Fix build warnings and errors for 32-bit and config compatibility.
 - Fix build error without CONFIG_XFRM.
 - Fix 64-bit division by using div64_u64().
 - Fix printf format warning by casting addr to unsigned long long.
 - Guard usxgmii debugfs entry with CONFIG_PCS_MTK_USXGMII.

[Root Cause]
N/A

[Solution]
N/A

[How to Verify]
N/A

[Info to Customer]
N/A


Change-Id: I97a527f70bd320612c211206602e622fc6cf6fff
```

### l1parser: [081bb31](https://github.com/chasey-dev/l1parser/commit/081bb31211efc74594d25bfd1bb5811f3408a205)

```
feat(ucode): add get all device map support
```
## About External Devices HNAT
> [!WARNING]
> Current HNAT support for external devices is basic and lack of complete test for various types. Please use with caution.

> [!IMPORTANT]
> Please keep interface `rxppd` in your bridge device (e.g. `br-lan`) while using external device HNAT.

### Support Matrix:
|               |  Ext as WAN   | Ext as LAN                |
|   :----:      |   :----:      | :----:                    |
|  **Ethernet** |      ✔️       |   ❌                     |
| **AP/ApCli**  |      ✔️       |   ⚠️(**Untested**)       |

## Acknowledgements
HNAT support for external devices is adapted from [Padavanonly's repo](https://github.com/padavanonly/immortalwrt-mt798x-6.6). 