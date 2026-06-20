# Lua CFX — Zed extension

Zed language extension providing syntax highlighting for **CfxLua** (FiveM/RedM Lua),
the main addition being **compound assignment operators** (`+=`, `-=`, `*=`, `/=`,
`//=`, `%=`, `^=`, `&=`, `|=`, `<<=`, `>>=`) which the stock `tree-sitter-lua` grammar
does not parse.

It only ships the **grammar + queries** (the coloring layer). Language intelligence
(completion, hover, the `new` hint on `__call` tables, diagnostics) is left to the
**emmylua** language server, which attaches to the `Lua` language declared here.

## How it works

Three independent layers:

| Layer | Provided by | Config |
|---|---|---|
| Syntax coloring (incl. `+=`) | this extension's forked tree-sitter grammar | — |
| Intelligence + `new` hint | emmylua language server | `.emmyrc.json` |
| (alt.) intelligence | lua-language-server | `.luarc.json` |

The grammar is a fork of [`tree-sitter-grammars/tree-sitter-lua`](https://github.com/tree-sitter-grammars/tree-sitter-lua)
patched on branch `cfxlua-compound-operators`:
[JustGodWork/tree-sitter-lua](https://github.com/JustGodWork/tree-sitter-lua).
It is renamed to `lua_cfx` internally (parser + external scanner symbols) so Zed can
compile it alongside the stock grammar.

## Install (dev extension)

1. Zed → `Ctrl+Shift+P` → `install dev extension` → select this folder.
2. Make sure the `emmylua` extension is installed (provides the language server).
3. In Zed `settings.json`, route `.lua` to this language and its server:

   ```json
   "file_types": { "Lua": ["lua", "lua.txt"] },
   "languages": { "Lua": { "language_servers": ["emmylua"] } }
   ```

## Updating the grammar

```sh
# in the tree-sitter-lua fork
edit grammar.js
npx tree-sitter generate
git commit -am "..." && git push
# then bump `rev` in extension.toml to the new commit, and reinstall the dev extension
```
