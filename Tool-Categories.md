# Tool Categories

All 38 tools organized by use-case. Install an entire category with one command.

---

## Passive OSINT — `--osint-tools`
*13 tools | Menu: [7-19]*

| Tool | Description |
|------|-------------|
| **sherlock** | Username search across 300+ social networks |
| **holehe** | Email verification across websites |
| **socialscan** | Username/email availability checker |
| **theHarvester** | Multi-source OSINT gathering (emails, domains, IPs) |
| **spiderfoot** | Automated OSINT collection framework |
| **photon** | Fast web crawler and OSINT tool |
| **wappalyzer** | Technology profiler for web targets |
| **h8mail** | Email OSINT and breach hunting |
| **waybackurls** | Fetch URLs from Wayback Machine |
| **assetfinder** | Domain and subdomain discovery |
| **subfinder** | Passive subdomain discovery |
| **git-hound** | GitHub reconnaissance |
| **amass** | In-depth passive subdomain enumeration (OWASP) |

---

## Domain & Subdomain Enumeration — `--domain-tools`
*3 tools | Menu: [20-22]*

| Tool | Description |
|------|-------------|
| **sublist3r** | Subdomain enumeration using multiple sources |
| **gobuster** | Directory/DNS/vhost bruteforcing |
| **ffuf** | Fast web fuzzer |

---

## Active Recon & Scanning — `--recon-tools`
*4 tools | Menu: [23-26]*

| Tool | Description |
|------|-------------|
| **httprobe** | HTTP/HTTPS service probe |
| **rustscan** | Modern fast port scanner |
| **feroxbuster** | Fast content discovery tool |
| **nuclei** | Template-based vulnerability scanner |

---

## Cyber Threat Intelligence — `--cti-tools`
*5 tools | Menu: [27-31]*

| Tool | Description |
|------|-------------|
| **shodan** | Internet-connected device search CLI |
| **censys** | Internet-wide scanning data API |
| **yara** | Pattern matching for malware research |
| **trufflehog** | Secret scanning in git repositories |
| **virustotal** (`vt`) | VirusTotal API CLI |

---

## Security Testing
*1 tool | Menu: [32]*

| Tool | Description |
|------|-------------|
| **jwt-cracker** | JWT token analysis and cracking |

---

## Utilities — `--utility-tools`
*6 tools | Menu: [33-38]*

| Tool | Binary | Description |
|------|--------|-------------|
| **ripgrep** | `rg` | Fast recursive grep |
| **fd** | `fd` | Fast file finder |
| **bat** | `bat` | Cat with syntax highlighting |
| **sd** | `sd` | Intuitive find & replace |
| **doggo** | `doggo` | Modern DNS client (replaces archived dog) |
| **aria2** | `aria2c` | Multi-protocol download utility |

---

## Web Tools — `--web-tools`
*6 tools | Menu: [39-44]*

See [[Web Tools]] for full usage documentation.

| Tool | Description |
|------|-------------|
| **SeleniumBase** | Browser automation with UC/CDP modes for bypassing bot-detection |
| **Playwright** | Cross-browser automation; includes news spider script for capturing news sites |
| **Yandex Browser** | Chromium-based browser for Russian-language OSINT (amd64 only) |
| **Tor Browser** | Anonymous browsing via Tor network |
| **qTox** | Encrypted peer-to-peer chat client (Tox protocol) — no central servers |
| **browser-harness** | LLM-to-Chrome CDP harness for AI-driven browser automation |

---

## Bulk Install Options
*Menu: [45-51]*

| Option | Installs |
|--------|----------|
| `[45]` `--osint-tools` | All Passive OSINT |
| `[46]` `--domain-tools` | All Domain/Subdomain |
| `[47]` `--recon-tools` | All Active Recon |
| `[48]` `--cti-tools` | All CTI |
| `[49]` `--utility-tools` | All Utilities |
| `[50]` `--web-tools` | All Web Tools |
| `[51]` `all` | Install Everything |
