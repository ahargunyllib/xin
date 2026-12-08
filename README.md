# xin

My macOS config: nix-darwin + nix-homebrew + home-manager in one flake.

```bash
sudo darwin-rebuild switch --flake ~/xin#main   # apply (alias: dr)
nix fmt                                         # format
nix flake check                                 # lint (statix, deadnix) + format check
nix develop                                     # install the same checks as git commit hooks
```

Config lives in `modules/`: `darwin.nix` (system), `homebrew.nix` (apps), `home.nix` (dotfiles).

`claude-code` comes from [llm-agents.nix](https://github.com/numtide/llm-agents.nix), not nixpkgs, so it stays current.
A GitHub Action opens update PRs for `llm-agents` daily and for the other inputs weekly.
CI comments on each PR with the package versions it changes.

Homebrew cleanup is `zap`: removing a cask deletes the app and its data on the next rebuild.
