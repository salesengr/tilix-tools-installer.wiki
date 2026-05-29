# Usage Examples

Practical examples for every tool category. For full CLI flags and options see [[CLI Reference]].

---

## Passive OSINT

```bash
# Username search across 300+ social networks
sherlock john_doe
sherlock john_doe --output results.txt

# Email verification across websites
holehe target@example.com

# Username/email availability check
socialscan john_doe target@example.com

# Multi-source OSINT gathering
theHarvester -d example.com -b google,bing,linkedin -l 200
theHarvester -d example.com -b all -f results.html

# Automated OSINT collection (web UI — backgrounds automatically)
spiderfoot                                    # starts server, prints: chrome http://127.0.0.1:5001
SF_PORT=8080 spiderfoot                       # custom port

# Fast web crawler
photon -u https://example.com -o /tmp/photon-output --depth 2

# Technology profiler
wappalyzer https://example.com
wappalyzer https://example.com --json

# Requires API key setup: configure ~/.config/h8mail.ini
h8mail -t victim@example.com
h8mail -t targets.txt -o results.csv

# Wayback Machine URL fetcher
echo "example.com" | waybackurls
echo "example.com" | waybackurls | grep "\.js$"

# Domain/subdomain discovery
echo "example.com" | assetfinder
echo "example.com" | assetfinder --subs-only

# Passive subdomain discovery
subfinder -d example.com
subfinder -d example.com -o subdomains.txt -silent

# GitHub reconnaissance
git-hound --search-query "example.com api key"

# Passive subdomain enumeration (OWASP)
amass enum -passive -d example.com
amass enum -passive -d example.com -o subdomains.txt
```

---

## Domain & Subdomain Enumeration

```bash
# Subdomain enumeration (multiple sources)
sublist3r -d example.com
sublist3r -d example.com -o subdomains.txt -t 50

# Directory/DNS/vhost bruteforcing
gobuster dir -u https://target.com -w /usr/share/wordlists/dirb/common.txt
gobuster dns -d target.com -w wordlist.txt
gobuster vhost -u https://target.com -w vhosts.txt

# Fast web fuzzer
ffuf -u https://target.com/FUZZ -w wordlist.txt
ffuf -u https://target.com/FUZZ -w wordlist.txt -mc 200,301
ffuf -u https://target.com/FUZZ -w wordlist.txt -o results.json
```

---

## Active Recon & Scanning

```bash
# HTTP/HTTPS service probe
echo "example.com" | httprobe
cat domains.txt | httprobe -c 50

# Fast port scanner
rustscan -a 192.168.1.0/24
rustscan -a target.com -- -sV -sC

# Content discovery
feroxbuster -u https://target.com
feroxbuster -u https://target.com -w wordlist.txt --depth 2 -x php,html

# Vulnerability scanner
nuclei -u https://target.com
nuclei -u https://target.com -t cves/ -severity high,critical
nuclei -l targets.txt -t exposures/ -o results.txt
```

---

## Cyber Threat Intelligence

```bash
# Requires API key setup: shodan init <key>  (https://account.shodan.io)
shodan info                              # account info
shodan search "apache country:US"
shodan host 8.8.8.8
shodan count "port:22 country:DE"

# Requires API key setup: censys config  (https://search.censys.io/account/api)
censys search "443.https.tls.certificate.parsed.names: example.com"
censys view ipv4 8.8.8.8

# YARA pattern matching
yara rules.yar /path/to/scan
yara -r rules.yar /directory/

# TruffleHog secret scanning
trufflehog git https://github.com/owner/repo
trufflehog filesystem /path/to/directory
trufflehog git --branch main https://github.com/owner/repo

# Requires API key setup: vt init  (https://www.virustotal.com/gui/my-apikey)
vt file <sha256>
vt url https://suspicious-site.com
vt search "p:5+ type:peexe fs:2023-01-01+"
```

---

## Utilities

```bash
# ripgrep — fast recursive grep
rg "api_key" /path/to/code
rg -i "password" --type py .
rg "TODO" -l                             # list files only

# fd — fast file finder
fd "*.py" /path
fd -e json --hidden                      # hidden files
fd "config" --exec cat {}

# bat — cat with syntax highlighting
bat script.py
bat --style=numbers,changes file.sh
bat -l json data.json

# sd — find & replace
sd 'old_text' 'new_text' file.txt
sd -p 'foo(\w+)' 'bar$1' *.txt         # regex with capture groups
echo "hello world" | sd "world" "earth"

# doggo — DNS client
doggo example.com
doggo example.com MX
doggo @8.8.8.8 example.com AAAA

# aria2 — multi-protocol downloader
aria2c https://example.com/file.iso
aria2c --split=8 --max-connection-per-server=8 https://example.com/large.iso
aria2c --input-file=urls.txt            # batch download
aria2c --continue=true https://example.com/large.iso  # resume
```

---

## Web Tools

See [[Web Tools]] for full browser automation documentation.

```bash
# GUI launchers — all background automatically (require VNC/display)
chrome                                        # launch Chrome detached
chrome https://example.com                   # open URL in Chrome
yandex-browser                               # launch Yandex Browser detached
tor-browser                                  # launch Tor Browser detached
qtox                                         # launch qTox detached
spiderfoot                                   # start SpiderFoot web UI → chrome http://127.0.0.1:5001

# Chrome headless (no display required)
google-chrome --version
google-chrome --headless --no-sandbox --screenshot=/tmp/shot.png https://example.com

# SeleniumBase quick screenshot
sbase get https://example.com --headless -o screenshot.png

# Playwright with system Chrome
python3 -c "
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    browser = p.chromium.launch(headless=True, executable_path='/usr/bin/google-chrome')
    page = browser.new_page()
    page.goto('https://example.com')
    print(page.title())
    browser.close()
"

# News Spider — capture screenshots of news sites (requires: playwright install chromium)
python3 scripts/news_spider_playwright.py --site bbc --max-pages 2
python3 scripts/news_spider_playwright.py --site nikkei --output-pdf --output-mhtml
python3 scripts/news_spider_playwright.py --site google-news --dry-run

# Check Tor exit IP (programmatic — no GUI needed)
tor &
sleep 5
curl --socks5 localhost:9050 https://check.torproject.org/api/ip
```

---

## Updating Tools

```bash
# Python tools (pip --user)
pip install --user --upgrade sherlock-project theHarvester spiderfoot

# Go tools
go install github.com/OJ/gobuster/v3@latest
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest

# Rust tools
cargo install ripgrep --force
cargo install fd-find --force
```
