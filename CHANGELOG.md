# 词库整理与应用优化 — 变更说明

## 当前状态（速览）

| 项目 | 数值 |
|---|---|
| 词库总数 | **2222** 词 |
| 核心高频词（core） | **1060**（47.7%，口径「严格学术核心·仅硬证据入核」，台账 `data/core_decisions.json` 可审计） |
| 词性/感情色彩分类覆盖 | **2158** 词带词性分类；其中 **1698** 词（形容词 486 ＋ 名词 735 ＋ 动词 477）带**感情色彩**（积极的 166 / 消极的 190 / 争议性的 22 / 中性的 1320），全库 **2222** 词带**语体色彩**（学术术语 257 / 书面语 210 / 口语 7 / 中性 1748）。其余 64 个 `pos=null` 条目是单词介词与介词性固定短语（词性索引只设形容词/副词/动词/名词/连词五类），前端展示名「介词」，名单见 README |
| 例句 | **6666** 条（每词 3 句，英文 + 中文对照） |
| 词表整理版本（`curation.json` 的 version，curate 流水线用；与前端存档 `wl_state_v1` 的 schema 版本无关） | **49** |

派生数字一律从当前产物实跑核对，不从本页推导。回归与巡检套件（`dom_smoke_test.js`、`smoke_test.py`、`smoke_test_extra.py`、`contrast_sweep.py` 等）的职责清单见 [docs/testing.md](docs/testing.md)。

面向使用者的文档是 [README.md](README.md)，现行规则见 [docs/](docs/README.md)。

整理日期：2026-11-12　|　数据来源：[guanjihuan.com 800 词表](https://www.guanjihuan.com/archives/4418)（CC BY）与 [344 词分类精选](https://www.guanjihuan.com/archives/24732)（CC BY）

内容与词典链接版权归原作者 Ji-Huan Guan（CC BY）。
