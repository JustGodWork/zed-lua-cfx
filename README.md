# Lua CFX — Zed extension

Zed language extension providing syntax highlighting for **CfxLua** (FiveM/RedM Lua).
The main addition over the stock `tree-sitter-lua` grammar is **compound assignment
operators** (`+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `^=`, `&=`, `|=`, `<<=`, `>>=`),
which the standard grammar does not parse (it produces an error node, breaking the
coloring of the line).

## Scope: coloring only, language-server agnostic

This extension ships **only the grammar + queries** — i.e. the syntax-coloring layer.
It deliberately does **not** bundle or require any language server. Language
intelligence (completion, hover, diagnostics) comes from whatever Lua LSP you
configure in your Zed `settings.json`. It works the same with either:

| Layer | Provided by | Config file |
|---|---|---|
| Syntax coloring (incl. `+=`) | **this extension** (forked grammar) | — |
| Intelligence | **lua-language-server** *or* **emmylua** | `.luarc.json` / `.emmyrc.json` |

For the language server to also *understand* the compound operators (no false
errors), declare them in its config (`runtime.nonstandardSymbol` — present in both
LuaLS's `.luarc.json` and EmmyLua's `.emmyrc.json`).

> Bonus, EmmyLua-only: EmmyLua adds a `new` inlay hint before tables with a `__call`
> metamethod (`hint.metaCallHint`). LuaLS does not have this. It's the one reason you
> might prefer EmmyLua — but it is unrelated to this extension.

## The grammar fork

Fork of [`tree-sitter-grammars/tree-sitter-lua`](https://github.com/tree-sitter-grammars/tree-sitter-lua),
patched on branch `cfxlua-compound-operators`:
[JustGodWork/tree-sitter-lua](https://github.com/JustGodWork/tree-sitter-lua).
It is renamed to `lua_cfx` internally (parser + external scanner symbols) so Zed can
compile it alongside the stock grammar without a symbol clash.

## Install (dev extension)

1. Zed → `Ctrl+Shift+P` → `install dev extension` → select this folder.
2. Configure your preferred Lua language server in `settings.json`, e.g.:

   ```json
   "file_types": { "Lua": ["lua", "lua.txt"] },
   "languages": { "Lua": { "language_servers": ["emmylua"] } }
   ```

   Swap `"emmylua"` for `"lua-language-server"` to use LuaLS instead — the grammar
   (coloring) is unchanged either way.

## Updating the grammar

```sh
# in the tree-sitter-lua fork
edit grammar.js
npx tree-sitter generate
git commit -am "..." && git push
# then bump `rev` in extension.toml to the new commit, and reinstall the dev extension
```
