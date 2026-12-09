# Agent Note: 为项目接入备注校验

Status: implemented

## Problem

项目要求提交前运行 `npm run verify-notes`，但仓库缺少 `package.json` 和校验脚本，现有命令无法执行，也无法检查未来的决策笔记。

## Decision

仓库在 `scripts/agent-notes/` 保存 `write-notes-like-deepseek` 技能的目录、格式和归档校验脚本，并以 `package.json` 提供 `verify-notes` 入口。脚本使用 Node.js 22.18 或更高版本直接运行 TypeScript，不依赖本机技能安装路径或额外的 npm 包。Jekyll 排除 `scripts/`，避免将校验工具发布到网站。

## Alternatives considered

- 直接调用全局技能目录的脚本：无需维护副本，但路径依赖个人环境，其他使用者和自动化环境无法可靠复用。
- 安装 `tsx` 运行同一组脚本：兼容更多 Node.js 版本，但需要额外安装依赖；当前环境已具备可直接运行 TypeScript 的 Node.js。

## Consequences

提交前可在项目根目录通过 `npm run verify-notes` 运行三项校验，不需要安装 npm 包。代价是运行者需要较新的 Node.js；仓库内脚本副本不会随全局技能自动更新，未来需要按需同步。

验证时运行 `npm run verify-notes`，并以临时格式错误的笔记确认校验返回非零状态。
