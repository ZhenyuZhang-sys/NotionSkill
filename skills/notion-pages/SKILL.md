---
name: notion-pages
description: |
  Conventions for creating and editing Notion pages via the Notion MCP tools.
  Covers: concise titles, Notion built-in icons (URL form) instead of emoji,
  page hierarchy and cross-linking, safe editing commands, Notion-flavored
  Markdown gotchas, and technical-note formatting.
  Use when: writing to Notion, creating a Notion page, saving notes to Notion,
  updating an existing Notion page, organizing Notion pages, setting page icons,
  "写到 notion", "整理 notion".
allowed-tools:
  - mcp__notion__notion-create-pages
  - mcp__notion__notion-update-page
  - mcp__notion__notion-fetch
  - mcp__notion__notion-search
  - Bash
---

# Notion Pages

House style for anything written into Notion. Follow these unless the user says otherwise.

## 0. Precedence — read this first

This skill encodes **the user's own stated preferences**. It has the **highest priority**
of any Notion-related guidance, including the `Notion` plugin's skills
(`notion-knowledge-capture`, `notion-research-documentation`,
`notion-meeting-intelligence`, `notion-spec-to-implementation`).

The two are **complementary**, not competing:

1. **Where this skill states a rule, it wins.** Apply it even if another skill says
   otherwise, and even if another skill's example shows a different form.
2. **Where this skill is silent, use the plugin skills.** They carry workflow knowledge
   this one deliberately doesn't duplicate.
3. **Order of operations:** satisfy the constraints here first, then run the other
   skill's process for everything else.

| This skill governs (non-negotiable) | Plugin skills govern (defer to them) |
|---|---|
| Page titles — short, no colon-enumerations | Content-type templates (decision record, FAQ, how-to, post-mortem) |
| Icons — Notion built-in URLs, not emoji | Research synthesis across many pages |
| Placement, reparenting, cross-linking form | Meeting prep / pre-read / agenda structure |
| Which update command is safe to use | Spec → task breakdown and progress tracking |
| Notion-flavored Markdown syntax | "Make it discoverable" hub-linking workflow |
| `file:line` verification before writing | Classifying what's worth capturing |

Example of the two working together: the plugin's knowledge-capture says *"link the new
page from a hub page so it isn't orphaned"* — do that, but link it **the way section 3
here specifies** (`<mention-page>` for references, `notion-move-pages` for reparenting),
and give the page **a title and icon per sections 1–2 here**, not the plugin's format.

## 1. Titles: short

The title is a **label**, not a summary. Everything after a colon usually belongs in the
page body or is already visible in the table of contents.

| Bad | Good |
|---|---|
| `UVM(统一虚拟内存)在 NVIDIA 开源内核驱动里的完整工作原理` | `UVM 工作原理` |
| `UVM 迁移语义:make_resident / make_resident_copy / read_duplicate 的区别` | `UVM 迁移语义` |
| `NVIDIA GPU 工作提交模型:method / pushbuffer / GPFIFO / channel / semaphore` | `GPU 工作提交模型` |

Rules of thumb:

- Aim for **2–6 words**. Drop the trailing enumeration after `:` — put it in `<table_of_contents/>`.
- Don't repeat the parent's name in a child title (`UVM 工作原理 / UVM 迁移语义` is fine;
  `UVM 工作原理 / UVM 工作原理之迁移语义` is not).
- No emoji in the title text — the icon carries that job.

## 2. Icons: prefer Notion's built-in set, not emoji

Notion's own icon library is served as SVGs and can be set through the `icon` field as a URL:

```
https://www.notion.so/icons/{name}_{color}.svg
```

**Always verify the slug exists before using it** — a bad slug yields a broken icon:

```bash
curl -s -o /dev/null -w "%{http_code}" https://www.notion.so/icons/{name}_gray.svg
```

Colors (all confirmed valid): `gray` `lightgray` `brown` `orange` `yellow` `green`
`blue` `purple` `pink` `red`

Slugs confirmed valid (verified by HTTP 200): `code` `layers` `map` `book` `gear`
`server` `arrow-right` `refresh` `sync` `grid` `network` `move` `computer` `send`
`list` `rocket` `database` `compass` `clock` `activity` `flash` `target`

Slugs that do **not** exist (do not guess these): `cpu-chip` `bolt` `stack`
`microchip` `hard-drive` `memory` `switch` `transfer` `chip` `cpu` `zap` `swap`

**Use color to group a family of pages.** One hue per topic cluster makes the sidebar
readable at a glance:

```
map_blue      UVM 工作原理
  move_blue     UVM 迁移语义
  server_blue   UVM 显存分配与异步执行

compass_gray  NVIDIA GPU 基础知识
  database_gray  GPU 内存架构
  send_gray      GPU 工作提交模型
```

Fall back to emoji only when nothing in the built-in set fits, or the user asks for it.

## 3. Hierarchy and linking

- **Before creating a page, `notion-search` for a related existing page** and nest the new
  one under it (`parent: {type: "page_id", page_id: ...}`). Don't scatter orphan pages at
  the workspace root.
- Keep general/reusable material **out of** project-specific trees. Fundamentals that apply
  beyond one module belong in their own top-level hub, cross-linked — not buried as a
  subpage of a specific deep-dive.
