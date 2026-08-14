# 3GPP 协议证据数据仓（3gpp_docs）

本仓库是 obsidian 3GPP 译码知识库（主仓 `aurorayaus/obsidian`）的**协议证据数据**，与主仓分离以控制主仓体积。

## 用途

主仓讲义正文按"Rel-19 严密溯源"规则引用本仓内容：TS 编号 + 章节/表/图号 + 本地路径（如 `3GPP_Rel19/processed/TS_36.212_36212-j30/content.md`）。

## 复原主仓锚点

将本仓 clone 到主仓的 `3gpp/` 目录下并命名为 `3GPP_Rel19`：

```bash
cd obsidian/3gpp
git clone https://gitee.com/aurorayaus/3gpp_docs.git 3GPP_Rel19
```

clone 完成后，讲义正文中的全部协议本地路径锚点即恢复可导航。

## 结构

| 目录 | 内容 |
|:---|:---|
| `archive/` | 官方下载包原件（不直接编辑） |
| `specs/` | 官方 Word 文档解压结果 |
| `processed/` | 结构化抽取（content.md/tables/media，agent 阅读检索用） |
| `manifest.csv` | 协议号、Rel-19 包名、SHA-256、官方 URL 清单 |

> 本仓内容来自 3GPP 官方 Rel-19 协议包（3GPP 版权），仅用于学习研究。
