# Face Privacy Toolkit / Kit de Privacidad Facial

[Español](README.md) · [English](README_EN.md) · [Bable/Asturianu](README_AST.md) · [Guía ES](GUIA_DIDACTICA.md) · [Guía EN](GUIA_DIDACTICA_EN.md) · [Guía AST](GUIA_DIDACTICA_AST.md)

> Documentation available in Spanish, English and Asturian (bable).

## Description

A small, privacy-focused Python toolkit for working with portrait images you own. It helps you inspect/remove metadata, redact faces/regions, compare local images by visual similarity, and generate manual reverse-image search links. It also includes a local web interface.

## Main files

- `face_privacy.py`
- `scripts/build_deb.sh`
- `scripts/build_zip.sh`
- `web_app.py`


## Requirements

- Git and a Bash terminal (Linux, macOS or WSL).
- Python 3 or PowerShell depending on the script.
- Execute permission: `chmod +x *.sh`.

## Installation

```bash
git clone https://github.com/BENDER35/face-privacy-toolk.git
cd face-privacy-toolk
chmod +x *.sh scripts/*.sh 2>/dev/null || true
```

## Usage

```bash
git clone https://github.com/BENDER35/face-privacy-toolkit.git
cd face-privacy-toolkit
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install opencv-python-headless
```

Run `--help` to see the actual options.

## Automatic mirror

Bidirectional synchronization GitHub ↔ GitLab using GitHub Actions and GitLab CI. Tokens are stored as secrets (`GITLAB_TOKEN` on GitHub, `GH_TOKEN` on GitLab).

- GitHub: `BENDER35/face-privacy-toolk`
- GitLab: `BENDER_5000/face-privacy-toolk`

To force a manual sync, run `scripts/mirror-to-gitlab.sh` or `scripts/mirror-to-github.sh`.

## License

See the `LICENSE` file in the repository.

## Windows usage

- **WSL2 (recommended):** run `wsl --install`, open Ubuntu and use the `.sh` scripts as on Linux.
- **Native PowerShell:** the mirror scripts have `.ps1` versions in `scripts/`:

```powershell
$env:GITLAB_TOKEN = "your-gitlab-token"
.\scripts\mirror-to-gitlab.ps1
$env:GH_TOKEN = "your-github-token"
.\scripts\mirror-to-github.ps1
```

- If the main script is Bash-only, run it from WSL or Git Bash.


## Android usage

- **Termux (recommended):** install Termux from F-Droid, run `pkg update && pkg install git openssh`, then clone the repository with `git clone <url>`.
- **Termux mirror scripts:** available in `scripts/` with the `.termux.sh` suffix:

```bash
export GITLAB_TOKEN="your-gitlab-token"
./scripts/mirror-to-gitlab.termux.sh
export GH_TOKEN="your-github-token"
./scripts/mirror-to-github.termux.sh
```

- The original `.sh` scripts also work in Termux. If a tool needs a desktop environment, use `proot-distro install ubuntu`.


## Windows (.NET) version

The mirror is also implemented in C#/.NET 10 under `dotnet/MirrorNet`:

```powershell
cd dotnet\MirrorNet
dotnet publish -c Release -r win-x64 --self-contained false
$env:GITLAB_TOKEN = "your-gitlab-token"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=gitlab
$env:GH_TOKEN = "your-github-token"
.\bin\Release\net10.0\win-x64\publish\MirrorNet.exe --to=github
```

Target repositories are preconfigured in `mirror.json`; you can also pass `--repo=owner/name.git`.
