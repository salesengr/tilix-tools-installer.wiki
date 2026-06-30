# Security Tools Installer — Wiki

Welcome to the **tilix-tools-installer** wiki. This project provides a comprehensive, user-space installation system for OSINT/CTI/PenTest security tools — no sudo required.

**Current Version:** v1.6.0 | **Release Date:** June 17, 2026

---

## 📚 Documentation

| Page | Description |
|------|-------------|
| [[Getting Started]] | Quick install and first run |
| [[Tool Categories]] | All 38 tools organized by use-case |
| [[CLI Reference]] | Command-line flags and options |
| [[Web Tools]] | Chrome, SeleniumBase, Playwright, Yandex Browser, Tor Browser, qTox, SpiderFoot, browser-harness |
| [[Usage Examples]] | Practical examples for every tool category |
| [[Extending the Installer]] | How to add new tools |
| [[Troubleshooting]] | Common issues and fixes |
| [[Disk Space & Performance]] | Sizes, install times, optimization |

---

## ⚡ Quick Install

```bash
git clone https://github.com/salesengr/tilix-tools-installer.git
cd tilix-tools-installer
bash installer.sh
```

Or install a specific category directly:

```bash
bash install_security_tools.sh --osint-tools
bash install_security_tools.sh --web-tools
```

---

## 🗂 Tool Categories

| Category | Tools | Flag |
|----------|-------|------|
| Passive OSINT | 13 tools | `--osint-tools` |
| Domain & Subdomain Enum | 3 tools | `--domain-tools` |
| Active Recon & Scanning | 4 tools | `--recon-tools` |
| Cyber Threat Intelligence | 5 tools | `--cti-tools` |
| Security Testing | 1 tool | — |
| Utilities | 6 tools | `--utility-tools` |
| Web Tools | 6 tools | `--web-tools` |

---

## 📄 Versioned Documentation

For technical details versioned with each release, see the [`docs/` folder](https://github.com/salesengr/tilix-tools-installer/tree/main/docs):

- [Extending the Script](https://github.com/salesengr/tilix-tools-installer/blob/main/docs/EXTENDING_THE_SCRIPT.md)
- [Tool Installation Summary](https://github.com/salesengr/tilix-tools-installer/blob/main/docs/tool_installation_summary.md)
- [XDG Setup Guide](https://github.com/salesengr/tilix-tools-installer/blob/main/docs/xdg_setup.md)
- [Node Security Audit](https://github.com/salesengr/tilix-tools-installer/blob/main/docs/security/node-audit.md)

---

> **Note:** This wiki provides discovery and quick-reference. All technical documentation is versioned with the code in `docs/` and updated with each release.
