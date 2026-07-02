# Reza's Neovim Config

My personal [Neovim](https://neovim.io) setup, built on top of
[**LazyVim**](https://www.lazyvim.org). LazyVim is a "distribution": plain
Neovim plus a curated bundle of plugins and keybindings, already wired up.

- **AI:** Claude Code + GitHub Copilot
- **Languages:** TypeScript, Python, Go, Rust, Docker, Terraform, Ansible,
  SQL, Tailwind, TOML, Markdown, Git
- **TypeScript stack:** `vtsls` language server + ESLint + Prettier
- **UI:** `tokyonight` theme, `noice.nvim` (floating command line), `which-key`
  (the popup menu that appears when you press a prefix key)

---

## 1. Prerequisites

Install these **before** cloning. Commands are for macOS with
[Homebrew](https://brew.sh).

```bash
# Core
brew install neovim git node

# Search + git UI used by LazyVim
brew install ripgrep fd lazygit

# A Nerd Font (needed or icons show as boxes/?)
brew install --cask font-jetbrains-mono-nerd-font
```

Then set your terminal font to **"JetBrainsMono Nerd Font"** (Warp / iTerm /
kitty / etc.), otherwise all the icons render as broken squares.

Optional but recommended:

```bash
brew install gh   # GitHub CLI
```

**Claude Code CLI** (for the `<Space>a` AI keys) is installed separately from
[claude.com/claude-code](https://claude.com/claude-code). You need a Claude
Pro or Max plan.

> LSP servers, formatters, and linters (Prettier, ESLint, vtsls, etc.)
> install **automatically** on first launch via Mason. You do not install
> those by hand.

---

## 2. Install on a new machine

Back up any existing config, then clone:

```bash
# Back up an existing config if you have one
mv ~/.config/nvim ~/.config/nvim.bak 2>/dev/null

# Clone this repo into place
git clone git@github.com:RezaBG/nvim.git ~/.config/nvim

# Launch. Plugins install themselves on first start.
nvim
```

On first launch, wait for all plugins to download and build (watch the `:Lazy`
window). Then restart nvim once.

---

## 3. First-run setup

| Step | What to do |
|------|------------|
| Copilot login (free tier) | Run `:Copilot auth`, follow the GitHub device-code prompt |
| Claude | Already works if the `claude` CLI is logged in. Toggle with `<Space>ac` |
| Verify tools | Run `:checkhealth` and `:Mason` to confirm servers installed |

---

## 4. Keybindings cheat sheet

**Leader key is `<Space>`.** Press `<Space>` and pause: a menu
(`which-key`) shows every next option. This is the fastest way to learn.

### Prefix groups (press Space, then the letter)

| Keys | Group | Examples |
|------|-------|----------|
| `<Space>f` | **f**ind | `ff` find files, `fr` recent files |
| `<Space>s` | **s**earch | `sg` grep text, `sw` word under cursor |
| `<Space>g` | **g**it | `gg` lazygit, `gb` blame |
| `<Space>w` | **w**indow | `ws` split, `wv` vsplit, `wd` close |
| `<Space>b` | **b**uffer | `bd` close buffer, `bb` last buffer |
| `<Space>c` | **c**ode | `cr` rename, `ca` code action, `cf` format |
| `<Space>x` | diagnostics | `xx` list errors/warnings |
| `<Space>e` | **e**xplorer | file tree sidebar toggle |
| `<Space>a` | **a**i | Claude + Copilot (see below) |
| `<Space>q` | **q**uit | `qq` quit all |

### AI keys

| Keys | Action |
|------|--------|
| `<Space>ac` | Toggle Claude |
| `<Space>af` | Focus Claude window |
| `<Space>aC` | Continue last Claude session |
| `<Space>ar` | Resume a Claude session |
| `<Space>as` | (visual mode) Send selection to Claude |
| `<Space>aa` | Accept Claude diff |
| `<Space>ad` | Deny Claude diff |
| `<M-]>` / `<M-[>` | Next / previous Copilot inline suggestion |

Copilot shows grey ghost-text as you type. Accept it with `<Tab>`.

### Essential Vim basics (if you are new)

| Key | Action |
|-----|--------|
| `i` | insert mode (start typing) |
| `<Esc>` | back to normal mode |
| `:w` | save |
| `:q` | quit |
| `:wq` | save and quit |
| `dd` | delete a line |
| `u` | undo, `<Ctrl-r>` redo |
| `/text` | search for "text" |

---

## 5. What is enabled (Extras)

Managed via the `:LazyExtras` command. Currently on:

- **AI:** `claudecode`, `copilot`
- **Languages:** ansible, docker, git, go, markdown, python, rust, sql,
  tailwind, terraform, toml, typescript (+ `vtsls`)
- **Lint/format:** eslint, prettier
- **Editing:** yanky (yank history), dial (increment/decrement),
  inc-rename, mini-hipatterns
- **Other:** test core, dot (dotfiles), util

To add or remove any of these later: open nvim, run `:LazyExtras`, toggle with
`x`. It rewrites `lazyvim.json` for you. Commit the change.

---

## 6. Structure

```
~/.config/nvim/
  init.lua              # entry point -> loads config.lazy
  lua/config/
    lazy.lua            # bootstraps lazy.nvim + LazyVim
    options.lua         # your Vim options (currently defaults)
    keymaps.lua         # your custom keymaps (currently defaults)
    autocmds.lua        # your autocommands (currently defaults)
  lua/plugins/          # drop a .lua file here to add/override any plugin
  lazyvim.json          # enabled Extras (managed by :LazyExtras)
  lazy-lock.json        # pinned plugin versions (commit this!)
```

---

## 7. Updating

```
:Lazy sync      # update all plugins, then commit the new lazy-lock.json
:LazyHealth     # check everything is OK
```

After updating, run this to save the pinned versions:

```bash
cd ~/.config/nvim
git add lazy-lock.json && git commit -m "chore: update plugins"
```

---

## 8. Troubleshooting

- **Icons look like boxes / question marks:** terminal font is not a Nerd
  Font. Fix the font (see Prerequisites).
- **Command line appears floating at the top:** that is `noice.nvim`, on
  purpose. It is cosmetic.
- **Slow first launch:** normal, plugins are downloading. Only happens once.
- **Copilot not suggesting:** run `:Copilot auth` and `:Copilot status`.
