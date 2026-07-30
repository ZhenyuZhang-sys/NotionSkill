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
| `前缀速记` | The leader-group mnemonic table. Add a row only when a genuinely new prefix shows up. |
| `<字母> — <group>(中文)` | **One section per leader prefix**, each holding a 组合键 / 拆开讲 table |
| `怎么查还没记录过的` | Static. Leave alone. |
| `附:不靠 session…` | Static. Leave alone. |

Formatting is governed by the **`notion-pages` skill`**, which outranks this one. This skill
only decides *what* gets logged and *where*.

### Organize by category, not by time

Explicitly requested, after an earlier date-ordered version was rejected:

- **Group by leader prefix.** Section heading format: `## q — quit / session(退出与会话)`.
  New prefix → new `##` section, placed after `前缀速记`, alphabetical-ish by usefulness.
- **No date column. No "我当时问的" column.** Both were tried and removed.
- Exactly **two columns**: `组合键` and `拆开讲`.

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

## 3. Logging — the 拆开讲 column is the whole point

The user's goal is **memorization**, not lookup. So every row must decompose the key into
its mnemonic parts, one character at a time:

| 组合键 | 拆开讲 |
|---|---|
| `` `<leader>qs` `` | `q` quit/session 组 + `s` = **s**ession → 恢复**当前目录**的 session |
| `` `<leader>qS` `` | `q` + `S` = **S**elect(大写=变体)→ 列出所有 session 让你挑一个 |

Rules for that column:

1. **Name what each character stands for**, bolding the letter inside the English word:
   `` `l` = **l**ast ``. If a character has no mnemonic, say so rather than inventing one.
2. **Get the prefix's official label from LazyVim**, never guess:
   ```bash
   grep -oP '\{\s*"<leader>\w",\s*group = "[^"]+"' \
     ~/.local/share/nvim/lazy/LazyVim/lua/lazyvim/plugins/*.lua
   ```
   Confirmed so far: `c`=code `d`=debug `f`=file/find `g`=git `q`=quit/session
   `s`=search `u`=ui `x`=diagnostics/quickfix; plus `b`=buffer `w`=windows `<tab>`=tabs.
3. **Uppercase = variant of the lowercase one.** Say which lowercase key it varies.
4. End with `→ <一句话实际效果>`.

A gotcha, config snippet, or "two plugins overlap" explanation goes in a `###` subsection
**under its category section** — not in a separate dated log.

Editing notes:

- Adding a row → `update_content`, anchor on a **plain-text cell** near the insert point.
  Never anchor on `<mention-page>`/`<page>` markup — Notion rewrites it.
- New category → `insert_content`, or anchor on `## 怎么查还没记录过的` and insert before it.
- `notion-fetch` first if unsure whether a key is already logged. Don't duplicate rows.
- Keep the environment quote at the top accurate if nvim or LazyVim gets upgraded.

## 4. Scope

Keybindings, session/state, "how do I do X in nvim". Writing new Lua config, debugging
plugin load failures, or perf work is normal work — do it, and only log a row if a
keybinding came out of it.
