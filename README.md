# Codex Starter Setting

Codex Starter Setting is a Codex skill for people who are just starting to use Codex and want a disciplined workspace from day one.

## 中文介绍

Codex Starter Setting 是一个面向 Codex 新用户和个人工作流搭建者的开源 Skill。它帮助用户从第一天开始建立一套清晰、可追踪、可复盘的 Codex 工作台规则，避免项目文件散落、规则不同步、自动化漏跑无人补、交付结果没有留痕等常见问题。

它可以把每一个正式任务都纳入项目管理：先创建项目文件夹，再归档输入资料、过程记录、脚本、输出物和复盘记录；同时把长期规则沉淀到 `AGENTS.md` 和全局规则文件中，形成一个可长期使用的个人 Codex 工作系统。

## 它能实现什么

- 建立 `AGENTS.md`、全局工作台规则、新项目创建 SOP、复利与踩坑日志。
- 按 `ProjectXXX_ProjectName` 规范创建项目目录。
- 自动生成需求、输入、过程、输出、复盘、归档等项目结构。
- 记录项目目标、用户需求、关键约束、过程日志和完成标准。
- 修改长期规则时，同步检查全局规则文件和当前工作区 `AGENTS.md`。
- 对 CLI、Python、本地 Web、数据源和 LLM 工具执行真实运行期验证。
- 定时自动化任务漏跑后，在条件恢复时第一时间补跑并注明原因。
- 自动化任务完成后，同时保留 Codex 侧记录和外部通知结果。
- 避免明文记录敏感凭据，并要求用户亲自确认高风险操作。
- 通过项目日志和复盘，把踩坑经验沉淀为可复用工作流。

It helps Codex set up:

- `AGENTS.md` operating rules
- a global workspace rule file
- a project creation SOP
- numbered project folders
- project logs and retrospective logs
- runtime verification habits
- automation catch-up and dual-delivery rules

## Skill Folder

The installable skill is in:

```text
codex-starter-setting/
```

## Install

Copy the `codex-starter-setting` folder into your Codex skills directory:

```text
~/.codex/skills/codex-starter-setting
```

On Windows, this is usually:

```text
C:\Users\<you>\.codex\skills\codex-starter-setting
```

Restart Codex after copying the folder.

## Use

Ask Codex:

```text
Use $codex-starter-setting to set up my Codex workspace rules and project folder SOP.
```

You can also ask it to audit an existing workspace:

```text
Use $codex-starter-setting to review my AGENTS.md and workspace rules.
```

## What It Does Not Include

- No API keys
- No private credentials
- No machine-specific secrets
- No user-specific absolute paths as required defaults

## License

MIT

