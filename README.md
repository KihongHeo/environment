# Setup

```bash
git clone git@github.com:KihongHeo/environment.git
cd environment
./setup.sh
```

## Terminal

**iTerm2**
- Color Scheme: [Argonaut](https://github.com/mbadolato/iTerm2-Color-Schemes)
- Font: [Hack Nerd Font](https://www.nerdfonts.com/)

### tmux and Korean input

Ctrl+A–Z also work with the macOS two-set Korean input source, including
Ctrl+C and the Ctrl+A tmux prefix. Extended key reporting is enabled only
when an application requests it.

Apply changes to a running tmux server with `tmux source-file ~/.tmux.conf`.

## Shell

- [Oh My Zsh](https://ohmyz.sh)
- [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting)
- [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)

## Neovim

Launch Neovim once to install plugins with Neovim's built-in package manager.

### Harper

Harper is enabled by default. Press `\h` in Normal mode or run `:HarperToggle`
to turn checking off or on for all buffers. Turning it off stops Harper and
removes its diagnostics while preserving diagnostics from other tools.

Harper stores words added to the user dictionary in
`~/Dropbox/harper/harper-dict.txt`. The dictionary is synced through Dropbox
and is not tracked in this repository.

### Formatters (NeoFormat)

| Language | Tool |
|----------|------|
| Python | [yapf](https://github.com/google/yapf) |
| OCaml | [ocamlformat](https://github.com/ocaml-ppx/ocamlformat) |
| Shell | [shfmt](https://github.com/mvdan/sh) |
| C/C++ | [clang-format](https://clang.llvm.org/docs/ClangFormat.html) |
| JS/JSON | [js-beautify](https://github.com/beautify-web/js-beautify) |
| LaTeX | [latexindent](https://github.com/cmhughes/latexindent.pl) |

### LSP (Coc)

```bash
# Requires node >= 17 (use nvm)
:CocInstall coc-json coc-pyright coc-clangd
```

### Tree-sitter

```bash
# Install tree-sitter CLI first: https://github.com/tree-sitter/tree-sitter/blob/master/crates/cli/README.md
:TSInstall python javascript json cpp ocaml bash latex llvm
```
