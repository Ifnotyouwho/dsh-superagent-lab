# dsh-superagent-lab

[English](README.md) | [简体中文](README.zh-CN.md)

**dsh-superagent** 是一个面向小型 GitHub 任务的自动化智能体。本仓库是它的公开试验场：请求以 issue 评论的形式提交，智能体在独立分支上开展工作，并通过 pull request 将结果提交给人工审核。

## 用途

本仓库刻意保持精简、低风险，为 dsh-superagent 的工作流提供一个可以安全地端到端运行的场所：提交请求、确认请求、在分支上完成聚焦的修改，最后创建 pull request 供审核。由于这里没有生产代码，实验可以反复进行而不产生任何副作用。

## 仓库结构

| 路径 | 说明 |
| --- | --- |
| `README.md` | 本仓库的概览，包括用途与结构。 |
| `README.zh-CN.md` | 本 README 的中文版本。 |
| `docs/note.md` | 一段简短的示例笔记，用作文档类实验的对象。 |

## 快速开始

本项目无需安装或构建。

```bash
git clone https://github.com/Ifnotyouwho/dsh-superagent-lab.git
cd dsh-superagent-lab
```

仓库中的内容全部是纯 Markdown 文本，可以用任意文本编辑器阅读或编辑。

## 修改流程

1. 通过 issue 评论提交请求，例如修正拼写错误或改进文档。
2. 智能体确认请求，并基于最新的 `main` 分支，在名为 `agent/<任务名>` 的分支上开展工作。
3. 修改以 pull request 的形式提交，由人工审核并合并。

## 状态

这是一个早期实验。仓库目前只包含文档，没有应用代码、测试套件或 CI 流水线，因此审核在 pull request 上人工进行。
