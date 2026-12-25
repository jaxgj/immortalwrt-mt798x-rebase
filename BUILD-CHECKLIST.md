# 编译前核对清单（每次编译必走）

> 流程：**核对版本 → 改 workflow → 编译**。顺序不可颠倒，禁止不核对直接编译。
> 本项目已自动化（见下「自动 rebase 项目」）——常规节奏由 `Auto Sync Upstream` 每周自动完成。

## 自动化项目结构（2026-12-25 起）

- **集成分支**：`25.12-integrated`（基于 chasey `25.12-dev-wifi7` + 自动合并 immortalwrt 更新 + 本项目 workflow）
- **`sync-upstream.yml`**：每周一 02:00（北京）自动：
  1. merge `immortalwrt/immortalwrt` 的 `openwrt-25.12` 最新
  2. merge `chasey-dev/immortalwrt-mt798x-rebase` 的 `25.12-dev-wifi7` 最新（MTK 闭源驱动层）
  3. 无冲突且有更新 → push `25.12-integrated` → 自动调用 `build-stock-be12pro.yml` 编译 + 发 Release
  4. 有冲突 → 分支保持原样 + 自动开 issue（列冲突文件），人工解决后 push
- **`build-stock-be12pro.yml`**：编译 workflow（`workflow_dispatch` 手动 + `workflow_call` 自动调用），clone 来源 = 本仓库 `25.12-integrated`
- 手动编译：用 `workflow_dispatch` 触发 `build-stock-be12pro.yml`（或用 `sync-upstream.yml` 先同步）

## 1. 核对版本更新

| 组件 | 查询方式 | 说明 |
|---|---|---|
| 固件源码 | `https://api.github.com/repos/jaxgj/immortalwrt-mt798x-rebase/commits?sha=25.12-integrated&per_page=5` | 看最新 sync commit 日期；确认 `sync-upstream.yml` 运行正常（无未解冲突 issue）|
| immortalwrt 上游 | `https://api.github.com/repos/immortalwrt/immortalwrt/branches/openwrt-25.12` | 自动同步自动跟进（uhttpd 那类滞后不再存在）|
| MTK 闭源层 | `https://api.github.com/repos/chasey-dev/immortalwrt-mt798x-rebase/commits?sha=25.12-dev-wifi7&per_page=5` | 自动同步；若含 WiFi 驱动（mt_wifi7/warp）变更，编译后必须完整回归 WiFi |
| honk 包 | `https://api.github.com/repos/kenzok8/openwrt-honk/releases/latest` | feed 动态拉取（编译自动用最新）；读 release body 确认无 breaking change |
| small feed | `https://api.github.com/repos/kenzok8/small/commits?per_page=3` | 动态拉取，风险低 |
| MaoFan 主题 | `https://api.github.com/repos/huladabang/luci-theme-maofan/releases/latest` | **写死在 workflow**，需手动更新（见下）|

### 历史编译记录（更新此表）

| 日期 | 集成树 HEAD | 源码基线 | honk | MaoFan | Release tag |
|---|---|---|---|---|---|
| 2026-12-21 | chasey c98177b34 | imm 11-11 | 2026.12.04.5 | 1.3.1 | honk-be12pro-20261221-140130-7 |
| 2026-12-23 | chasey c98177b34 | imm 11-11 | 2026.12.04.7 | 1.3.2 | honk-be12pro-20261223-173244-8 |
| 2026-12-25 | 新建 25.12-integrated | imm 12-23+ | .8 | 1.3.3 | （首次自动同步验证）|

## 2. MaoFan 升级三步（唯一需要改 workflow 的组件）

1. 核对新版 release 资产命名仍是四件套：`luci-theme-maofan_<ver>-r1_all.ipk` / `luci-app-maofan_<ver>-r1_all.ipk` / `maofan-data_<ver>-r1_all.ipk` / `maofan-stun-linux-arm64`
2. 在 `build-stock-be12pro.yml` 替换全部版本号（7 处字符串 / 6 行）：`Stage MaoFan v<X>`、`V=; R=` 行（2 处）、firstboot 脚本 3 个 ipk 名、Release body 一行
3. 本地验证 YAML：`python3 -c "import yaml; yaml.safe_load(open('.github/workflows/build-stock-be12pro.yml'))"`

## 3. 上游变更评估要点

- **honk release body 出现「启动检查」「内核模块」「modules.builtin」字样**：与自建内核/模块机制相关，确认兼容性
- **MTK 闭源层提交含 mt_wifi7/warp/connac_if**：闭源 WiFi 驱动变更，编译后完整回归（信号、双频、漫游）
- **chasey 树上的手动 patch**：`honk` 的 `lifecycle.sh` 托管判定放宽（`--store` 模式匹配）上游至今未修；如 chasey/immortalwrt 收编后可从 patches 退役
- **uhttpd P-384 等官方安全修**：自动同步后自然跟进（不再需要手补）

## 4. 编译与验收

1. 编译完成后**解包验证**：`grep -abo 'hsqs'` → `unsquashfs` → 核对 honk 版本 / MaoFan 版本 / `nft_queue.ko` / 无 nikki/mihomo/argon
2. 刷机验收：`ls /sys/kernel/btf/vmlinux`、`lsmod | grep -E 'sch_ingress|cls_bpf|veth|nft_queue'`、honk Loaded 节点、Doona 9527、SERVFAIL=0、geosite 无 zero-matcher
3. 更新本文件「历史编译记录」表
