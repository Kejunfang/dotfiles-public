# Hill's dotfiles

Development tools and setup notes for macOS on Apple Silicon.

## Before installation

This setup expects:

- An Apple Silicon Mac running macOS.
- An administrator account, because macOS may request a password or permission.
- An internet connection.
- Apple's Command Line Tools.
- [Homebrew](https://brew.sh/).
- This repository cloned to the Mac.

Install the Command Line Tools first:

```bash
xcode-select --install
```

Then install Homebrew with the command shown on the official
[Homebrew website](https://brew.sh/). Homebrew must be available before running
`setup.sh` because the script uses it to install everything in `Brewfile`.

## One-command setup

From this repository, run:

```bash
./setup.sh
```

The script:

1. Installs or updates the tools and applications declared in `Brewfile`.
2. Installs the Visual Studio Code extensions in `vscode-extensions.txt`.
3. Initializes Conda for Zsh.
4. Creates or updates the `dev` Conda environment from `environment.yml`.
5. Installs the Playwright browsers used by the Python environment.

It can be run again. The Conda update does not prune packages that exist only
on the current machine.

After it finishes, restart the terminal and activate the environment:

```bash
conda activate dev
```

## What gets installed

`Brewfile` is the source of truth for this list.

### Command-line tools

- Search: ripgrep.
- Development: Git, GitHub CLI, Node.js, OpenJDK, pipx.
- Media, archives, and documents: FFmpeg, p7zip, Pandoc.
- Downloads: wget.

### Applications

- Editor: Visual Studio Code.
- Browser compatibility: Google Chrome.
- AI tools: Claude Code, Codex.
- Productivity: LibreOffice.
- Utilities: Karabiner-Elements.
- Communication: Discord.
- Python environment manager: Miniconda.

The VS Code application and the extensions listed in `vscode-extensions.txt` are
installed automatically. Application login, settings, shortcuts, macOS
permissions, and cloud synchronization are not configured automatically.

### Java

OpenJDK is installed automatically. Confirm that macOS can find it:

```bash
java -version
/usr/libexec/java_home
```

If `/usr/libexec/java_home` cannot find the Homebrew JDK, register it once:

```bash
sudo ln -sfn "$(brew --prefix openjdk)/libexec/openjdk.jdk" \
  /Library/Java/JavaVirtualMachines/openjdk.jdk
```

## Manual setup

### Git identity

Git is installed automatically, but the user identity is personal and remains
manual:

```bash
git config --global user.name "your name"
git config --global user.email "your email"
git config --global --list
```

To remove an incorrect value:

```bash
git config --global --unset-all user.name
git config --global --unset-all user.email
```

### Browsers

- Use Safari as the main browser.
- Use Chrome when a required browser extension is unavailable in Safari.
- Sign in and configure Chrome synchronization manually.

### Karabiner-Elements

Karabiner-Elements is installed automatically, but macOS permissions and key
mappings must be enabled manually:

1. Map Caps Lock to Left Control.
2. Open [Karabiner complex modifications](https://ke-complex-modifications.pqrs.org/).
3. Enable the Vim-style Escape mapping.
4. Enable the Vi-style arrow mapping for `fn + h/j/k/l`.

## Conda

Miniconda is installed automatically through Homebrew. On this Apple Silicon
Mac, Conda is located under `/opt/homebrew/Caskroom/miniconda/base`.

`setup.sh` runs `conda init zsh` and creates or updates the environment declared
in `environment.yml`. The current `dev` environment uses Python 3.12 and includes
data science, notebook, formatting, computer vision, and browser automation
packages. It also downloads the Chromium, Firefox, and WebKit browser binaries
required by Playwright.

Do not install project dependencies into `base`. Homebrew can treat its managed
Miniconda base directory as read-only, and separate environments are easier to
reproduce or remove.

### Daily commands

```bash
conda activate dev         # enter the environment
conda deactivate           # leave the environment
conda list                 # show installed packages
conda env list             # show all environments
conda update --all         # update the active environment
conda env remove -n dev    # delete the dev environment
```

To stop Conda from activating `base` when a terminal opens:

```bash
conda config --set auto_activate_base false
```

After intentionally adding a direct dependency, update `environment.yml`. A
portable list of explicitly requested Conda packages can be inspected with:

```bash
conda env export -n dev --from-history
```

Do not replace `environment.yml` blindly with a full export. Full exports contain
platform-specific transitive dependencies and can contain a local `prefix` path.
Packages installed with pip are not included by `--from-history`, so keep those
under the `pip:` section manually.

## Reference videos

1. [Git tutorial](https://www.youtube.com/watch?v=FKXRiAiQFiY&list=LL)
2. [Git concepts](https://www.youtube.com/watch?v=bWUUHBVg-7E)
