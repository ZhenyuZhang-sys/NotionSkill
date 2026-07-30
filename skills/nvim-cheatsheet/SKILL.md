---
name: nvim-cheatsheet
description: |
  Answer Neovim keybinding / config / session questions from the user's ACTUAL local
  install, then record the answer into their Notion "Nvim 速查表" page so it accumulates
  into a personal cheat sheet.
  Use when: asked about a Neovim keybinding, "nvim 快捷键", how to do X in nvim, leader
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

Two jobs, always both: **answer accurately from the local install**, then **record it**.

## Target page

**Nvim 速查表** — `https://app.notion.com/p/3adc4bac311b8145a9f0e02d26858703`
(page id `3adc4bac-311b-8145-a9f0-e02d26858703`, top-level page)

Formatting of anything written there is governed by the **`notion-pages` skill** — that
skill outranks this one on titles, icons, table syntax, and which update command is safe.
This skill only decides *what* goes in and *where*.

## 1. Never answer from memory

Generic Vim/LazyVim docs are frequently wrong for this user's setup. **Read the actual
install before answering.** Their environment:

| What | Where |
|---|---|
| Config | `~/.config/nvim/` (LazyVim, `lazyvim.json` + `lazy-lock.json`) |
| Personal keymaps | `~/.config/nvim/lua/config/keymaps.lua` — **currently empty**, so defaults are unmodified |
| Personal plugin specs | `~/.config/nvim/lua/plugins/` |
| LazyVim defaults | `~/.local/share/nvim/lazy/LazyVim/lua/lazyvim/config/keymaps.lua` |
| Plugin keymaps | `~/.local/share/nvim/lazy/LazyVim/lua/lazyvim/plugins/*.lua` (`keys = {...}` blocks) |
| Sessions | `~/.local/state/nvim/sessions/` — one file per directory, `/` encoded as `%` |
| shada (marks/registers/oldfiles) | `~/.local/state/nvim/shada` |

Useful extraction one-liners:

```bash
# LazyVim default keymaps with descriptions
grep -oP '"\S+".*desc = "[^"]+"' ~/.local/share/nvim/lazy/LazyVim/lua/lazyvim/config/keymaps.lua

# leader-prefixed keys defined by plugin specs
cd ~/.local/share/nvim/lazy/LazyVim/lua/lazyvim/plugins && \
  grep -ohP '"<leader>\S*?"[^}]*?desc = "[^"]+"' *.lua lsp/*.lua

# is a plugin actually installed?
grep -o '"NAME[^"]*"' ~/.config/nvim/lazy-lock.json
```

If the user has since added personal keymaps, **those win** over LazyVim defaults — check
`lua/config/keymaps.lua` and `lua/plugins/` first every time; don't trust this file's claim
that it's empty.

## 2. Answer shape

- Lead with the **actual keys**, in a table. Keys in inline code: `` `<leader>qs` ``.
- Say **where the binding comes from** (LazyVim default / plugin X / personal config) —
  it tells the user whether they can safely rebind it.
- Call out **gotchas that cause "it doesn't work"**. The big one so far: sessions are
  stored per-directory, so you must `cd` back and launch bare `nvim` before `<leader>qs`.
- If two mechanisms overlap (e.g. `persistence.nvim` *and* `vim-obsession` are both
  installed), say so and give the "use A when…, use B when…" split.

## 3. Recording into Notion

After answering, append to the page. Pick the right existing section rather than piling
everything at the end — current sections:

`Session` · `窗口 & 分屏` · `Buffer & Tab` · `编辑` · `LSP & 代码` ·
`搜索 & 诊断 & 跳转` · `Git` · `终端 & 其他` · `没列出来的怎么查` ·
`不靠 session 也能恢复的东西`

- Adding rows to an existing table → `update_content`, anchor on a **plain-text cell**
  nearby (never on `<mention-page>`/`<page>` markup — it gets rewritten).
- Whole new topic → `insert_content` at end with a new `##` section, then mention it here.
- Keep the environment quote block at the top of the page accurate if nvim or LazyVim is
  upgraded (it currently says Neovim `v0.12.0`).

Don't re-record something already on the page. `notion-fetch` it first if unsure.

## 4. Scope

This skill is for **keybindings, session/state, and "how do I do X in nvim"**. Writing new
Lua config, debugging plugin load errors, or performance work isn't in scope — just do
that normally, and only record the resulting keybinding if one came out of it.
