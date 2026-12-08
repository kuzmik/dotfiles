# Dotfiles

My dotfiles, version... oh hell, I don't even know... 4 or 5, I'd guess.

This repo supports macOS (darwin) and Linux (Debian, with Arch support coming as soon as I can be bothered to create a VM).

Much of this is highly opinionated and tailored to my personal preferences, but feel free to crib whatever you want. I would NOT just blindly use this repo without first looking at:
  - the scripts in `.chezmoiscripts`
  - `.chezmoiremove`, which deletes certain things out of `$HOME`

## One-liner setup

```bash
# uses main branch
sh -c "$(curl -fsLS https://get.chezmoi.io)" -- init --apply kuzmik
```

That will prompt you for a few things (full name, email, computer name, work mode), and then lay down files as needed per your OS and work preferences.

What it needs before it'll work:

- A 1Password account. The age key that decrypts the encrypted files gets pulled from `op://personal/chezmoi age key/private key` in the prepare script; without this, a lot of things will fail
- `sudo` access; macOS uses it for the TouchID / PAM tweak, Debian uses it for apt

## Layout

| Path | What |
| --- | --- |
| `.chezmoidata/packages.yml` | One package manifest for every platform (brew, apt, pacman, aur), filtered by tags |
| `.chezmoiscripts/{darwin,debian,arch}/` | Per-family bootstrap and package install. Only the current family's directory runs |
| `.chezmoiscripts/linux/` | Linux-wide scripts shared by debian and arch (cleanup) |
| `.chezmoiexternal.toml.tmpl` | Upstream binaries with no usable package on linux (sheldon, atuin on debian) |
| `.chezmoitemplates/` | Shared partials: `packages` (manifest filter), `age-key-bootstrap.sh` |
| `misc/` | Helper scripts and stashed configs (irssi, Raycast export), deliberately not laid down |
| `~/.config/zsh/rc.d/` | Modular zsh config, sourced in numeric order |

### Axes

Three independent axes, set once in `.chezmoi.yaml.tmpl` (re-run `chezmoi init` after changing the template):

- `.family`: `darwin`, `debian` (Ubuntu and anything else with `ID_LIKE=debian`) or `arch`. Unsupported distros fail at init.
- `.workMode`: prompted once.
- `.devTools`: prompted once.

Branch on these, never on `.chezmoi.os` or the raw distro ID. Whole files go in `.chezmoiignore`, per-family scripts go in `.chezmoiscripts/<family>/`, and packages go in `packages.yml`. Inline `{{ if }}` blocks are for differences inside a file.

To see how a profile renders without a machine for it:

```sh
chezmoi ignored --progress=false --override-data '{"family":"debian","workMode":true,"devTools":true}'
chezmoi execute-template --override-data '{"family":"arch"}' < .chezmoiscripts/arch/run_onchange_after_01-install-packages.sh.tmpl
```

## Packages

Every package manager reads `.chezmoidata/packages.yml`. An entry is a name, optionally renamed or disabled per manager, restricted with `only`, and tagged `dev` (needs `devTools`) or `work` (needs `workMode`). The schema is documented at the top of the file and the filter is `.chezmoitemplates/packages`. Adding a cross-platform tool is one line.

Install scripts template the rendered list into themselves, so any change to the list, or to `devTools`/`workMode`, re-fires their `run_onchange_`.

### macOS

Formulae come from the manifest. The Brewfile at `~/.config/homebrew/Brewfile` keeps what doesn't fit it (taps, casks, `mas` apps) and is installed via `brew bundle install`. Note `brew bundle` only ever adds; run `brew bundle cleanup --file=~/.config/homebrew/Brewfile` by hand to prune anything no longer listed.

### Debian / Ubuntu

`apt install` of the `apt` names. 1Password's apt repo and extrepo (for mise) are set up by the prepare script. Sheldon and atuin are fetched from their GitHub releases by `.chezmoiexternal.toml.tmpl`.

### Arch

`pacman -S` of the `pacman` names, then `aur` entries through paru/yay (the script fails loudly if neither exists). Untested, I don't have an arch machine handy.

## Work mode

`workMode` gets prompted once at init and gates a decent amount of code in both directions.

Only laid down **in** work mode:
- gcloud and Kubernetes configs
- work-only brews and Mac App Store apps
- a couple of Raycast scripts
- the custom npm/npq zsh config.

Only laid down **outside** work mode:
- the `op` config
- my personal SSH config
- the casks that Jamf already manages on the work laptop (1Password).

See `.chezmoiignore` and the Brewfile for what flips.
