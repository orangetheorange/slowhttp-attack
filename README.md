# Slow HTTP DoS Attack tool

# ⚠️DISCLAIMER⚠️

**This tool is intended solely for authorized security testing, red team exercises, and educational purposes. The author does not endorse or condone any unauthorized or illegal use of this software.**

**Users are solely responsible for ensuring that their use of this tool complies with applicable laws and regulations and that they have proper authorization before conducting any testing. The author assumes no responsibility or liability for any misuse, damage, or consequences resulting from the use of this software.**



# Description

## What is Slow HTTP DoS?

Slow HTTP DoS (Slowloris) attacks are denial-of-service attacks against web servers that cause a large number of open connections by keeping HTTP requests open for a long time. Thread-based servers such as Apache and Microsoft IIS are vulnerable to Slowloris but event-based servers such as nginx are not. (Muscat, 2017)

## About this program

This program uses [slowhttptest](https://github.com/shekyan/slowhttptest/) by [Sergey Shekyan](https://github.com/shekyan) with fine-tuned parameters and an original attack technique called the Relay Race technique and exhausts the timeout defense against traditional Slow HTTP Dos.



# The Relay Race

## The Traditional Defense and the Limitation of Normal Slowhttptest

Traditional server defenses against Slowloris attacks—such as Apache's `RequestReadTimeout` or Nginx's `client_header_timeout—rely` on aggressive timeout sweeps. They monitor how long a connection has been open and how much data it has sent. If a connection is idle for too long, the server executes a sweep, instantly terminating a massive batch of the attacker's sockets to free up its worker pool. A normal, single-process Slowhttptest attack fails against this defense because when the server executes its sweep, the attacker's machine cannot replace the killed connections fast enough. The sudden drop in active sockets leaves a momentary gap where the server's worker pool is freed up, allowing legitimate users to slip through.

## How the Relay Race Works

The Relay Race technique defeats the sweep by abandoning the idea of a single, continuous attack. Instead of one massive pool of connections that all die at the exact same moment, the script spawns multiple independent, overlapping waves. For example, a new wave of 800 connections is launched every 30 seconds, and each wave is configured to live for exactly 90 seconds. Crucially, these waves are completely independent—they never cut each other off, and the script allows each one to live out its full natural lifespan before it dies. At any given time, there are exactly three distinct waves actively slamming into the target simultaneously.

## Why It Exhausts the Traditional Defense

Because of the staggered timing, the server is never given a moment to breathe. When the server's timeout sweep fires and kills Wave 1 at the 90-second mark, Wave 2 and Wave 3 have already been ramping up for 60 and 30 seconds, respectively. They are fully entrenched in the server's worker pool. The exact moment the server frees up resources by killing Wave 1, Wave 4 is spawned to instantly take its place. The Relay Race acts like a perpetual treadmill: the server spends all its CPU cycles desperately trying to sweep the oldest connections, but the continuous influx of overlapping fresh connections ensures the queue never drains, leading to permanent resource exhaustion and locking out all other legitimate traffic.


# Installation


## Install dependencies

### Debian / Ubuntu

```
sudo apt update
sudo apt install python3 python3-tk curl slowhttptest
```

### Fedora / RHEL / Rocky / AlmaLinux

```
# Fedora
sudo dnf install python3 python3-tkinter curl

# RHEL / Rocky / AlmaLinux (requires EPEL)
sudo dnf install epel-release
sudo dnf install slowhttptest
```

### Arch Linux

```
sudo pacman -S python tk curl slowhttptest
```

### MacOS

```
brew install python-tk curl slowhttptest
```

## Run the script

```
git clone https://github.com/orangetheorange/slowhttp-attack
cd slowhttp-attack
chmod +x slowhttp
```

# Usage

To run the tool, you must provide the target IP or domain, and optionally the port (which defaults to 443 if omitted).

```
./slowhttp <target_ip_or_domain> <port>
```

## Example

```
./slowhttp 192.168.1.50 8080
```

# Recommended mitigations (by [ChatGPT](https://chatgpt.com/))

## 1. Configure request timeouts

Use the controls appropriate to the actual server and version. For
example:

-   **Apache HTTP Server:** Review `mod_reqtimeout` and its
    `RequestReadTimeout` directive. It supports timeouts and minimum
    data-rate requirements for receiving request headers and bodies
    (Apache Software Foundation, n.d.).
-   **NGINX:** Review `client_header_timeout` and `client_body_timeout`.
    These directives limit the time between successive read operations;
    they should be combined with connection limits and suitable upstream
    controls (NGINX, n.d.).
-   **Microsoft IIS:** Review request filtering and the applicable
    connection and request limits for the deployed IIS and Windows
    Server versions. IIS request filtering can impose limits on request
    headers and other request components (Microsoft, n.d.).

Do not copy timeout values blindly. Choose values based on legitimate
client behavior, application request sizes, network conditions, and
service-level requirements. Test changes in a staging environment before
deploying them.

## 2. Apply connection and resource limits

Set sensible limits for:

-   Concurrent connections per source and across the whole service.
-   Maximum request-header size and number of headers.
-   Maximum request-body size.
-   Application worker counts, queues, and file descriptors.
-   Idle keep-alive connections and connection lifetime, where
    supported.

Per-IP limits need care: many legitimate users may share one public IP
address through corporate networks, mobile carriers, or public Wi-Fi.
Combine per-source controls with global limits and behavioral signals.

## 3. Put a reverse proxy or load balancer in front

A reverse proxy can absorb client connections and apply request-read
limits before traffic reaches application workers. Ensure that the proxy
itself is configured with connection, timeout, and resource limits;
otherwise, it may simply become the new bottleneck. Restrict direct
public access to the origin server so clients cannot bypass the proxy.

## 4. Detect sustained connection pressure

Monitor and alert on:

-   A rising number of incomplete or long-lived requests.
-   High connection counts relative to normal traffic.
-   Worker or event-loop saturation.
-   File-descriptor and memory pressure.
-   Increased request latency, connection failures, and 5xx responses.
-   A mismatch between incoming connection rates and completed requests.

Use baselines and multiple indicators. A high connection count alone is
not proof of an attack.

## 5. Validate defenses safely

Conduct validation only against systems for which you have explicit
authorization. Prefer a staging environment with representative
configuration and resource limits. Establish a low-impact test plan,
define stop conditions, coordinate with the service owner, and monitor
both the server and upstream network components. Stop immediately if
service quality degrades beyond the agreed threshold.

A successful defense should not merely terminate old connections. It
should maintain service availability under sustained connection pressure
while allowing legitimate clients to complete requests.

# Citations

ReferencesCayol, R. (2025, March 19). What is a slow HTTP attack? Types and security best practices. Vaadata. Vaadata - Your Expert Partner in Offensive Security. https://www.vaadata.com/en/blog/what-is-a-slow-http-attack-types-and-security-best-practices/

Muscat, I. (2017, October 4). How to mitigate slow HTTP DoS attacks in apache HTTP server | acunetix. Acunetix. https://www.acunetix.com/blog/articles/slow-http-dos-attacks-mitigate-apache-http-server/
