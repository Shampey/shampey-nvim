# AGENTS.md

Guidance for AI agents working on this Neovim config.

## What this is
Personal Neovim config (Lua), bootstrapped with `lazy.nvim`. Started from kickstart.nvim but is now custom. Leader key is `<Space>` for both mapleader and maplocalleader.

## Layout
- `init.lua` — entrypoint; sets leaders, requires `config.*` modules.
- `lua/config/` — `options.lua`, `keymaps.lua`, `autocmds.lua`, `lazy.lua`, `theme.lua`.
- `lua/plugins/` — one file per concern (`lsp`, `completion`, `treesitter`, `ui`, `git`, `search`, `editing`, `formatting`, `java`, `themes`). Auto-imported via `{ import = 'plugins' }`.
- `ftplugin/` — filetype-specific settings (e.g. `java.lua`).

## Conventions
- Style enforced by `.stylua.toml`: 2-space indent, single quotes, no call parens (`require 'x'`), 160 column width.
- Plugins: prefer `opts` over `config` when possible; add LuaLS annotations (`---@module`, `---@type`) as seen in existing files.
- Keymaps: always include `desc`. Use `<leader>` groups (`<leader>s` search, `<leader>t` toggle, `<leader>h` git hunk, `gr` LSP).
- Format on save via `conform.nvim` (stylua for Lua; disabled for `c`/`cpp`).
- LSP managed with `mason` + `nvim-lspconfig`; servers are added to the `servers` table in `lua/plugins/lsp.lua`.
- Colorscheme applied in `lua/config/theme.lua` (`catppuccin-macchiato`); lualine themed there too.

## Editing rules
- No comments unless asked.
- Keep changes minimal and idiomatic to the surrounding file.
- To add a plugin, create/edit the relevant file in `lua/plugins/`; lockfile is `lazy-lock.json` (do not hand-edit).
- After Lua edits, run `stylua .` if available to match formatting.
