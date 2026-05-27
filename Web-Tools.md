# Web Tools

Install all web tools at once:

```bash
bash install_security_tools.sh --web-tools
```

The Tilix image ships **Google Chrome** at `/usr/bin/google-chrome`. All web tools use it directly — no separate browser download needed.

Check your version:
```bash
google-chrome --version
```

---

## Launching Chrome

The `chrome` wrapper launches Chrome detached from the terminal — the shell prompt returns immediately and Chrome runs as an independent process.

```bash
# Launch Chrome detached (requires VNC/display)
chrome

# Open a specific URL
chrome https://example.com
```

For headless use (automation, no display required), use the system binary directly:

```bash
# Headless screenshot
google-chrome --headless --no-sandbox --screenshot=/tmp/screenshot.png https://example.com

# Headless DOM dump
google-chrome --headless --no-sandbox --disable-dev-shm-usage --dump-dom https://example.com

# With persistent session
google-chrome --headless --no-sandbox --user-data-dir=/tmp/chrome-session https://example.com
```

**Launchers:** `~/.local/bin/chrome` (detached) | `/usr/bin/google-chrome` (direct, for automation)

---

## SeleniumBase

Browser automation with UC/CDP modes for bypassing bot-detection and CAPTCHAs. Works with system Chrome.

```bash
# Standard mode (fastest, detectable)
python3 -c "
from seleniumbase import Driver
driver = Driver(browser='chrome', headless=True)
driver.get('https://example.com')
print(driver.title)
driver.quit()
"

# UC Mode — bypasses most bot detection
python3 -c "
from seleniumbase import Driver
driver = Driver(uc=True)
driver.uc_open_with_reconnect('https://target.com', reconnect_time=3)
print(driver.get_current_url())
driver.quit()
"

# CDP Mode — stealthiest, handles Cloudflare
python3 -c "
from seleniumbase import SB
with SB(uc=True, test=True, locale_code='en') as sb:
    sb.uc_open_with_reconnect('https://target.com', reconnect_time=4)
    sb.uc_gui_click_captcha()
    print(sb.get_page_source()[:500])
"

# CLI screenshot
sbase get https://example.com --headless -o screenshot.png
```

---

## Playwright

Cross-browser automation. Uses system Chrome via `executable_path` — no 620MB browser download.

> **For the news spider script:** Run `playwright install chromium` after installation to download the standalone Chromium binary used by `scripts/news_spider_playwright.py`. The basic examples below use `executable_path='/usr/bin/google-chrome'` (system Chrome, no download needed), but the news spider launches its own Chromium.

```bash
# Basic page fetch
python3 -c "
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    browser = p.chromium.launch(headless=True, executable_path='/usr/bin/google-chrome')
    page = browser.new_page()
    page.goto('https://example.com')
    print(page.title())
    browser.close()
"

# Stealth mode
python3 -c "
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    browser = p.chromium.launch(
        headless=True,
        executable_path='/usr/bin/google-chrome',
        args=['--disable-blink-features=AutomationControlled']
    )
    ctx = browser.new_context(user_agent='Mozilla/5.0 (Windows NT 10.0; Win64; x64)')
    page = ctx.new_page()
    page.goto('https://example.com')
    print(page.title())
    browser.close()
"

# Screenshot
python3 -c "
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    browser = p.chromium.launch(executable_path='/usr/bin/google-chrome')
    page = browser.new_page()
    page.goto('https://example.com')
    page.screenshot(path='screenshot.png')
    browser.close()
"
```

---

## Yandex Browser

Chromium-based browser for Russian-language OSINT. **amd64 only.**

The `yandex-browser` wrapper launches detached from the terminal using `nohup` + `disown`.

```bash
# Launch detached (requires VNC/display)
yandex-browser

# Headless via Selenium
python3 -c "
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
opts = Options()
opts.binary_location = '/usr/bin/yandex-browser-beta'
opts.add_argument('--headless')
opts.add_argument('--no-sandbox')
opts.add_argument('--disable-dev-shm-usage')
driver = webdriver.Chrome(options=opts)
driver.get('https://yandex.ru/search/?text=osint')
print(driver.title)
driver.quit()
"
```

