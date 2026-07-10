# Disk Space & Performance

## Install Times (v1.6.1)

Pre-built binaries are used where available — most tools install in seconds, not minutes.

| Flag | Time | Notes |
|------|------|-------|
| `--osint-tools` | ~3 min | pip install + pre-built Go binaries |
| `--domain-tools` | ~13 sec | All pre-built binaries |
| `--recon-tools` | ~6 min | Pre-built + some cargo compile |
| `--cti-tools` | ~4 min | pip install + pre-built |
| `--utility-tools` | ~2 min | All pre-built binaries |
| `--web-tools` | ~5 min | pip install + apt |
| **Everything** | **~20-30 min** | vs 60+ min before v1.4.0 |

---

## Disk Space

| Component | Size | Notes |
|-----------|------|-------|
| Rust toolchain | ~800 MB | Only if Rust tools selected |
| Go runtime | ~120 MB | Only if not in system |
| Node.js | ~0 MB | Uses system Node; tarball fallback ~50 MB |
| Python tools (pip --user) | ~80 MB | No venv overhead |
| Go tools (pre-built) | ~100 MB | |
| Rust tools (pre-built) | ~30 MB | |
| Web tools | ~120 MB | Tor Browser + packages |
| **Total (typical)** | **~400-800 MB** | Depends on categories |

**Key savings vs older versions:**
- No Python virtualenv: saves ~420MB
- System Node instead of tarball: saves ~169MB
- Playwright Chromium download: ~300MB (was ~620MB before v1.6.0 when system Chrome was used)

---

## Optimization Tips

### Skip Rust If Disk is Limited

The Rust toolchain (~800MB) is only needed if cargo compile is triggered (i.e., a pre-built binary fails). If you're space-constrained, install only categories with reliable pre-built binaries:

```bash
bash install_security_tools.sh --osint-tools --domain-tools --cti-tools
```

### Clean Up After Install

```bash
# Remove pip download cache
pip cache purge

# Remove build artifacts
rm -rf ~/opt/src/

# Remove Go module cache (if not using go tools directly)
rm -rf ~/opt/gopath/pkg/
```

### Check What's Taking Space

```bash
du -sh ~/.local/bin/ ~/.local/lib/ ~/opt/ 2>/dev/null | sort -rh
```

---

## Session Archive Considerations

If you're using a container-per-session workflow where `~/` is archived between sessions:

| What to keep | What to purge before archiving |
|---|---|
| `~/.local/bin/` — tool binaries | `~/.local/share/rustup/` — Rust toolchain |
| `~/.local/lib/python3.13/` — Python packages | `~/.local/share/cargo/` — Cargo registry |
| `~/opt/tor-browser/` — Tor Browser | `~/opt/src/` — build artifacts |
| | `~/.cache/pip/` — pip download cache |

After purge, a full install compresses to approximately **275-285MB**.
