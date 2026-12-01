# dsh-superagent-lab

[English](README.md) | [简体中文](README.zh-CN.md)

A public test ground for **dsh-superagent**, an automated agent for small
GitHub tasks. Requests arrive as issue comments or Feishu messages, the
agent works on a dedicated branch, and the result is proposed for human
review as a pull request.

## Purpose

This repository is deliberately small and low risk. It gives the
dsh-superagent workflow a safe place to run end to end: filing a request,
acknowledging it, making a focused change on a branch, and opening a pull
request for review. Because nothing here is production code, experiments
can be repeated without side effects.

## Repository layout

| Path | Description |
| --- | --- |
| `README.md` | Overview of the lab, its purpose and layout. |
| `README.zh-CN.md` | Chinese edition of this README. |
| `docs/note.md` | A short sample note used as the target of documentation experiments. |
| `docs/assets/` | Screenshots kept as before/after evidence in pull requests. |

## Getting started

There is nothing to install or build.

```bash
git clone https://github.com/Ifnotyouwho/dsh-superagent-lab.git
cd dsh-superagent-lab
```

Everything in the repository is plain Markdown and can be read or edited
with any text editor.

## How a change is made

1. A request is filed as an issue comment or a Feishu message, for
   example a typo fix or a documentation improvement.
2. The agent acknowledges the request and works on a branch named
   `agent/<task-name>`, based on the latest `main`.
3. The change is proposed in a pull request, where a person reviews and
   merges it.

## Contributing

Issues and pull requests are welcome as experiment subjects.

- Open an issue for a typo, a wording problem or a missing section.
- Keep pull requests small and focused on a single topic, written in the
  same plain-Markdown style as the files they touch.
- Make sure the English and Chinese READMEs stay in sync when a section
  changes.

## License

No license is published yet; until one is added, all rights are reserved
by the repository owner.

## Status

This is an early experiment. The repository holds documentation only, so
there is no build step, package manifest or test suite; every change is
small enough to review by reading its diff. Automated checks are not
configured, and pull requests are reviewed and merged by a person.