**Key OSINT endpoints:**
- `https://yandex.ru/search/` — Yandex Search
- `https://yandex.ru/images/` — Reverse image search
- `https://yandex.ru/maps/` — Yandex Maps

---

## Tor Browser

Anonymous browsing via the Tor network for dark web OSINT.

The `tor-browser` launcher launches detached using `nohup` + `disown`; checks that the binary is present and `DISPLAY` is set before launching.

```bash
# Launch detached (requires VNC/display)
tor-browser

# Use Tor as SOCKS5 proxy (Tor daemon must be running)
tor &
curl --socks5 localhost:9050 https://check.torproject.org/api/ip

# Python requests via Tor
python3 -c "
import requests
proxies = {'http': 'socks5h://localhost:9050', 'https': 'socks5h://localhost:9050'}
r = requests.get('https://check.torproject.org/api/ip', proxies=proxies)
print(r.json())
"

# Access .onion sites
curl --socks5 localhost:9050 http://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion
```

---

## SpiderFoot

Automated OSINT collection platform with a web-based UI. The `spiderfoot` launcher starts the web server detached from the terminal, prints the URL, and shows the `chrome` command to open it.

```bash
# Start SpiderFoot web UI (backgrounds automatically)
spiderfoot
# Output:
#   URL : http://127.0.0.1:5001
#   Open in Chrome:
#   chrome http://127.0.0.1:5001

# Custom port
SF_PORT=8080 spiderfoot

# Stop SpiderFoot
pkill -f sf.py
```

**Install location:** `~/opt/src/spiderfoot/`
**Launcher:** `~/.local/bin/spiderfoot`

> **Note:** Requires a display session (VNC) only if you open Chrome to the UI. The SpiderFoot server itself runs headless.

---

## qTox

Encrypted peer-to-peer chat client using the [Tox protocol](https://tox.chat). No central servers — all communication is end-to-end encrypted. Useful for secure comms during engagements.

Installed via AppImage extraction (FUSE-free, container-compatible). The launcher automatically backgrounds the process so it doesn't block the terminal.

```bash
# Launch qTox (opens GUI, returns prompt immediately)
qtox
```

**Install location:** `~/opt/qtox/squashfs-root/AppRun`
**Launcher:** `~/.local/bin/qtox`

> **Note:** Requires a display session (VNC). qTox will not open without `$DISPLAY` set.

---

## News Spider (Playwright)

A local-browser news spider that captures screenshots, PDFs, and MHTML snapshots of news sites. Runs Playwright's own Chromium (not system Chrome) — requires `playwright install chromium` after installation.

```bash
# Install Playwright and download Chromium
bash install_security_tools.sh playwright
playwright install chromium

# Dry run — see what would be captured without opening a browser
python3 scripts/news_spider_playwright.py --site bbc --dry-run

# Capture BBC News index + 2 articles (screenshots)
python3 scripts/news_spider_playwright.py --site bbc --max-pages 2

# Capture with PDF and MHTML for offline use
python3 scripts/news_spider_playwright.py --site nikkei --output-pdf --output-mhtml

# Capture Google News
python3 scripts/news_spider_playwright.py --site google-news --max-pages 5

# Custom site
python3 scripts/news_spider_playwright.py \
    --url https://apnews.com \
    --include-pattern "/article/[a-z0-9-]+"
```

**Output:** `output/<site>/mm-dd-yyyy-HH-MM/` — timestamped folder with `<slug>.png`, `<slug>.pdf`, `<slug>.mhtml`, `summary.txt`, and `run.log` for debugging.

**Working presets:** `bbc`, `nikkei`, `google-news`
**Note:** `reuters` is included but blocked by Cloudflare from datacenter IPs — use the Silo harvester for Reuters.
