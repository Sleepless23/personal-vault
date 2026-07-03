# Windows Setup Reference

---

## System Checks

| Item | Notes | Where |
|---|---|---|
| Windows Update fully current | Repeat until no updates left | Settings > Windows Update |
| BIOS/UEFI up to date | Prevents boot, NVMe, and driver issues | Motherboard/laptop manufacturer site |
| SSD mode correct (NVMe/AHCI) | Prevents BCD/boot corruption | BIOS settings |
| Windows activated | Removes watermark, unlocks personalization | Settings > System > Activation |
| System Restore enabled on C: | Needed for restore points to work | Search "Create a restore point" |

---

## Core System Settings

| Setting | Where | Why |
|---|---|---|
| Show file extensions | File Explorer > View > Show | Avoids disguised file types |
| Show hidden files | File Explorer > View > Show | Needed for config editing |
| Power plan | Settings > System > Power | Balanced or High Performance |
| Startup apps trimmed | Task Manager > Startup Apps | Faster boot |
| Dark mode | Settings > Personalization > Colors | Preference |

---

## Package Manager

Windows ships with **winget** on modern builds. Fastest way to install most tools below.

```powershell
winget install --id <package-id>
```

Look up IDs: https://winget.run

---

## Essential Apps

| App | Purpose | Link |
|---|---|---|
| Google Chrome or Brave | Browser | https://www.google.com/chrome/ |
| 7-Zip | Archive extraction | https://www.7-zip.org/ |
| VLC Media Player | Media playback | https://www.videolan.org/vlc/ |
| Everything (voidtools) | Instant file search | https://www.voidtools.com/ |
| PowerToys | Window snapping, renaming, color picker | https://learn.microsoft.com/en-us/windows/powertoys/ |
| Notepad++ | Lightweight text/code editor | https://notepad-plus-plus.org/ |
| Discord | Communication | https://discord.com/ |
| Spotify | Music | https://www.spotify.com/ |

---

## Developer Setup

Main stack: Python/Django, HTMX, JavaScript basics.

| Tool | Purpose | Link |
|---|---|---|
| Git | Version control | https://git-scm.com/downloads |
| GitHub CLI | Manage GitHub from terminal | https://cli.github.com/ |
| VS Code | Primary code editor | https://code.visualstudio.com/ |
| Python (latest stable) | Backend language | https://www.python.org/downloads/ |
| Node.js (LTS) | JS runtime, npm | https://nodejs.org/ |
| Windows Terminal | Better terminal than default cmd | https://aka.ms/terminal |
| Postman or Insomnia | API testing | https://www.postman.com/ |
| DB Browser for SQLite | Inspect SQLite DBs used in Django dev | https://sqlitebrowser.org/ |
| Docker Desktop | Containerized dev environments | https://www.docker.com/products/docker-desktop/ |

### Python

```powershell
python -m pip install --upgrade pip
pip install virtualenv
```

Per-project virtual environment: `python -m venv venv`, activate with `venv\Scripts\activate`, keep a `requirements.txt`.

### VS Code Extensions

| Extension | Purpose |
|---|---|
| Python (Microsoft) | Language support |
| Pylance | Type checking/intellisense |
| Django | Template and syntax support |
| GitLens | Git history inline |
| Prettier | Formatting for JS/HTML/CSS |
| Live Server | Quick static preview |
| indent-rainbow | Visual indent clarity |

---

## Browser

| Item | Notes | Link |
|---|---|---|
| Account sync | Bookmarks, passwords, extensions | - |
| uBlock Origin | Ad/tracker blocking | https://ublockorigin.com/ |
| Bitwarden | Password manager | https://bitwarden.com/ |
| Default search engine | Preference | - |

---

## Cloud, Backup, GitHub

| Item | Notes |
|---|---|
| Cloud storage (Google Drive / OneDrive) | Document backup |
| GitHub account + SSH key | Required for pushing to repos |
| Portfolio repos cloned | AssessAI, Commodo, etc. |
| File History or backup tool | Protects against drive failure |

### SSH key for GitHub

```powershell
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Add public key here: https://github.com/settings/keys

---

## Security

| Item | Notes | Where |
|---|---|---|
| Windows Defender real-time protection | Should be on by default | Settings > Privacy & Security > Windows Security |
| BitLocker | Encrypts drive if hardware supports it | Same as above |
| Strong sign-in (password/Windows Hello) | Settings > Accounts > Sign-in options |
| Firewall active | Verify it's on | Windows Security |

---

## Optional Tools

| App | Purpose | Link |
|---|---|---|
| Figma | UI design work | https://www.figma.com/ |
| OBS Studio | Screen recording | https://obsproject.com/ |
| ShareX | Screenshots and quick edits | https://getsharex.com/ |
| Obsidian | Notes and documentation | https://obsidian.md/ |
| TreeSize Free | Disk space analysis | https://www.jam-software.com/treesize_free |

---

*Keep this versioned in a personal notes or dotfiles repo so it stays current across machines.*
