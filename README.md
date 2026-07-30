# CC-Skill

个人 Claude Code skill 集合,打包成 plugin。目前覆盖 Notion 写作约定和 nvim 快捷键记录。

装上之后，Claude 往 Notion 写东西时会自动遵守这里定义的约定：标题怎么起、图标用什么、页面怎么挂、哪个编辑命令是安全的、Notion Markdown 有哪些坑。

---

## 新机快速安装

新机器上装齐这套只要两条命令,见下面「安装」。skill 全在这个仓库里,`git clone` 也能直接看。

---

## 架构：为什么是 plugin 而不是"父 skill"

Claude Code **没有**"父 skill / 子 skill"的层级机制 —— skill 是扁平的，每个就是一个 `SKILL.md`。

真正能当"总容器"的是 **plugin**：一个 plugin 可以打包任意多个 skill。所以这个仓库的结构是：

```
cc-skill                        ← plugin（"总的"）
└── skills/
    ├── notion-pages/           ← sub skill
    │   └── SKILL.md
    └── nvim-cheatsheet/        ← sub skill
        └── SKILL.md
```

以后要加新 skill（不限于 Notion —— 比如 `nvim-cheatsheet` 就跟 Notion 无关），在 `skills/` 下新建目录即可，自动成为这个 plugin 的 sub skill。

### 为什么不把 Notion 官方那 4 个 skill 也复制进来

官方 plugin（`makenotion/claude-code-notion-plugin`）提供 `notion-knowledge-capture`、`notion-research-documentation`、`notion-meeting-intelligence`、`notion-spec-to-implementation` 四个流程类 skill，外加 Notion MCP server 连接。

**不复制，而是并存 + 声明优先级**，理由：

1. 复制过来就要自己跟上游同步更新
2. 两份同名 skill 会双重触发，给出矛盾指令
3. 它们和本 plugin 是**互补**关系，不是替代关系 —— 见下面的分工表

---

## 安装

### 1. 装本 plugin

```
/plugin marketplace add ZhenyuZhang-sys/CC-Skill
/plugin install cc-skill@cc-skill-marketplace
/reload-plugins
```

### 2. 装 Notion 官方 plugin

提供 Notion MCP server 连接（**必需**，没有它 Claude 连不上 Notion）和四个流程类 skill：

```
/plugin marketplace add makenotion/claude-code-notion-plugin
/plugin install notion-workspace-plugin@notion-plugin-marketplace
/reload-plugins
```

首次使用时 Notion MCP 会走一次 OAuth 授权，按提示在浏览器里点同意即可。

### 3. 清理重复副本

如果之前手动往 `~/.claude/skills/` 放过同名 skill，装完 plugin 后要删掉，否则会双重触发：

```bash
rm -rf ~/.claude/skills/notion-pages ~/.claude/skills/nvim-cheatsheet
```

### 4. 验证

```
/plugin
```

应该能看到 `cc-skill` 和 `notion-workspace-plugin` 都是 enabled。

---

## 优先级

`notion-pages` 声明了**最高优先级**，和官方 plugin 的 skill 分工如下：

| 本 plugin 说了算（不可协商） | 官方 plugin 说了算（本 plugin 没覆盖的） |
|---|---|
| 页面标题 —— 短，不要冒号 + 枚举 | 内容类型模板（决策记录 / FAQ / how-to / 复盘） |
| 图标 —— Notion 内置 SVG URL，不用 emoji | 跨页研究与综合 |
| 页面位置、重新挂载、交叉链接的写法 | 会议 pre-read / agenda 结构 |
| 用哪个 update 命令才安全 | spec → 任务拆解与进度跟踪 |
| Notion-flavored Markdown 语法 | hub 链接、可发现性流程 |
| 写 `file:line` 前必须核对源码 | 判断什么内容值得记录 |

三条规则：

1. **冲突时本 plugin 赢** —— 即使官方 skill 的示例是另一种写法
2. **本 plugin 没说的，用官方 skill**
3. **先满足本 plugin 的约束，再跑官方 skill 的流程**

举例：官方 `knowledge-capture` 说"新页面要从 hub 页链进去，别变成孤儿页" —— 照做，但**链接形式**按本 plugin 第 3 节（引用用 `<mention-page>`，重新挂载用 `notion-move-pages`），**标题和图标**按第 1、2 节。

---

## 已有 sub skill

| Skill | 覆盖内容 |
|---|---|
| `notion-pages` | 标题、图标、层级与链接、安全编辑、Notion Markdown 陷阱、技术笔记格式、中英文混排 |
| `nvim-cheatsheet` | LazyVim 快捷键从本机安装查证作答，**按类别**累积到 Notion「Nvim 速查表」，每条拆开讲字母含义帮助记忆 |

---

## 更新

改完 `skills/*/SKILL.md` 之后：

```bash
cd ~/CC-Skill
git add -A
git commit -m "更新说明"
git push
```

使用方拉取更新：

```
/plugin marketplace update notionskill
/reload-plugins
```

---

## 本地开发

不想每次都走 GitHub 的话，可以直接把本地目录加成 marketplace：

```
/plugin marketplace add ~/CC-Skill
```

改完 `SKILL.md` 后 `/reload-plugins` 即可生效。

---

## License

MIT
