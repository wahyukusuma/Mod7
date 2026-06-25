# Lab 07: Python SSH Multi-Device Automation

## Quick Start
1. Install dependency: `pip install -r requirements.txt`
2. Run: `python lab07_ssh_npm.py`

Connects to multiple MikroTik routers (or Linux hosts) via SSH, runs `ip address print` (or `ls -l`), prints output.

**Defaults:**
- Hosts: `192.168.2.1`, `192.168.3.11`, `192.168.4.11`, `192.168.5.11`, `10.80.203.42`
- Credentials: `admin` / `1234`
- Port: 22

See `Lab07_Instructions.md` for full lab guide, exercises, and submission details.

## CLI Example
```pwsh
python lab07_ssh_npm.py
```

Expected: Per-host connection status, command output separated by `--------------------------------------------------`.

## Enhancements
- Add `argparse` for custom IPs/credentials.
- Parallelize with `concurrent.futures`.
- Log to file: `results_{timestamp}.txt`.

**Security:** SSH keys recommended over passwords (`paramiko` supports `allow_agent=True`).