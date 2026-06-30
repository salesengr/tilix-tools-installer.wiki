# Extending the Installer

Adding a new tool takes about 5 minutes. The installer is data-driven — define the tool once, and the rest of the system picks it up automatically.

For full technical detail see the [versioned docs](https://github.com/salesengr/tilix-tools-installer/blob/main/docs/EXTENDING_THE_SCRIPT.md).

---

## Quick Checklist

1. **`lib/data/tool-definitions.sh`** — Add metadata
2. **`lib/core/verification.sh`** — Add `is_installed()` check
3. **`lib/installers/tools.sh`** — Add `install_<tool>()` function
4. **`lib/ui/orchestration.sh`** — Register in dispatcher
5. **`lib/ui/menu.sh`** — Add menu entry and bulk option
6. **Test** — `bash install_security_tools.sh --dry-run <tool>` then real install

---

## Step 1: Define the Tool

In `lib/data/tool-definitions.sh`, inside `define_tools()`:

```bash
TOOL_INFO[mytool]="MyTool|Brief description|Category"
TOOL_SIZES[mytool]="15MB"
TOOL_DEPENDENCIES[mytool]=""
TOOL_INSTALL_LOCATION[mytool]="$HOME/.local/bin/mytool"
```

Add to the appropriate use-case array:

```bash
UTILITY_TOOLS=("ripgrep" "fd" "bat" "sd" "doggo" "aria2" "mytool")
```

---

## Step 2: Verification Check

In `lib/core/verification.sh`, inside `is_installed()`:

```bash
mytool)
    [ -f "$HOME/.local/bin/mytool" ] && return 0 ;;
```

---

## Step 3: Installer Function

**Prefer pre-built binaries** — use the appropriate helper:

```bash
# Go tool with pre-built binary
install_mytool() {
    _install_go_with_fallback "mytool" \
        "owner/repo" \
        "linux_amd64\\.tar\\.gz" \
        "mytool" "tar.gz" \
        "github.com/owner/repo/cmd/mytool"
}

# Python tool (pip --user)
install_mytool() { install_python_tool "mytool" "mytool-pip-package"; }

# Rust tool with pre-built
install_mytool() {
    _install_rust_with_fallback "mytool" \
        "owner/repo" \
        "x86_64-unknown-linux-musl\\.tar\\.gz" \
        "mytool" "tar.gz" \
        "mytool-crate"
}
```

---

## Step 4: Register in Dispatcher

In `lib/ui/orchestration.sh`, inside `install_tool()`:

```bash
mytool) install_mytool ;;
```

---

## Step 5: Add to Menu

In `lib/ui/menu.sh`:

```bash
# In show_menu():
echo "  [38] mytool"

# In process_menu_selection():
38) install_tool "mytool" ;;
```

---

## GUI Tool Launchers (nohup pattern)

If your tool opens a GUI window or starts a web server rather than running as a CLI, create a detached launcher so it doesn't keep the terminal attached.

**GUI window tools** (browsers, desktop apps):
```bash
cat > "$HOME/.local/bin/mytool" << 'WRAPPER'
#!/usr/bin/env bash
# mytool launcher — runs detached from terminal
nohup /path/to/mytool-binary "$@" &>/dev/null &
disown
WRAPPER
chmod +x "$HOME/.local/bin/mytool"
```

**Web server tools** (local HTTP UI — print URL and chrome command before detaching):
```bash
cat > "$HOME/.local/bin/mytool" << 'WRAPPER'
#!/usr/bin/env bash
MYTOOL_HOST="${MYTOOL_HOST:-127.0.0.1}"
MYTOOL_PORT="${MYTOOL_PORT:-8080}"

echo ""
echo "Starting mytool web UI..."
echo "  URL : http://${MYTOOL_HOST}:${MYTOOL_PORT}"
echo ""
echo "  Open in Chrome:"
echo "  chrome http://${MYTOOL_HOST}:${MYTOOL_PORT}"
echo ""

nohup /path/to/mytool-binary --listen "${MYTOOL_HOST}:${MYTOOL_PORT}" "$@" &>/dev/null &
MYTOOL_PID=$!
disown

echo "mytool started (PID ${MYTOOL_PID})"
echo "To stop: kill ${MYTOOL_PID}  or  pkill -f mytool-binary"
echo ""
WRAPPER
chmod +x "$HOME/.local/bin/mytool"
```

Set `TOOL_INSTALL_LOCATION` to the wrapper path (`$HOME/.local/bin/mytool`) and point `is_installed()` at the wrapper so verification reflects the full setup.

For full details see [versioned docs — GUI Tool Launchers](https://github.com/salesengr/tilix-tools-installer/blob/main/docs/EXTENDING_THE_SCRIPT.md#gui-tool-launchers-nohup-pattern).

---

## Testing

```bash
# Dry run first
bash install_security_tools.sh --dry-run mytool

# Real install
bash install_security_tools.sh mytool

# Smoke test
~/.local/bin/mytool --version
```
