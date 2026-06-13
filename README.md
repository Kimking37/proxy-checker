# 🔍 Proxy Checker

A multithreaded Python tool that fetches public proxies from 9 sources, tests each one for speed and anonymity, and exports a ranked list of working proxies — all from a single script or `.exe`.

---

## Features

- **9 proxy sources** — pulls HTTP, SOCKS4, and SOCKS5 proxies from ProxyScrape, TheSpeedX, and Monosans lists
- **Concurrent testing** — uses 50 threads simultaneously for fast results
- **Anonymity detection** — flags proxies that leak your real IP (transparent) vs those that hide it (anonymous)
- **Latency measurement** — ranks results from fastest to slowest in milliseconds
- **Hard timeout protection** — never hangs; force-exits stuck threads automatically
- **Standalone `.exe`** — can be packaged as a Windows executable with no dependencies

---

## How It Works

```
Fetch proxies from 9 sources
        ↓
Deduplicate (host:port:protocol)
        ↓
Test each proxy against httpbin.org/ip (50 threads)
        ↓
Measure latency + compare visible IP vs real IP
        ↓
Sort by speed → save to working_proxies.txt
```

---

## Quick Start

### Requirements
```bash
pip install requests
```

### Run
```bash
python proxy_checker.py
```

### Sample Output
```
[*] Fetching proxy lists ...
[*] Total unique proxies collected: 7375
[*] Your real IP: XX.XX.XX.XX
[*] Testing with 50 threads (timeout=6s) ...

  Testing: 7375/7375 (100.0%)  Working: 139

=======================================================
  Working proxies  : 139
  Anonymous        : 121
  Transparent      : 18
  Avg latency      : 1840 ms
  Saved to         : working_proxies.txt
=======================================================

Top 5 fastest proxies:
  1. http://45.77.32.11:8080          312ms  [anonymous]
  2. socks5://103.21.244.0:1080       408ms  [anonymous]
  3. http://190.63.184.11:8080        511ms  [anonymous]
  4. socks4://72.10.160.91:3248       623ms  [anonymous]
  5. http://51.158.68.68:8811         710ms  [anonymous]
```

### Output file format (`working_proxies.txt`)
```
# Working proxies — generated 2024-12-01 14:32:10
# Format: protocol://host:port  |  latency  |  anonymity  |  visible_ip

http://45.77.32.11:8080               312ms  anonymous    45.77.32.11
socks5://103.21.244.0:1080            408ms  anonymous    103.21.244.0
```

---

## Build as Windows Executable

```bash
pip install pyinstaller
python -m PyInstaller --onefile --console --name proxy_checker proxy_checker.py
```

The `.exe` will be in the `dist/` folder. Double-click to run — no Python required.

---

## Configuration

Edit these constants at the top of `proxy_checker.py`:

| Variable | Default | Description |
|---|---|---|
| `THREADS` | `50` | Concurrent test threads |
| `TIMEOUT` | `6` | Seconds before a proxy is marked dead |
| `MAX_WAIT` | `15` | Extra seconds before force-stopping hung threads |
| `OUTPUT_FILE` | `working_proxies.txt` | Output file name |

---

## Tech Stack

- **Python 3.12+**
- `requests` — HTTP testing
- `threading` + `Queue` — concurrent workers
- `PyInstaller` — executable packaging

---

## Project Structure

```
proxy-checker/
├── proxy_checker.py     # Main script
├── build.bat            # One-click Windows build script
├── working_proxies.txt  # Output (generated at runtime)
└── README.md
```

---

## Author

**Stephen Christian** — Software Developer & IT Specialist  
[LinkedIn](https://linkedin.com/in/stephenchristian) • [Portfolio](https://stephenchristian.github.io)

---

## License

MIT License — free to use, modify, and distribute.
