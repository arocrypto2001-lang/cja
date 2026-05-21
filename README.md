# Mass-Credit-Card-Chacker
# by razz-systems

High-Speed Stripe $1 Mass Credit Card Checker

---

## Overview

is a robust and fast Stripe $1 credit card checker featuring multi-threading, detailed validation, real-time colored logs, and comprehensive statistics.  
**Proxy support is mandatory – the tool will not work without proxies.**

---

## Features

- 🚀 **High Speed:** Multi-threaded, efficient combo checking.
- 🔐 **Proxy Support Required:** Will not start without a valid `proxy.txt`.
- 📈 **Real-Time Stats:** Shows LIVE, DECLINED, 3DS, ERROR counts during operation.
- 💾 **Auto Saving:** All approved (LIVE) cards are saved to `cardlive.txt`.
- 🛡️ **Combo Filtering:** Automatic validation—only correct combos are processed.
- 🎨 **Colored Console:** Clear output for every check.
- 🖥️ **Cross-Platform:** Works on Termux (Android), Ubuntu/Debian Linux, and Windows PC.

---

## Requirements

- **Python 3.15** (Recommended)
  - If you experience errors with Python 3.15, use **Python 3.14**.
  - [Download Python 3.15](https://www.python.org/downloads/release/python-3150/)
  - [Download Python 3.14](https://www.python.org/downloads/release/python-3140/)
- All Python dependencies listed in `requirements.txt`
- A working HTTP/HTTPS proxy list (`proxy.txt`)

---

## Installation

### 1. Install Python

- Download [Python 3.15](https://www.python.org/downloads/release/python-3150/) (recommended)
- If issues occur, try [Python 3.14](https://www.python.org/downloads/release/python-3140/)

### 2. Clone the Repository

```sh
git clone https://github.com/razz-jeolus/Mass-Credit-Card-Chacker/
cd Mass-Credit-Card-Chacker
```

### 3. Install Dependencies

#### Termux (Android)

```sh
pkg update
pkg upgrade
pkg install python git -y
pip install --upgrade pip
pip install -r requirements.txt
python ccn.py
```

#### Ubuntu/Debian (Linux)

```sh
sudo apt update
sudo apt install python3 python3-pip git -y
pip3 install --upgrade pip
pip3 install -r requirements.txt
python3 ccn.py
```

#### Windows PC

1. Install [Python 3.15](https://www.python.org/downloads/release/python-3150/)  
   (if it fails, use [Python 3.14](https://www.python.org/downloads/release/python-3140/))
2. Install [Git for Windows](https://git-scm.com/download/win)
3. Open Command Prompt or PowerShell:
    ```cmd
    git clone https://github.com/razz-jeolus/Mass-Credit-Card-Chacker/
    cd Mass-Credit-Card-Chacker
    python -m pip install --upgrade pip
    pip install -r requirements.txt
    python ccn.py
    ```

---

## Usage

1. **Prepare your combo file:**  
   Create `card.txt` in the format:  
   ```
   1234567890123456|MM|YY|CVV
   ```
   (one card per line)

2. **Prepare your proxy file:**  
   Create `proxy.txt` in your project directory. Supported formats:
   - `host:port`
   - `user:pass@host:port`
   - `http://user:pass@host:port`

   > ⚠️ **Tool will NOT run without at least one working proxy.**

3. **Start the tool:**  
   Follow the installation guide for your platform and run the main script.

4. **Check your results:**  
   LIVE cards are automatically saved to `cardlive.txt`.

---

## Troubleshooting

- **Python 3.15 errors:**  
  Try installing Python 3.14 instead.
- **Script says "All proxies removed — switching to proxyless mode":**  
  All your proxies are dead or misconfigured—replace with fresh, working proxies.
- **Encoding or file errors:**  
  Ensure all files (`card.txt`, `proxy.txt`) are plain text and UTF-8 encoded.
- **Import or package errors:**  
  Rerun: `pip install -r requirements.txt`

---

## Dependencies

Major dependencies are:
- requests
- beautifulsoup4
- faker
- playwright
- colorama
- user-agent

Full details in `requirements.txt`, install with:
```
pip install -r requirements.txt
```

---

## Disclaimer

This software is provided as-is.  
The author holds no responsibility for the misuse or consequences of using this tool.

---

> Created and maintained by **razz-system**

---
