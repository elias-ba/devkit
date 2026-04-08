# devkit

Set up your entire dev environment with one command.

```bash
brew install devkit
devkit
```

Answer a few questions, wait 2 minutes, done. Beautiful terminal, configured editor, all your runtimes — ready to code.

## Why

Every developer has been through this:

1. Get a new machine
2. Spend half a day installing tools, configuring the shell, setting up VS Code
3. Forget something, debug PATH issues for an hour
4. Swear you'll automate it next time
5. Never do

Dotfiles repos help, but they're personal and monolithic. You can't easily reuse someone else's terminal setup without taking their entire config. And they break constantly because nobody tests them.

**devkit** is different:

- **Interactive** — answer 2-3 questions instead of reading a README
- **Composable** — pick stacks independently (Elixir setup + someone else's terminal theme)
- **Shareable** — export your config as a YAML file, send it to a teammate
- **Tested** — configs are validated before they touch your system

## How it works

### First run (interactive)

```
$ devkit

  What do you build with?

  ◉ Elixir / Phoenix
  ◉ React / TypeScript
  ○ Python / ML
  ○ Go
  ○ Rust

  Pick your style:

  ❯ Catppuccin Mocha
    Tokyo Night
    Rosé Pine

  Setting up your environment...

  ✔ Homebrew                          0.2s
  ✔ CLI tools (eza, bat, fzf, ...)    3.1s
  ✔ Shell (zsh + starship)            1.4s
  ✔ Monaspace Neon font               0.8s
  ✔ asdf + Elixir 1.18.3              42s
  ✔ VS Code extensions (14/14)        8.2s

  ✔ Done in 2m 34s
```

### Share with a teammate

```bash
# Export your config
devkit export > my-setup.yaml

# Teammate applies it
devkit setup < my-setup.yaml
```

### The config file

Human-readable, version-controllable:

```yaml
name: Elias's Phoenix/React Setup

stacks:
  - elixir: 1.18.3-otp-27
  - nodejs: 22.12.0
  - python: 3.13.3

shell:
  prompt: starship
  theme: catppuccin-mocha
  tools: [eza, bat, fzf, zoxide, delta, fd, lazygit]

editor:
  app: vscode
  theme: Catppuccin Mocha
  font: Monaspace Neon
  extensions: [elixir-ls, eslint, prettier, gitlens]

git:
  diff-tool: delta
  side-by-side: true
```

### Other commands

```bash
devkit update          # Update all tools and runtimes
devkit diff            # See what changed from defaults
devkit doctor          # Diagnose issues with your setup
devkit explore         # Browse community configs
```

## Built-in stacks

devkit ships with curated, tested stacks so it works out of the box:

| Stack | What's included |
|---|---|
| **Elixir / Phoenix** | asdf + Erlang/Elixir, ElixirLS, Phoenix extension, HEEx support |
| **React / TypeScript** | Node via asdf, ESLint, Prettier, Error Lens, Vitest |
| **Python / ML** | Python via asdf, venv, Pylance, Jupyter, Black |
| **Go** | Go via asdf, gopls, Delve debugger |
| **Rust** | rustup, rust-analyzer, cargo |
| **Ruby / Rails** | Ruby via asdf, Solargraph, Rubocop |

Each stack includes the runtime, VS Code extensions, language-specific settings, and format-on-save configuration.

## Design principles

1. **Works on the first try.** If it fails, it's a bug, not a missing prerequisite.
2. **No lock-in.** Everything devkit does uses standard tools (Homebrew, asdf, VS Code). Uninstall devkit and your setup still works.
3. **Opinionated defaults, full escape hatches.** Ships with strong defaults but every setting is overridable in the YAML config.
4. **Safe.** Never overwrites without backing up. Never touches SSH keys, credentials, or existing project configs.

## Roadmap

- [x] Concept and spec
- [ ] CLI scaffolding (Rust + ratatui)
- [ ] Interactive first-run flow
- [ ] Stack modules (Elixir, React, Python)
- [ ] Shell setup (zsh + starship + modern CLI tools)
- [ ] Editor setup (VS Code themes, extensions, settings)
- [ ] Export/import (YAML configs)
- [ ] `devkit doctor` diagnostics
- [ ] `devkit update` for keeping tools current
- [ ] `devkit explore` community configs
- [ ] Linux support

## Tech stack

- **Rust** — fast, single binary, no runtime dependencies
- **ratatui** — terminal UI (the interactive prompts and progress bars)
- **serde + serde_yaml** — config parsing
- **tokio** — async for parallel installs

## Contributing

This project is in early development. If you're interested, star the repo and watch for updates. Issues and ideas are welcome.

## License

MIT
