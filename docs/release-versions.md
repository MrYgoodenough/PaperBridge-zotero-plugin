<!-- Published platform versions, download options and upgrade scope. -->
# 版本与下载选择

Linux/Windows 与独立 macOS 版本分别维护，**不能仅按版本号大小或仓库 Latest 选包**。

| Release | 平台与用途 |
| --- | --- |
| [0.4.3](https://github.com/MrYgoodenough/PaperBridge-zotero-plugin/releases/tag/v0.4.3) | 当前 macOS Apple Silicon 发行版。提供自带 Python、本地 Python 两种 XPI 和对应源码。通过 Zotero 从文件安装。 |
| [0.3.7](https://github.com/MrYgoodenough/PaperBridge-zotero-plugin/releases/tag/v0.3.7) | 当前 Linux x64 / Windows x64 稳定版本；集中修复任务、保存、字体、公式保护、排版与阅读，并交付对应源码。 |
| [0.3.4](https://github.com/MrYgoodenough/PaperBridge-zotero-plugin/releases/tag/v0.3.4) | Linux/Windows 历史修正版；修复 0.3.3 后端 health 仍报告 0.3.2 的版本不一致。新安装优先 0.3.7。 |
| [0.3.3](https://github.com/MrYgoodenough/PaperBridge-zotero-plugin/releases/tag/v0.3.3) | Linux/Windows 历史版本；加入双侧段落悬停高亮，改善抽取空白/连字符差异。新安装优先 0.3.7。 |
| [0.4.2](https://github.com/MrYgoodenough/PaperBridge-zotero-plugin/releases/tag/v0.4.2) | macOS Apple Silicon 历史自带 Python 版，仍带 GitHub Latest 标记。Apple Silicon 新安装和升级请选择 0.4.3。 |
| [0.3.1](https://github.com/MrYgoodenough/PaperBridge-zotero-plugin/releases/tag/v0.3.1) | 早期版本，提供 macOS arm64 和 Windows x64 XPI。 |

0.3.5 / 0.3.6 为开发/候选阶段，不是当前公开 Release 列表中的独立版本。
共享分支的新功能不自动代表独立 macOS 包已有同样行为，反之亦然。

## macOS 0.4.3 安装与验收

包内依赖要求 macOS 15 或更新版本。本地 Python 变体需要 arm64 CPython 3.12。旧 0.4.2 的更新地址为占位地址，请在 Zotero 中从文件覆盖安装 0.4.3。

两个发行包均完成 macOS 26 与 Zotero 10.0.8 的隔离原生安装、引擎启动和冷重开验收。0.4.2 的资料迁移在 [PR #4 的独立候选包](https://github.com/MrYgoodenough/PaperBridge-zotero-plugin/pull/4) 上验证。公开自动更新和真实论文翻译质量仍待验收。

## 同一 Release 为什么有多个文件

- `linux-x64.xpi` / `windows-x64.xpi` / `macos-arm64.xpi`：对应系统的自带 Python 版，通常选它。
- `*-local-python.xpi`：借用本机同架构 CPython 3.12；依赖和模型仍随包提供，不是本地翻译模型。
- `*-corresponding-sources.zip`：用于对应源码交付，不用于 Zotero 插件安装；内部包含交付清单及它所覆盖的平台/模式包 inventory，不以文件名暗示额外平台已完成。
- GitHub 自动生成的 **Source code (zip/tar.gz)**：标签处的仓库快照，不等同于包含固定上游归档和构建输入的 corresponding-sources ZIP。

Release 仅保留安装包与必要的对应源码 ZIP，不提供独立 `.sha256`、inventory
或外置 manifest；这些文件在本地仍保留。发布验证使用实际包哈希、平台 feed
的 `update_hash`、GitHub asset digest 及源码 ZIP 内的交付清单。
更新前正常退出并备份 Zotero；具体支持边界与验包流程见[发布指南](releasing.md)。