- **To reparent an existing page, use `notion-move-pages`.** The Markdown spec claims
  `<page url="...">` moves an existing page under the current one — in practice the MCP
  API **silently rewrites it into a `<mention-page>`** and the page stays where it was.
  Verified the hard way; don't retry the `<page>` trick, it will keep looking like it
  worked while nothing moves.
- `<page url="...">Title</page>` in content is for **child page blocks that already belong
  to this page**. Removing such a tag **deletes** that child — never drop one casually.
- `<mention-page url="...">Title</mention-page>` is an inline **reference**. Use it for
  cross-links and for index/目录 lists. It never moves or deletes anything.
- After a `notion-move-pages`, re-fetch the parent: the move appends a real `<page>` block,
  which may now sit next to a stale `<mention-page>` you added earlier. Clean up the dupe.

### Navigation: no global home page

**Do not create a top-level "首页" / home / index page** that aggregates everything.
The user does not want one. Each hub page carries its own navigation instead, and
independent topic trees stay as siblings at the workspace root.

Every hub page (one with child pages) gets a **compact one-line jump row** at the very
top of the body — right after the baseline quote block, before `<table_of_contents/>`:

```
## 子页面快速跳转

<mention-page url="…">A</mention-page> · <mention-page url="…">B</mention-page> · <mention-page url="…">C</mention-page>

---
```

- **One line, separated by `·`.** Not a numbered list, not one-line descriptions per entry
  — those were explicitly rejected as too heavy.
- **Top of the page**, so it's visible on the first screen without scrolling.
- Yes, Notion also auto-renders child page cards at the *bottom*. That is not considered
  duplication worth fixing — the top row is for jumping, the bottom cards are Notion's.
- Notion MCP has **no delete-page tool**. If a page needs removing, say so and let the
  user trash it in the UI; don't leave orphans silently.
- When one page's content gets extracted into another, leave a `<mention-page>` pointer at
  the old spot so the two don't silently diverge.

## 4. Editing safely

| Situation | Command |
|---|---|
| Append a section | `insert_content` + `position: {type: "end"}` |
| Fix specific strings | `update_content` with `content_updates` |
| Title / icon only | `update_properties` (icon may ride along with **any** command) |
| Full rewrite | `replace_content` — **only if the page has no child pages** |

- `replace_content` **destroys child pages/databases** not referenced in the new content
  (it errors unless `allow_deleting_content: true`, but don't reach for that flag).
  For any page with children, use `update_content`.
- `update_content` fails if `old_str` doesn't match exactly or matches more than once.
  That failure is a *feature* — it means the page changed under you. **Fetch and re-read
  before retrying**, don't just loosen the match.
- **Notion rewrites what you wrote.** Even content you authored this session comes back
  different: `<page url>` becomes `<mention-page>`, and `<mention-page url="X">Title</...>`
  is sometimes stored self-closing as `<mention-page url="X"/>`. So an `old_str` copied
  from your own send buffer will fail unpredictably.
- **Never put mention/page markup in `old_str` if you can avoid it.** Anchor on plain
  prose or code lines instead. When you can't avoid it, `notion-fetch` the page first and
  copy the exact rendered form — don't guess which variant got stored.
- Title and icon can't go in the same call as content edits: `update_properties` is its
  own command. Two calls.

## 5. Notion-flavored Markdown gotchas

Read `notion://docs/enhanced-markdown-spec` (via `notion-fetch`) before the first write of
a session. Key traps:

- **Tables are XML**, not pipe tables:
  `<table header-row="true"><tr><td>…</td></tr></table>`. Cells hold rich text only —
  no headings, lists, or code blocks inside.
- **Indent with tabs**, not spaces, for children of callouts/toggles/list items.
- **Escape outside code blocks**: `\ * ~ \` $ [ ] < > { } | ^`. Inside code blocks, content
  is literal — never escape there.
- **Never put a raw newline inside inline code** — it breaks the span. Use `<br>`.
- Multi-line quotes need `<br>`, not repeated `>` lines (those render as separate quotes).
- `<empty-block/>` for a deliberate blank line; bare blank lines get stripped.
- Avoid nesting `**bold**` around `` `inline code` `` — it renders awkwardly. Pick one.
- Set a language on every code block (` ```c `). For ASCII diagrams use ` ```c ` or plain
  ` ``` ` — don't mislabel them as `javascript`.

## 6. Formatting technical notes

- Add `<table_of_contents/>` right after the intro for anything over ~3 sections.
- Open with a `>` quote block stating the **baseline** (repo, version, path) so
  `file:line` references stay interpretable later.
- **Verify every `file:line` reference against the actual source before writing it**, and
  re-verify when revising an old page. A page whose stated contract is "references are
  jumpable" is worthless if they drift.
- `<callout>` earns its place for: a correction of a common misconception, a key takeaway,
  or a warning. Roughly one per major section, max.
- Prefer real code excerpts with their original comments over paraphrase — the upstream
  comments are usually better evidence than anything restated.
- Comparison tables beat prose for "X vs Y" questions.
- When a claim was corrected later in the conversation, **fix the old page too**. Leaving a
  stale simplification in one page while a newer page contradicts it is worse than either
  alone.

## 7. Language

Match the language the user is writing in. For Chinese technical notes: keep identifiers,
type names, and constants in English (`uvm_va_block_t`, `TEMP_PINNED`), prose in Chinese.
Don't translate API or symbol names.
