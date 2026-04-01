# CLI Reference

## Basic Usage

```bash
bash install_security_tools.sh [OPTIONS] [TOOLS...]
```

---

## Install by Category

```bash
bash install_security_tools.sh --osint-tools       # Passive OSINT (12 tools)
bash install_security_tools.sh --domain-tools      # Domain & Subdomain Enum (3 tools)
bash install_security_tools.sh --recon-tools       # Active Recon & Scanning (4 tools)
bash install_security_tools.sh --cti-tools         # Cyber Threat Intelligence (5 tools)
bash install_security_tools.sh --utility-tools     # Utilities (6 tools)
bash install_security_tools.sh --web-tools         # Web Tools (4 tools)
bash install_security_tools.sh all                 # Install everything
```

---

## Install Individual Tools

```bash
bash install_security_tools.sh sherlock
bash install_security_tools.sh gobuster nuclei rustscan
bash install_security_tools.sh seleniumbase tor_browser
```

---

## Dry Run (Preview Only)

```bash
bash install_security_tools.sh --dry-run sherlock
bash install_security_tools.sh --dry-run --osint-tools
bash install_security_tools.sh --dry-run all
```

---

## Deprecated Flags (Still Work)

These runtime-based flags still work but print a deprecation notice:

| Old Flag | Replacement |
|----------|-------------|
| `--python-tools` | `--osint-tools` or `--cti-tools` |
| `--go-tools` | `--osint-tools`, `--domain-tools`, or `--recon-tools` |
| `--node-tools` | `--cti-tools` |
| `--rust-tools` | `--recon-tools` or `--utility-tools` |

---

## Interactive Menu

```bash
bash install_security_tools.sh
```

Launches the full interactive menu. Use comma-separated numbers to install multiple tools:

```
Enter selection (comma-separated): 7,8,9,42
```

---

## Logs

All installations are logged to `~/.local/state/install_tools/`:

```bash
# View installation history
tail -n 50 ~/.local/state/install_tools/installation_history.log

# View a specific tool's install log
ls ~/.local/state/install_tools/logs/
cat ~/.local/state/install_tools/logs/sherlock-*.log
```
