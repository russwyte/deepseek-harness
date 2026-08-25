# Agent Note: 会话工具卡片的界面文案跟随当前 locale

Status: implemented

[English](2026-08-25-english-tool-card-chrome.md) | 中文

## 问题

英文 Web GUI 的 write、read 与 search 工具卡片仍显示中文界面文案（`复制`、`其余 N 行`、`显示 N / M 行`）。terminal 卡片已经接收 conversation locale 的 labels。Read、Diff 与 Search 原子组件把中文字符串写死，且会话调用点从不传入 labels，因此英文 locale 会漏出这些默认值。

## 决策

`ReadBlock`、`DiffBlock` 与 `SearchBlock` 接受可选的 `labels` prop，默认值仍是原有中文字符串，契约与 `TerminalBlock` 相同。会话工具卡片（聊天行与详情面板）从 conversation 的 `t` 席位传入 labels，并由 `readBlockLabels` / `diffBlockLabels` / `searchBlockLabels` 各构建一次。中文仍可通过 zh 字典使用；英文不再回落到原子组件默认值。

## 考虑过的替代方案

- **把原子组件默认值改成英文**——不采纳：未本地化的消费方以及现有 zh 组件规格在未传入 labels 时仍依赖中文默认值。
- **在 ui-primitives 内做 locale 上下文**——不采纳：原子组件保持 zero-cordis，文案以 props 传入，见 [locale 全量接入说明](../architecture/2026-07-30-client-locale-full-rollout.zh.md)。

## 后果

- 英文 locale 下，write、read 与 search 卡片的复制、收起与其余行界面文案为英文。
- 中文 locale 仍通过 conversation 字典显示原先的中文界面文案。
- 原子组件单测继续断言中文默认值；会话卡片规格增加英文席位用例，避免漏传 `labels` 再次静默回归。
