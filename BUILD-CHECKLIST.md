# 编译前核对清单（每次编译必走）

> 流程：**核对版本 → 改 workflow → 编译**。顺序不可颠倒，禁止不核对直接编译。

## 1. 核对版本更新（每项都要查）

| 组件 | 查询方式 | 当前固件所含 | 说明 |
|---|---|---|---|
| 固件源码 | `https://api.github.com/repos/chasey-dev/immortalwrt-mt798x-rebase/branches/25.12-dev-wifi7` | 随编译时 HEAD | 比较 HEAD sha 与上次编译记录；有更新需阅读新 commit 内容（WiFi7 驱动/内核变更需谨慎评估） |
| honk 包 | `https://api.github.com/repos/kenzok8/openwrt-honk/releases/latest` | 由 feed 动态拉取，编译自动用最新 | 阅读 release body，确认无 breaking change；**核对 luci-app-honk 版本** |
| small feed | `https://api.github.com/repos/kenzok8/small/commits?per_page=3` | 同上 | 主要是 geodata 与 xray 更新，风险低 |
| MaoFan 主题 | `https://api.github.com/repos/huladabang/luci-theme-maofan/releases/latest` | **写死在 workflow**，需手动更新 | ⚠️ 见下方「MaoFan 升级三步」 |

### 上次编译记录（更新此表）

| 日期 | 固件源码 HEAD | honk | MaoFan | 产出 Release tag |
|---|---|---|---|---|
| 2026-12-21 | `c98177b34`（12-16） | 2026.12.04.5 | 1.3.1 | honk-be12pro-20261221-140130-7 |

## 2. MaoFan 升级三步（唯一需要改 workflow 的组件）

1. 核对新版 release 资产命名是否仍是 `luci-theme-maofan_<ver>-r1_all.ipk` / `luci-app-maofan_...` / `maofan-data_...` / `maofan-stun-linux-arm64` 四件套（历史上命名稳定，但需确认）
2. 替换 workflow 中全部版本号（共 7 处）：`Stage MaoFan v<X>` 步骤名、`V=; R=` 行（2 处）、firstboot 脚本中 3 个 ipk 文件名、Release body 一行
3. 本地验证 YAML：`python3 -c "import yaml; yaml.safe_load(open(...))"`

## 3. honk/上游变更评估要点

- **honk release body 出现「启动检查」「内核模块」「modules.builtin」字样**：与我们的内核/模块机制相关，需确认与自编译内核（6.12.118 + 闭源 mt76）兼容；必要时先读 issue
- **固件源码更新涉及 mt_wifi7/warp/connac_if**：闭源 WiFi 驱动变更，编译后需完整回归（WiFi 信号、双频、漫游）
- **workflow 自身被上游 honk 修复取代的手工 patch**：检查 `patches/`（本地备份）中的 lifecycle.sh 修改是否已被上游收编（托管判定 `--store` 模式匹配问题至今未修，仍需保留）

## 4. 编译与验收

1. push 后 workflow_dispatch 触发（Actions 若被 GitHub 自动禁用，先到 Actions 页面点启用横幅）
2. 编译完成后**解包验证**固件（不等刷机）：`grep -abo 'hsqs'` 定位 squashfs → `unsquashfs` → 核对 honk 版本 / MaoFan 版本 / `nft_queue.ko` 存在 / 无 nikki/mihomo/argon
3. 刷机验收清单：BTF 存在、`lsmod | grep -E 'sch_ingress|cls_bpf|veth|nft_queue'`、honk Loaded 节点数、Doona 9527、SERVFAIL=0、geosite 无 zero-matcher
4. 更新本文件「上次编译记录」表
