---
name: nvim-cheatsheet
description: |
  The user forgets LazyVim keybindings and asks rather than looking them up. Answer from
  their ACTUAL local install, then log the question + answer into their Notion "Nvim 速查表"
  page so it accumulates into a record of what they personally keep forgetting.
  Use when: asked about a Neovim keybinding, "nvim 快捷键", "怎么在 nvim 里做 X", leader
  key mappings, LazyVim defaults, session save/restore, plugin keymaps, or when the user
  says a shortcut isn't working.
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - mcp__notion__notion-update-page
  - mcp__notion__notion-fetch
---

# Nvim Cheatsheet

The user doesn't want a pre-built manual — plenty of those exist. They want **a record of
the shortcuts they personally kept forgetting**, built up one question at a time.

So every nvim keybinding question gets **two** outputs: the answer, and a log entry.

## Target page

**Nvim 速查表** — `https://app.notion.com/p/3adc4bac311b8145a9f0e02d26858703`
(page id `3adc4bac-311b-8145-a9f0-e02d26858703`, top-level)

Structure:

| Section | What goes there |
|---|---|
| `速查` | **One row per key**, newest first. The at-a-glance table — this is the point of the page. |
| `详细记录` | A dated `###` entry per question, only when there's a gotcha or config worth keeping |
| `怎么查没记录过的` | Static. Leave alone. |
| `附:不靠 session…` | Static. Leave alone. |

Formatting is governed by the **`notion-pages` skill**, which outranks this one. This skill
only decides *what* gets logged and *where*.

## 1. Never answer from memory

Generic LazyVim docs are often wrong for this setup. **Read the actual install first.**

| What | Where |
|---|---|
| Config | `~/.config/nvim/` (LazyVim) |
| Personal keymaps | `~/.config/nvim/lua/config/keymaps.lua` — was empty as of 2026-07-30, **re-check every time** |
| Personal plugin specs | `~/.config/nvim/lua/plugins/` |
| LazyVim defaults | `~/.local/share/nvim/lazy/LazyVim/lua/lazyvim/config/keymaps.lua` |
| Plugin keymaps | `~/.local/share/nvim/lazy/LazyVim/lua/lazyvim/plugins/*.lua` (`keys = {…}`) |
| Sessions | `~/.local/state/nvim/sessions/` — one file per dir, `/` encoded as `%` |
| shada | `~/.local/state/nvim/shada` |

```bash
# LazyVim default keymaps with descriptions
grep -oP '"\S+".*desc = "[^"]+"' ~/.local/share/nvim/lazy/LazyVim/lua/lazyvim/config/keymaps.lua

# leader keys defined by plugin specs
cd ~/.local/share/nvim/lazy/LazyVim/lua/lazyvim/plugins && \
  grep -ohP '"<leader>\S*?"[^}]*?desc = "[^"]+"' *.lua lsp/*.lua

# is a plugin actually installed?
grep -o '"NAME[^"]*"' ~/.config/nvim/lazy-lock.json
```

Personal keymaps **win** over LazyVim defaults. Check `lua/config/keymaps.lua` and
`lua/plugins/` before trusting anything else.

## 2. Answering

- Lead with the keys in a table. Keys in inline code: `` `<leader>qs` ``.
- Say **where it comes from** (LazyVim default / plugin X / personal config) so they know
  whether it's safe to rebind.
- Call out the gotcha that makes it "not work". Those are the highest-value thing on the
  whole page — e.g. sessions are per-directory, so `cd` back and launch bare `nvim` first.
- Answer **only what was asked**. Don't dump adjacent categories they didn't ask about —
  that's what turned this page into a manual the first time and had to be undone.

## 3. Logging

**Always add a row to `速查`** — one row per key, newest at the top of the table:

| 按键 | 干什么 | 我当时问的 | 日期 |
|---|---|---|---|
| `` `<leader>qs` `` | 恢复**当前目录**的 session | nvim 退出之后怎么恢复 | 2026-07-30 |

- 我当时问的 = the user's own phrasing, roughly. That's the column that makes it findable
  later — they'll search their own words, not the official term.
- Multiple keys from one question → one row each, `同上` in the 我当时问的 column.
- Date in `YYYY-MM-DD`. Get it from the environment context, don't guess.

**Add a `详细记录` entry only if** there's a gotcha, a config snippet, or a
two-mechanisms-overlap explanation worth keeping. A plain "which key is it" needs no
detail entry — the 速查 row is enough. Heading format: `### YYYY-MM-DD · <问题原话>`.

Editing notes:

- Adding a table row → `update_content`, anchor on a **plain-text cell** near the insert
  point. Never anchor on `<mention-page>`/`<page>` markup — Notion rewrites it.
- New `详细记录` entry → anchor on the `## 详细记录` heading and insert right after it, so
  newest is on top.
- `notion-fetch` first if unsure whether something's already logged. Don't duplicate rows.
- Keep the environment quote at the top accurate if nvim or LazyVim gets upgraded.

## 4. Scope

Keybindings, session/state, "how do I do X in nvim". Writing new Lua config, debugging
plugin load failures, or perf work is normal work — do it, and only log a row if a
keybinding came out of it.
