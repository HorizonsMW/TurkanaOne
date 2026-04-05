# TurkanaOne
Public reporsitory

> **Junior Growth Marketing Specialist** — Technical Setup Documentation  
> *Demonstrating problem-solving, AI tool integration, and immutable Linux workflow*

---

## 🎯 Task Overview

Complete the 100Hires technical assessment:
- ✅ Install Cursor IDE (`https://cursor.com/`)
- ✅ Add **Claude Code** extension (Extensions → search "Claude Code")
- ✅ Add **Codex** extension (Extensions → search "Codex")
- ✅ Create public GitHub repo & document the process

---

## 🛠️ Tools Installed

| Tool | Purpose | Installation Method |
|------|---------|-------------------|
| **Cursor IDE** | AI-powered code editor | Ubuntu `.deb` via Distrobox container → exported to host |
| **Claude Code** | Anthropic AI coding assistant | Cursor Extensions marketplace |
| **Codex** | OpenAI AI coding assistant | Cursor Extensions marketplace |
| **Distrobox** | Container-host integration | Fedora Silverblue |
| **Git** | Version control & GitHub sync | Fedora Silverblue |

---

## 🧭 Environment Context

```bash
# Host System
Type: Immutable Fedora-based Linux
Kernel: 6.17.7
Desktop: GNOME 49.1 on Wayland
```

**Key Constraint**: Fedora Silverblue uses an immutable root filesystem. Traditional package installation (`dnf`, `rpm`) requires `rpm-ostree layering`, which:
- Modifies the base OS image
- Requires reboot after installation
- Is reserved for critical system-level dependencies

→ *Goal: Install user-space developer tools without compromising immutability.*

---

## 🤖 AI-Assisted Decision Process

Used AI tools (Claude, Codex, web search) to evaluate installation strategies for Cursor IDE:

### Research Query
```
"Install Cursor IDE on immutable OS - best practices"
```

### Options Evaluated (AI-Summarized)

| Method | Pros | Cons | Verdict |
|--------|------|------|---------|
| **Flatpak** | Sandboxed, auto-updates, Wayland-ready | ❌ Cursor doesn't publish Flatpak | Not available |
| **AppImage** | Portable, no install needed | ⚠️ Desktop integration issues on Wayland; manual PATH/icon setup | Avoided |
| **RPM via rpm-ostree** | Native integration | ❌ Requires layering + reboot; violates "user-space app" principle | Overkill |
| **Distrobox + .deb** ✅ | Isolated deps, easy export, no host modification, reversible | Slight setup complexity | **SELECTED** |

→ *Decision: Containerized .deb installation via Distrobox offers best balance of functionality, safety, and alignment with immutable OS principles.*

---

## 📋 Step-by-Step Execution

### 1️⃣ Create Ubuntu Container with Distrobox
```bash
# Create container with Ubuntu 24.04 base
distrobox create --name cursor-env --image ubuntu:24.04

# Enter the container environment
distrobox enter cursor-env
```

### 2️⃣ Install Cursor IDE Inside Container
```bash
# Inside container shell
wget https://api2.cursor.sh/updates/download/golden/linux-x64-deb/cursor/3.0
sudo apt update
sudo apt install ./cursor*.deb -y
```

### 3️⃣ Export Cursor to Host System
```bash
# Still inside container - export app to host
distrobox-export --app cursor

# Exit container
exit
```
✅ This generates:
- Host-executable `cursor` command
- `.desktop` file for application menu integration
- Proper icon & MIME type registration

### 4️⃣ Launch & Authenticate Cursor
```bash
# Launch on host system
cursor

# In Cursor UI:
# 1. Sign in with GitHub account
# 2. Open Extensions panel (Ctrl+Shift+X)
# 3. Search & install: "Claude Code"
# 4. Search & install: "Codex"
# 5. Verify both extensions appear in "Installed" tab
```

### 5️⃣ GitHub Repository Setup
```bash
# On GitHub web UI:
# 1. Create new public repo: "TurkanaOne"
# 2. Initialize with README/.gitignore 

# On local machine:
mkdir -p ~/projects && cd ~/projects
git clone git@github.com:HorizonsMW/TurkanaOne.git
cd TurkanaOne
```

### 6️⃣ Create & Commit README Documentation
```bash
# Update README.md (this file) in repo root
# Then commit and push:

git add README.md
git commit -m "docs: add technical setup documentation for 100Hires task

- Document Cursor IDE installation via Distrobox on Silverblue
- Include AI-assisted evaluation of installation methods
- Add troubleshooting table and replication steps
- Reference immutable OS best practices"

git push origin main
```

### 7️⃣ Verify Remote Sync
```bash
# Confirm files pushed successfully
git status          # Should show "nothing to commit"
git log -1          # Verify latest commit hash
# Visit https://github.com/<YOU>/TurkanaOne to confirm README renders correctly
```

---

## ⚠️ Issues Encountered & Solutions

| Issue | Root Cause | AI-Assisted Solution |
|-------|-----------|---------------------|
| **No native Cursor package for Silverblue** | Cursor only distributes `.deb`, `.rpm`, AppImage | AI suggested Distrobox as bridge between mutable container & immutable host |
| **AppImage Wayland compatibility** | Potential clipboard, scaling, or notification issues | AI confirmed reports of integration gaps; recommended avoiding for production workflow |
| **Exporting GUI apps from container** | Needed host-accessible launcher with desktop integration | Claude provided exact `distrobox-export --app` syntax + explained `.desktop` file generation |
| **Extension installation requires auth** | Cursor extensions need signed-in session | Codex generated reminder checklist: "Sign in → Extensions → Search → Install → Reload" |
| **SSH clone permissions** | Initial `git clone` failed due to missing SSH key | AI guided through `ssh-keygen -t ed25519` + GitHub SSH key registration workflow |

---


> ✨ **Task Completed**: All requirements fulfilled on immutable Linux using containerization, AI-assisted decision-making, and Git version control. 