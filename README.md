# PlugWarden

> *The warden for your plugs.*

**PlugWarden** is a USB Device Control & Monitoring Framework: it detects, blocks, audits and reports unauthorized USB activity on an endpoint.

USB devices are a classic way to steal data and deliver malware (BadUSB, cloned drives, insider copying). PlugWarden watches
the USB ports, decides what to do with every device using a policy, and keeps a tamper-evident record of everything that happens.

Pure Python 3.9+, **standard library only** - nothing to install.

| Desktop app | Guided simulation |
|---|---|
| ![Desktop app](docs/screenshots/app_dashboard.png) | ![Guided simulation](docs/screenshots/guided_simulation.png) |

> **Demo video:** [`docs/demo/PlugWarden_Demo_Video.mp4`](docs/demo/PlugWarden_Demo_Video.mp4) (4 minutes, captioned)

## Features
- **Unauthorized device detection** - fingerprints every device by Vendor ID, Product ID, serial number and interface classes.
- **Allowlist / blocklist policy** (`config/policy.json`) with default deny for unknown storage devices.
- **Seven spoofing / anomaly checks** - `SERIAL_REUSE`, `DUPLICATE_SERIAL`, `ALLOWLIST_SERIAL_MISMATCH`, `GENERIC_SERIAL`,
  `NO_SERIAL`, `HID_STORAGE_COMBO`, `HID_DISGUISED` (BadUSB patterns).
- **Auto-blocking** - Windows `Disable-PnpDevice`, Linux sysfs `authorized=0`, optional global storage lockdown. **Dry-run by default.**
- **File movement auditing** - every file copied to an approved drive is SHA-256 hashed and traced back to its source on the PC;
  bulk-copy detection (default 20 files / 50 MB / 60 s); sensitive file types flagged.
- **Tamper-evident log** - each record stores the hash of the previous one; `verify-log` pinpoints edits or deletions.
- **Reports** - HTML dashboard, Markdown and CSV audit reports.
- **Desktop app + guided simulation** (Tkinter) - an animated, step-by-step explanation driven by the *real* engine.
- Keyboards, mice, hubs and webcams are logged but never auto-blocked (unless blocklisted or critically flagged), so enforcement cannot lock you out.

## Quick start
```bash
git clone https://github.com/<your-username>/plugwarden.git
cd plugwarden
python plugwarden.py simulate      # animated guided simulation (best way to understand it)
python plugwarden.py               # desktop app (Demo mode needs no hardware)
python plugwarden.py explain 4     # the same explanation as narrated text (terminal / notebook)
python plugwarden.py demo          # text demo + audit report
```
`plugwarden.py` is a **single self-contained file** - copy it anywhere and run it. On Linux install Tk first: `sudo apt install python3-tk`.
With no display it falls back to the text version automatically. Google Colab: open
[`notebooks/PlugWarden_Colab_Notebook.ipynb`](notebooks/PlugWarden_Colab_Notebook.ipynb) and press *Run all*.

### Real USB monitoring
```bash
python plugwarden.py list              # show connected devices with VID:PID:serial
python plugwarden.py enroll            # print allowlist entries for them (paste into config/policy.json)
python plugwarden.py monitor           # real-time monitoring, dry-run (logs what it WOULD block)
python plugwarden.py monitor --enforce # really block - Administrator/root, test machines only
python plugwarden.py report            # HTML / Markdown / CSV report from the latest log
python plugwarden.py verify-log        # detect log tampering
```
If a device is disabled by mistake (Windows): `Get-PnpDevice -PresentOnly | Where Status -eq Error`, then `Enable-PnpDevice -InstanceId '<id>'`.

## How it works
![Architecture](docs/architecture.png)

