# slowhttp — LAB-SAFE slow-HTTP test harness

A small GUI front-end for [`slowhttptest`](https://github.com/shekyan/slowhttptest)
that runs staggered, independent **waves** of slow-HTTP connections while probing
the target's availability in real time. It's a teaching / resilience-testing tool:
use it to see how *your own* servers behave under Slowloris-style slow-HTTP
pressure, and to validate your mitigations (connection limits, timeouts, reverse-proxy
buffering, mod_reqtimeout, etc.).

---

## ⚠️ Read this first — authorized, private-network use only

This tool **generates denial-of-service traffic**. Pointing it at infrastructure
you do not own, or do not have **explicit written permission** to test, is illegal
in most jurisdictions (U.S. Computer Fraud and Abuse Act, UK Computer Misuse Act,
and equivalents worldwide) and can cause real outages and real harm.

**This edition is deliberately restricted to your own lab network.** It refuses to
target public / globally-routable IP addresses. It will only run against:

- **loopback** — `127.0.0.0/8`, `::1`
- **private (RFC 1918 / ULA)** — `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`
- **link-local** — `169.254.0.0/16`, `fe80::/10`

Any public address — or a hostname that resolves to one — is a **hard refusal**.
The guard runs in two places: in the launcher *before* the GUI opens, and again
inside the GUI *every single time you press Start*, so editing the target field
can't slip a public IP past it.

> The safeguard is intentional and is part of what makes this safe to publish and
> run. It is not a "default you turn off" — it's the boundary that keeps the tool
> inside authorized lab testing. Every legitimate lab target (loopback, private,
> link-local) is already permitted, so the guard does not get in the way of real
> authorized work. **You are solely responsible for how you use this software.**

No warranty of any kind. See [LICENSE](LICENSE).

---

## What it does

- Spawns independent `slowhttptest` "waves" on a stagger (e.g. a new 800-connection
  wave every 30 s, each living ~90 s) to sustain pressure without one giant run.
- Continuously probes the target with `curl` and shows a live **YES/NO availability**
  readout, a rolling timeline, and a "NO duty cycle" so you can quantify downtime.
- Lets you tune connections, rate, interval, per-wave lifetime, and stagger from a GUI.

---

## Requirements

- `python3` (3.8+) with the **tkinter** module
- `curl`
- `slowhttptest`

---

## Installation

### Linux

**Debian / Ubuntu / Kali / Raspberry Pi OS**
```bash
sudo apt update
sudo apt install -y python3 python3-tk curl slowhttptest
```

**Fedora / RHEL / CentOS Stream / Rocky / Alma**
```bash
sudo dnf install -y python3 python3-tkinter curl slowhttptest
# older RHEL/CentOS: use `yum` instead of `dnf`
```

**Arch / Manjaro**
```bash
sudo pacman -S --needed python tk curl
# slowhttptest is in the AUR:
#   yay -S slowhttptest     # or your preferred AUR helper
```

**openSUSE**
```bash
sudo zypper install -y python3 python3-tk curl slowhttptest
```

**If `slowhttptest` isn't packaged for your distro**, build it from source:
```bash
sudo apt install -y git build-essential autoconf automake libssl-dev   # Debian/Ubuntu build deps
git clone https://github.com/shekyan/slowhttptest.git
cd slowhttptest
./configure && make
sudo make install
```

Then get this tool and run it:
```bash
git clone https://github.com/orangetheorange/slowhttp-lab.git
cd slowhttp-lab
chmod +x slowhttp
./slowhttp 127.0.0.1 8080
```

> On a headless Linux box the Tkinter GUI needs an X/Wayland display. Run it on a
> desktop session, or forward X over SSH with `ssh -X`. The `--check` mode (below)
> works headless with no display.

### macOS

```bash
brew install python-tk curl slowhttptest
chmod +x slowhttp
./slowhttp 127.0.0.1 8080
```
(`python3` comes with the Homebrew `python-tk` formula / Xcode command line tools.)

---

## Usage

```text
./slowhttp <host_or_ip> [port]   Launch the GUI, pre-filled with this target
./slowhttp --check <host_or_ip>  Validate a target against the guard and exit
                                 (no traffic is ever sent)
./slowhttp --help                Show help
```

Typical lab flow:

1. Stand up the service you want to test on your lab box, e.g. `127.0.0.1:8080`
   or a VM at `192.168.56.10`.
2. `./slowhttp 192.168.56.10 443` — the guard checks the target, then the GUI opens.
3. Set your wave profile, press **Start**, confirm the authorization prompt.
4. Watch the availability timeline. Press **Stop** to tear down all waves.

### Verifying the guard yourself

```bash
$ ./slowhttp --check 192.168.1.10
[guard] ALLOW  — 192.168.1.10 -> 192.168.1.10 [private]

$ ./slowhttp --check 8.8.8.8
[guard] REFUSE — 8.8.8.8 -> 8.8.8.8 [PUBLIC]
[guard] This LAB-SAFE build only targets loopback/private/link-local hosts.
```

---

## Defending against this

If your service falls over under this tool, that's the finding. Mitigations to test:

- Set aggressive header/body read timeouts (nginx `client_header_timeout`,
  Apache `mod_reqtimeout`, `RequestReadTimeout`).
- Cap concurrent connections per client IP at the edge / reverse proxy.
- Put a buffering reverse proxy or CDN/WAF in front of slow backends.
- Raise and monitor the server's max worker/connection pool and file-descriptor limits.

---

## License

MIT — see [LICENSE](LICENSE). Provided **as is**, with **no warranty**, for
authorized testing and education only.
