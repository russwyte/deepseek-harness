# Agent Note: Conversation tool cards follow the active locale for chrome

Status: implemented

English | [中文](2026-08-25-english-tool-card-chrome.zh.md)

## Problem

An English Web GUI still showed Chinese chrome on write, read, and search tool cards (`复制`, `其余 N 行`, `显示 N / M 行`). Terminal cards already received conversation-locale labels. Read, Diff, and Search primitives hardcoded Chinese strings and their conversation call sites never passed labels, so the English locale leaked those defaults.

## Decision

`ReadBlock`, `DiffBlock`, and `SearchBlock` accept an optional `labels` prop with the same default-to-existing-Chinese contract as `TerminalBlock`. The conversation tool cards (chat row and details panel) pass labels from the conversation `t` seat, built once in `readBlockLabels` / `diffBlockLabels` / `searchBlockLabels`. Chinese stays available through the zh dictionary; English no longer falls through to primitive defaults.

## Alternatives considered

- **Change primitive defaults to English** — rejected: unlocalized consumers and the existing zh component specs still rely on the Chinese defaults when no labels are passed.
- **A locale context inside ui-primitives** — rejected: the atoms stay cordis-free and receive copy as props, per the [locale rollout note](../architecture/2026-07-30-client-locale-full-rollout.md).

## Consequences

- An English locale shows English copy, collapse, and remaining-line chrome on write, read, and search cards.
- A Chinese locale still shows the previous Chinese chrome through the conversation dictionaries.
- Primitive unit specs keep asserting the Chinese defaults; conversation card specs add an English-seat case so a missing `labels` prop cannot regress silently.
