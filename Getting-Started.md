# Getting Started

## Prerequisites

- Ubuntu 20.04+ (or compatible Linux distribution)
- Python 3.8+ (usually pre-installed)
- `git` and `curl`
- ~800MB free disk space (varies by categories installed)
- Internet connection

No sudo access required — everything installs to user space.

---

## Installation

### Option 1: One-Command Bootstrap (Recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/salesengr/tilix-tools-installer/main/installer.sh -o installer.sh
bash installer.sh
```

This sets up the XDG environment, reloads your shell, and launches the interactive menu.

### Option 2: Clone and Run

```bash
git clone https://github.com/salesengr/tilix-tools-installer.git
cd tilix-tools-installer
bash installer.sh
```

### Option 3: Step-by-Step

```bash
# 1. Setup environment (first time only)
bash xdg_setup.sh
source ~/.bashrc

# 2. Launch interactive menu
bash install_security_tools.sh

# OR install a specific category
bash install_security_tools.sh --osint-tools
```

---

## First Run

After installation, reload your shell:

```bash
source ~/.bashrc
```

Verify tools are installed:

```bash
sherlock --help
gobuster --version
nuclei --version
```

---

## Interactive Menu

The interactive menu organizes tools by use-case:

```
[1-6]   Build Tools & Runtimes
[7-18]  Passive OSINT
[19-21] Domain & Subdomain Enumeration
[22-25] Active Recon & Scanning
[26-30] Cyber Threat Intelligence
[31]    Security Testing
[32-37] Utilities
[38-42] Web Tools
[43-49] Bulk Install
```

Enter tool numbers (comma-separated) or use bulk options to install entire categories.

---

## Next Steps

- [[Tool Categories]] — Browse all available tools
- [[CLI Reference]] — Automate with command-line flags
- [[Web Tools]] — Browser automation setup
- [[Troubleshooting]] — If something doesn't work
