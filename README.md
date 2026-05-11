# Warp + Zsh + Dual Git Identity Setup (macOS)

A clean, fast, and minimal development shell setup for:

- Warp Terminal
- Zsh (no Oh My Zsh)
- Git (Work + Personal identities)
- SSH key separation
- Node.js + .NET workflows
- High-performance CLI tooling

---

# Goals

This setup prioritizes:

- Fast shell startup (<150ms)
- Minimal configuration overhead
- Automatic Git identity switching
- Separate SSH keys for Work & Personal
- Modern CLI tooling (fzf, zoxide, bat, eza)
- Maintainability over framework dependency

---

# 1. Directory Structure

Create this structure:

```text
~
├── .zshrc
├── .gitconfig
├── .gitconfig-personal
├── .gitconfig-work
├── .ssh/
├── personal/
└── work/
```

---

# 2. Install Required Tools

Install everything via Homebrew:

```bash
brew install \
  git \
  eza \
  bat \
  fzf \
  zoxide \
  fd \
  ripgrep \
  jq \
  lazygit \
  delta \
  fnm
```

Optional tools:

```bash
brew install docker
brew install --cask dotnet-sdk
```

---

# 3. Setup SSH Keys

## Personal Key

```bash
ssh-keygen -t ed25519 -C "denisbiwott@gmail.com"
# Save as: ~/.ssh/id_ed25519_personal
```

## Work Key

```bash
ssh-keygen -t ed25519 -C "work-email@company.com"
# Save as: ~/.ssh/id_ed25519_work
```

---

# 4. Configure SSH

Create or edit:

```bash
~/.ssh/config
```

Add:

```ssh
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    AddKeysToAgent yes
    UseKeychain yes

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    AddKeysToAgent yes
    UseKeychain yes
```

---

# 5. Git Global Configuration

Create:

```bash
~/.gitconfig
```

```gitconfig
[core]
    editor = code --wait
	pager = delta

[init]
    defaultBranch = main

[pull]
    rebase = false

[push]
    autoSetupRemote = true


[includeIf "gitdir:~/personal/"]
    path = ~/.gitconfig-personal


[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work
```

> ⚠️ Ensure .gitconfig is in the home directory

---

# 6. Personal Git Identity

Create:

```bash
~/.gitconfig-personal
```

```gitconfig
[user]
    name = Denis Biwott
    email = denisbiwott@gmail.com

[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_personal
```

---

# 7. Work Git Identity

Create:

```bash
~/.gitconfig-work
```

```gitconfig
[user]
    name = Dennis Biwott
    email = dennis.biwott@work-company.com

[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_work
```

> ⚠️ Ensure correct name and email

---

# 8. FINAL `.zshrc`

Create:

```bash
~/.zshrc
```

```zsh
# ==============================================================================
# PATH CONFIGURATION
# ==============================================================================

typeset -U path PATH

path=(
  /opt/homebrew/bin
  /opt/homebrew/sbin
  $HOME/.local/bin
  $HOME/bin
  $path
)

export PATH

echo "Know Thyself • Surety brings Ruin • Nothing in Excess"
ZSH_THEME="robbyrussell"


# ==============================================================================
# ZSH COMPLETIONS
# ==============================================================================

autoload -Uz compinit && compinit


# ==============================================================================
# HISTORY (shared + deduplicated)
# ==============================================================================

HISTFILE=~/.zsh_history
HISTSIZE=100000
SAVEHIST=100000

setopt APPEND_HISTORY
setopt SHARE_HISTORY
setopt HIST_IGNORE_DUPS
setopt HIST_IGNORE_ALL_DUPS
setopt HIST_REDUCE_BLANKS
setopt INC_APPEND_HISTORY
setopt HIST_VERIFY


# ==============================================================================
# SMART DIRECTORY NAVIGATION
# ==============================================================================

eval "$(zoxide init zsh)"


# ==============================================================================
# FUZZY FINDER (FZF)
# ==============================================================================

export FZF_DEFAULT_COMMAND='fd --type f --hidden --follow --exclude .git'


# ==============================================================================
# NODE VERSION MANAGEMENT (fnm)
# ==============================================================================

eval "$(fnm env --use-on-cd)"


# ==============================================================================
# .NET SETTINGS
# ==============================================================================

export DOTNET_CLI_TELEMETRY_OPTOUT=1
export DOTNET_NOLOGO=1


# ==============================================================================
# DEFAULT EDITOR
# ==============================================================================

export EDITOR="code --wait"


# ==============================================================================
# MODERN CLI ALIASES
# ==============================================================================

# Navigation
alias ..='cd ..'
alias ...='cd ../..'
alias c='clear'
alias reload='source ~/.zshrc'

# Modern replacements
alias ls='eza --icons'
alias ll='eza -lah --icons --git'
alias la='eza -a --icons'
alias lt='eza --tree --level=2 --icons'

alias cat='bat'

# Git shortcuts
alias g='git'
alias gs='git status'
alias ga='git add'
alias gaa='git add .'
alias gc='git commit -m'
alias gp='git push'
alias gpl='git pull'
alias gd='git diff'
alias gl='git log --oneline --graph --decorate'
alias gco='git checkout'
alias gb='git branch'
alias lg='lazygit'

# Smart cd shortcuts (Help to navigate personal & work directories faster)
cd() {
  if [[ "$1" == "w" ]]; then
    builtin cd ~/work
  elif [[ "$1" == "p" ]]; then
    builtin cd ~/personal
  else
    builtin cd "$@"
  fi
}

# Docker shortcuts
alias d='docker'
alias dc='docker compose'
alias dps='docker ps'
alias dex='docker exec -it'


# ==============================================================================
# HELPER FUNCTIONS
# ==============================================================================

mkcd() {
  mkdir -p "$1" && cd "$1"
}

port() {
  lsof -i :"$1"
}

killport() {
  lsof -ti :"$1" | xargs kill -9
}

frepo() {
  find ~/work ~/personal -type d -name ".git" 2>/dev/null | sed 's/\/.git//' | fzf
}


# ==============================================================================
# GIT PERFORMANCE
# ==============================================================================

git config --global core.pager delta
```

---

# 9. Setup Steps Summary

## Step 1 — Install tools

Run Homebrew install commands above

## Step 2 — Create SSH keys

Personal + Work keys

## Step 3 — Configure SSH

Add `~/.ssh/config`

## Step 4 — Setup Git configs

- `.gitconfig`
- `.gitconfig-personal`
- `.gitconfig-work`

## Step 5 — Create `.zshrc`

Paste full config above

## Step 6 — Reload shell

```bash
source ~/.zshrc
```

---

# 10. Verification

## Check Git identity

Inside a repo:

```bash
git config user.name
git config user.email
```

## Check SSH routing

```bash
ssh -T git@github-personal
ssh -T git@github-work
```

## Check config source

```bash
git config --show-origin --list
```

---
