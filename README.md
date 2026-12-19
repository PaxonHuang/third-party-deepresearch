# third-party-deepresearch — EchoGlove 研究资料集

本仓保存历史研究、论文笔记与外部项目索引。现行实现见 [EgoGlove](https://github.com/PaxonHuang/EgoGlove)，当前研发进展见 [EgoMotion Data-First 状态](https://github.com/PaxonHuang/EgoMotion/blob/research/data-first-architecture-20261124/docs/STATUS.md)。引用资料时标明来源、日期与研究假设。

## 结构

| 目录 | 内容 |
|------|------|
| `research/` | **EchoGlove 科研级原理文档**（2026-08-14 自 `EchoGlove-SLR-MOCAP-Beta/docs/deepresearch/` 迁入，后改名 research/）|
| `paper/` | 研究论文笔记（`2509FSGlove.md`、`2512OSMO.md`）|
| `repo/` | 第三方开源仓库参考（**gitignored**，见下）|

## research/ — EchoGlove 原理文档（10 主题 + index）

`01_signal_chain` 信号链 · `02_imu_fusion_madgwick` IMU+Madgwick（含 2026-08-11 梯度符号修正决策）· `03_hand_token_protocol` Hand Token v1 · `04_l1_edge_cnn` · `05_l2_gated_bi_cross_attn` · `06_l3_stgcn_vision` · `07_training_quant` · `08_nlp_tts` · `09_fk_mano_dual_rep` · `10_dex_mocap_teleop_tactile`（外部生态综述）· `index.md`（全景 + 真实性总表）

> 每篇含 LaTeX 核心公式 + 带张量维度的科研级 ASCII 网络图 + 四级真实性标注（✅/🟡/🔬/🌌）。依据历史生产设计与当前代码（`EgoGlove/firmware/shared/`、`relay/`）。默认 RESEARCH 状态，除非有新 source of truth 替代。

## repo/ — 第三方源码参考（gitignored，从上游重新获取）

`.gitignore` 排除 `repo/`（含大体积 zip 与第三方提取源码，避免重复版本化）。参考清单（zip 文件名）：

- `DOGlove-main.zip`（提取：`DOGlove-main/`）
- `dex-retargeting-main.zip`
- `dexbotic-main.zip`
- `osmo_tactile_glove-main.zip`
- `wuji-sdk-main.zip`
- `LucidOpenGlove/`

需要复现时记录上游 URL、版本和获取条件，源码从上游获取。

更改资料索引、引用或归档位置前，先读 [AGENTS.md](AGENTS.md)。
