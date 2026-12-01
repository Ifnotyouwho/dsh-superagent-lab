# dsh-superagent-lab

[English](README.md) | [简体中文](README.zh-CN.md)

**dsh-superagent** 是一个面向小型 GitHub 任务的自动化智能体。本仓库是它的公开试验场：请求以 issue 评论或飞书消息的形式提交，智能体在独立分支上开展工作，并通过 pull request 将结果提交给人工审核。

## 用途

本仓库刻意保持精简、低风险，为 dsh-superagent 的工作流提供一个可以安全地端到端运行的场所：提交请求、确认请求、在分支上完成聚焦的修改，最后创建 pull request 供审核。由于这里没有生产代码，实验可以反复进行而不产生任何副作用。

## 仓库结构

| 路径 | 说明 |
| --- | --- |
| `README.md` | 本仓库的概览，包括用途与结构。 |
| `README.zh-CN.md` | 本 README 的中文版本。 |
| `docs/note.md` | 一段简短的示例笔记，用作文档类实验的对象。 |
| `docs/assets/` | 作为 pull request 前后对比证据的截图。 |

## 快速开始

本项目无需安装或构建。

```bash
git clone https://github.com/Ifnotyouwho/dsh-superagent-lab.git
cd dsh-superagent-lab
```

仓库中的内容全部是纯 Markdown 文本，可以用任意文本编辑器阅读或编辑。

## 修改流程

1. 通过 issue 评论或飞书消息提交请求，例如修正拼写错误或改进文档。
2. 智能体确认请求，并基于最新的 `main` 分支，在名为 `agent/<任务名>` 的分支上开展工作。
3. 修改以 pull request 的形式提交，由人工审核并合并。

## 参与贡献

欢迎通过 issue 和 pull request 参与试验。

- 发现拼写错误、措辞问题或缺失的章节，可以提交 issue。
- pull request 尽量保持小而聚焦，一次只处理一个主题，并沿用所修改文件的纯 Markdown 风格。
- 修改某个章节时，请同步更新中英文两个 README。

## 许可证

本仓库尚未发布许可证；在许可证补充之前，版权归仓库所有者所有。

## 状态

这是一个早期实验。仓库目前只包含文档，因此没有构建步骤、包清单或测试套件，每处改动的 diff 都小到可以直接阅读审阅。仓库未配置自动化检查，pull request 由人工审核并合并。