1. **Monitor** - poll the OS for connected USB devices (PowerShell/WMI on Windows, sysfs on Linux).
2. **Identify** - read VID, PID, serial, interface classes.
3. **Authorize** - blocklist -> critical/high spoof flag -> non-storage peripherals logged only -> allowlist -> default action.
4. **Enforce** - allow, or disable the device.
5. **Audit** - snapshot-diff the USB drive; hash and trace every file; alert on bulk copies.
6. **Report** - hash-chained JSONL log, reports on demand.

![Flowchart](docs/flowchart.png)

## Scenarios included in the simulation
| # | Scenario | Result |
|---|----------|--------|
| 1 | Approved device, file copying, bulk copy, log tampering | ALLOW, bulk alert, tampering detected |
| 2 | Unknown flash drive | BLOCK (default deny) |
| 3 | Blocklisted vendor `0x1234` | BLOCK |
| 4 | Clone of an approved device | BLOCK - `DUPLICATE_SERIAL` |
| 5 | Forged serial on different hardware | BLOCK - `SERIAL_REUSE` (critical) |
| 6 | Approved model, wrong serial | BLOCK - `ALLOWLIST_SERIAL_MISMATCH` |
| 7 | Flash drive that is also a keyboard | BLOCK - `HID_STORAGE_COMBO` (critical) |
| 8 | Plain keyboard | ALLOW (logged only) |

## Repository layout
```
plugwarden.py          single-file edition (generated from plugwarden/ - run it as a script)
plugwarden/             the same code as a package: models, backends, policy, enforcer, auditor, reporter, monitor, guided
plugwarden_app.py       desktop app (package version)
run_demo.py           hardware-free scripted demo
config/policy.json    allowlist, blocklist, thresholds
tests/                unit tests (python -m unittest discover -s tests -v)
tools/                build_single_file.py - regenerates plugwarden.py from the package
web/                  browser simulation (index.html) - deploy to Vercel/GitHub Pages
notebooks/            Colab notebook
docs/                 project report (PDF/Word), demo video, diagrams, screenshots, presentation guide
examples/sample_run/  example event log and generated reports
```

## Tests
> Note: inside the repo, `import plugwarden` loads the package; `plugwarden.py` is meant to be run as a script (or copied elsewhere).

```bash
python -m unittest discover -s tests -v
```
13 tests cover every policy decision, the hash chain, file auditing, all eight guided scenarios and the single-file edition.
GitHub Actions runs them on Python 3.9-3.12 and checks that `plugwarden.py` is in sync with the package.

## Web version
`web/index.html` is a browser simulation (policy editor, device simulator, SHA-256 file hashing, hash-chained log, report download).
A web page cannot read real USB ports - use the Python tool for live monitoring.

**Deploy to Vercel** (the root `vercel.json` already points Vercel at the `web/` folder):
1. Push this repo to GitHub, then on vercel.com choose **Add New -> Project** and import it.
2. Leave *Framework Preset* as **Other** and leave the build/install commands empty. Click **Deploy**.
3. If you ever see a `404: NOT_FOUND`, open **Project Settings -> General -> Root Directory**, set it to `web`, and redeploy.

The same `web/` folder also works on Netlify or any static host.

## Limitations
- Detection is by polling (1 s); a kernel filter driver or udev rule would block before enumeration.
- The recorded user is the logged-in account; per-process attribution needs ETW (Windows) or auditd (Linux).
- Serial numbers can be forged; the spoofing checks reduce, not eliminate, that risk.
- Tested end-to-end in simulation; validate the hardware backends on your own machine with `python plugwarden.py list` first.

## Roadmap
SIEM / syslog forwarding, e-mail alerts, signed logs, group-policy deployment, ETW/auditd process attribution.

## Not to be confused with
[USBGuard](https://usbguard.github.io/), the Linux USB authorization framework. PlugWarden is an independent, pure-Python project
with a different scope (policy engine + spoof detection + file auditing + tamper-evident log, with a desktop app and guided simulation).

## Disclaimer
For defensive security, education and lab use. Test enforcement only on machines you own and can recover.

## License
MIT - see [LICENSE](LICENSE). Author: [Sarthak Deore]
