# Headless Linux Dotfiles (`chezmoi` + `mise`)

Reproducible, zero-GUI developer environment for **Fedora / Ubuntu / Debian** managed with [chezmoi](https://www.chezmoi.io/) and [mise](https://mise.jdx.dev/). No secrets or personal identity are committed to this repo.

## Stack

- **System base (`dnf`/`apt`)**: `zsh`, `git`, `curl`, `tar`, `unzip`, `xz`, rootless `podman`
- **User-space services**: `rex` server (`--user` + `loginctl enable-linger`), `mise`
- **CLI & runtimes (`~/.config/mise/config.toml`)**: `starship`, `fzf`, `zoxide`, `bat`, `ripgrep`, `fd`, `eza`, `jq`, `btop`, `gh`, `lazygit`, `opencode`, `uv`, `go`, `vite-plus` (`github:voidzero-dev/vite-plus`)
- **Shell**: `zsh` + `zinit` (4 plugins: `zsh-completions`, `fzf-tab`, `zsh-autosuggestions`, `zsh-syntax-highlighting`) + `starship` (`no-nerd-font` preset) + `cd` replaced by `zoxide`

## First-Time Publish to GitHub

Unzip this directory, initialize Git, and push to a public repository named `dotfiles`:

```bash
cd dotfiles
git init -b main
git add .
git commit -m "feat: initial chezmoi + mise headless linux dotfiles"
git remote add origin git@github.com:<your-github-username>/dotfiles.git
git push -u origin main
```

## One-Command Bootstrap on a Fresh Linux Machine

```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply <your-github-username>
```

During `chezmoi init`, you will be prompted interactively for:
1. Git commit name
2. Git commit email (e.g. your GitHub `noreply` email)
3. Whether to enable SSH commit signing (`~/.ssh/id_ed25519`)
4. Whether to run `gh auth login` right after installation

All answers are saved **locally only** in `~/.config/chezmoi/chezmoi.toml` and never written into the Git repo.

## Daily Workflow

```bash
# Edit a managed config (e.g. add a new tool to mise)
chezmoi edit ~/.config/mise/config.toml

# Preview changes before applying
chezmoi diff

# Apply changes (editing mise/config.toml automatically triggers `mise install`)
chezmoi apply

# Push your dotfile changes back to GitHub
chezmoi cd && git add -A && git commit -m "chore: update tools" && git push

# Upgrade all mise-managed CLI tools
mise up
```

## Manual GitHub SSH Setup (if skipped during init)

```bash
gh auth login -p ssh
gh ssh-key add ~/.ssh/id_ed25519.pub --type signing --title "$(hostname)-signing"
```
