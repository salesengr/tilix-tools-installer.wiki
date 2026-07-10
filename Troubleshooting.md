# Troubleshooting

## Tools Not Found After Installation

```bash
# Reload your shell environment
source ~/.bashrc

# Or open a new terminal session
```

All tools install to `~/.local/bin/`. Verify it's on your PATH:

```bash
echo $PATH | grep ".local/bin"

# If missing, add to ~/.bashrc:
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

## Go Tools Not on PATH (`vt`, `assetfinder`, etc.)

Go tools are compiled to `~/opt/gopath/bin/` and symlinked to `~/.local/bin/`. If the symlink is missing:

```bash
ls ~/opt/gopath/bin/vt          # check if binary exists
ls ~/.local/bin/vt              # check if symlink exists

# Create symlink manually if needed
ln -sf ~/opt/gopath/bin/vt ~/.local/bin/vt
```

---

## Python Import Errors (`pkg_resources`, etc.)

Some Python tools require setuptools. The installer patches wrappers automatically, but if you hit issues:

```bash
pip install --user --upgrade setuptools

# Reinstall the tool
bash install_security_tools.sh shodan
```

---

## `sd` or `doggo` GLIBC Errors

`sd` uses a musl static build to avoid GLIBC requirements. If you see GLIBC errors, reinstall:

```bash
bash install_security_tools.sh sd
```

`doggo` (the modern DNS client that replaced the archived `dog`) also ships a musl static build, installed pre-built by default. If the pre-built download is unavailable it falls back to a cargo compile — if that fallback fails, check gcc is installed:

```bash
which gcc || sudo apt-get install -y gcc
bash install_security_tools.sh doggo
```

---

## Playwright Can't Find Chrome

Playwright is configured to use system Chrome at `/usr/bin/google-chrome`. Always pass `executable_path`:

```python
browser = p.chromium.launch(
    headless=True,
    executable_path='/usr/bin/google-chrome'
)
```

---

## Shodan CLI Fails on Import

Fixed in v1.4.0 via a `pkg_resources` shim. If you have an older install:

```bash
bash install_security_tools.sh shodan  # reinstall with shim
```

---

## Installation Log Review

```bash
# Recent history
tail -n 50 ~/.local/state/install_tools/installation_history.log

# Specific tool log
ls ~/.local/state/install_tools/logs/ | grep sherlock
cat ~/.local/state/install_tools/logs/sherlock-*.log
```

---

## Verify All Tool Paths

```bash
# Check what's installed
bash install_security_tools.sh T   # Show Installed Tools from menu

# Or check individually
which sherlock gobuster rg vt sbase playwright
ls ~/.local/bin/ | sort
```

---

## Re-run XDG Setup

If your environment variables are wrong:

```bash
bash xdg_setup.sh
source ~/.bashrc
```
