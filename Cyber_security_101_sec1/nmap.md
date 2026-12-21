# Nmap: The Basics

**Nmap** (Network Mapper) is the standard tool for network discovery and port scanning. It answers four questions: **who is online**, **what is listening**, **what software is running** and **how to scan quietly or quickly**. This note covers all of it, plus a worked example of port knocking, and ends with a cheat sheet.

> Use Nmap only on systems you own or have permission to test, such as TryHackMe labs.
> `TARGET_IP` stands for the machine you are scanning.

## Contents

1. [Before you start](#1-before-you-start)
2. [Host discovery: who is online](#2-host-discovery-who-is-online)
3. [Port scanning: who is listening](#3-port-scanning-who-is-listening)
4. [Version detection: more information](#4-version-detection-more-information)
5. [Timing: how fast is fast](#5-timing-how-fast-is-fast)
6. [Output: controlling what you see](#6-output-controlling-what-you-see)
7. [Running Nmap with and without sudo](#7-running-nmap-with-and-without-sudo)
8. [Worked example: scan, banner grab and port knocking](#8-worked-example-scan-banner-grab-and-port-knocking)
9. [Cheat sheet](#9-cheat-sheet)

---

## 1. Before you start

### Port states

| State | Meaning |
|-------|---------|
| `open` | A service is listening and replied |
| `closed` | The port replied, but nothing is listening |
| `filtered` | No reply, usually because a firewall blocks it |

### Basic scan

```bash
nmap TARGET_IP
```

By default Nmap scans the **1000 most common TCP ports** and prints a table of open ports with its best guess of the service. The guess comes from the port number only, so it can be wrong and does not show versions.

### Ways to specify targets

| Style | Example | Meaning |
|-------|---------|---------|
| IP range with `-` | `192.168.0.1-10` | `192.168.0.1` to `192.168.0.10` |
| Subnet with `/` | `192.168.0.1/24` | The whole subnet, same as `192.168.0.0-255` |
| Hostname | `example.thm` | A target given by name |

---

## 2. Host discovery: who is online

Host discovery finds live hosts **without** scanning their ports.

### Ping scan (`-sn`)

```bash
nmap -sn 192.168.66.0/24
```

`-sn` is a "ping scan". It is **not limited to ICMP ping**: Nmap uses several methods to decide whether a host is up. Run Nmap as `root` or with `sudo` so that all of them are available (see [section 7](#7-running-nmap-with-and-without-sudo)).

### Local network vs remote network

| Network type | What it means | How Nmap discovers hosts |
|--------------|---------------|--------------------------|
| **Local** | Directly connected, such as your Ethernet or WiFi network | **ARP requests**. A device that answers is marked "Host is up". The reply also reveals the MAC address, so Nmap can show the network card vendor, which helps guess the device type |
| **Remote** | At least one router sits between you and the target, so ARP is not possible | A mix of probes (see below) |

Example of a remote scan, where two or more routers separate you from the target:

```bash
nmap -sn 192.168.11.0/24
```

For each target Nmap sends:

- ICMP echo requests (ping)
- ICMP timestamp requests
- TCP packets with the **SYN** flag to port **443**
- TCP packets with the **ACK** flag to port **80**

A host that replies to any of them is up. A host that answers none is reported as down, and routers may send back "destination unreachable" messages instead.

### More control over discovery

| Option | Meaning |
|--------|---------|
| `-PS[portlist]` | TCP SYN discovery on the given ports |
| `-PA[portlist]` | TCP ACK discovery on the given ports |
| `-PU[portlist]` | UDP discovery on the given ports |

### List scan (`-sL`)

```bash
nmap -sL 192.168.0.1/24
```

Only **lists** the targets that would be scanned, without sending probes to them. Useful to confirm your target list before the real scan (here it lists 256 addresses).

### Remember

- `-sn` discovers live hosts quietly, but it does not show which services run on them. For that you need a port scan.

---

## 3. Port scanning: who is listening

A **network service** is a process listening on a TCP or UDP port. Web servers usually use TCP 80 and 443, and DNS uses port 53. TCP has 65,535 ports, and so does UDP.

### TCP connect scan (`-sT`)

```bash
nmap -sT TARGET_IP
```

Completes the full TCP **three-way handshake** with every port, much like trying `telnet` on each one. If the port is open and the connection succeeds, Nmap closes it again.

- **Open port:** handshake completes, then Nmap tears it down with a TCP RST-ACK.
- **Closed port:** the target answers the attempt with TCP RST-ACK.

### SYN scan, "stealth" (`-sS`)

```bash
sudo nmap -sS TARGET_IP
```

Only does the **first step** of the handshake: it sends a SYN. If the port is open, the target replies SYN-ACK and Nmap answers with RST instead of finishing. Because no connection is ever established, it tends to leave fewer logs, so it is considered relatively stealthy. For a closed port the exchange looks the same as in the connect scan.

### UDP scan (`-sU`)

```bash
sudo nmap -sU TARGET_IP
```

Many services use UDP: DNS, DHCP, NTP (time), SNMP (network management) and VoIP. UDP has no handshake, so it suits real-time traffic. Sending UDP probes to **closed** ports produces ICMP "port unreachable" replies. UDP scanning is slower and less certain than TCP.

### Limiting the target ports

By default Nmap scans the 1000 most common ports. You can change that:

| Option | Meaning |
|--------|---------|
| `-F` | **Fast mode**: scan only the 100 most common ports |
| `-p[range]` | Scan a specific port or range |
| `-p10-1024` | Ports 10 to 1024 |
| `-p-25` | All ports from 1 to 25 |
| `-p-` | **All** ports, same as `-p1-65535`. The most thorough option |
| `-p1-1023` | The **well-known ports** (1 to 1024 is where most common services live) |

```bash
nmap -p- TARGET_IP         # all 65535 TCP ports (slower, finds hidden services)
nmap -p 1225 TARGET_IP     # check a single port
```

The full scan can reveal `filtered` ports that the default scan misses. A filtered port exists but is gated behind a firewall rule.

### Summary

| Option | Explanation |
|--------|-------------|
| `-sT` | TCP connect scan: complete three-way handshake |
| `-sS` | TCP SYN scan: only the first step of the handshake |
| `-sU` | UDP scan |
| `-F` | Fast mode: 100 most common ports |
| `-p[range]` | Range of ports; `-p-` scans all ports |

---

## 4. Version detection: more information

### OS detection (`-O`)

```bash
nmap -sS -O TARGET_IP
```

Nmap uses various indicators to make an **educated guess** of the target's operating system (for example "Linux 4.x or 5.x"). No OS detector is perfectly accurate, but it is usually close.

### Service and version detection (`-sV`)

```bash
nmap -sS -sV TARGET_IP
```

Adds a **VERSION** column showing the detected service and software version, such as an SSH server version. The scan sends extra probes to every open port, so it takes longer than a plain scan, sometimes a few minutes. If Nmap prints a `mass_dns` warning or seems stuck, add `-n` to turn off reverse DNS lookups:

```bash
nmap -sS -sV -n TARGET_IP
```

Why versions matter: an old version may have known vulnerabilities you can look up. A defender uses the same information to see what needs patching.

Scan a single port to save time:

```bash
nmap -sV -p 8080 TARGET_IP
```

### Aggressive scan (`-A`)

```bash
nmap -A TARGET_IP
```

Combines OS detection, version detection and traceroute, plus other additions, in one option.

### Forcing the scan (`-Pn`)

During host discovery, a host that does not answer (for example, it ignores ICMP) is marked **down** and Nmap will not port scan it. `-Pn` tells Nmap to treat **every host as online** and scan it anyway.

```bash
nmap -Pn -n -p 24 TARGET_IP   # skip host check and DNS lookup, scan one port quickly
```

### Summary

| Option | Explanation |
|--------|-------------|
| `-O` | OS detection |
| `-sV` | Service and version detection |
| `-A` | OS detection, version detection and other additions |
| `-Pn` | Scan hosts that appear to be down |

---

## 5. Timing: how fast is fast

Scanning at normal speed can trigger an **IDS** (intrusion detection system) or other security tools, so it is worth controlling the speed.

### Timing templates (`-T`)

Choose a template by number or name:

| Template | Name | Example |
|----------|------|---------|
| `-T0` | paranoid | `-T0`, `-T 0` or `-T paranoid` |
| `-T1` | sneaky | |
| `-T2` | polite | |
| `-T3` | normal (default) | |
| `-T4` | aggressive | |
| `-T5` | insane | |

`-T0` is the slowest option.

Example used to compare timings (fast SYN scan of the 100 most common TCP ports):

```bash
nmap -sS TARGET_IP -F
```

Results in the lab setup. Your times will differ with the network and target.

| Timing | Total duration | Wait between ports |
|--------|----------------|--------------------|
| T0 (paranoid) | 9.8 hours | 5 minutes |
| T1 (sneaky) | 27.53 minutes | 15 seconds |
| T2 (polite) | 40.56 seconds | 0.4 seconds |
| T3 (normal) | 0.15 seconds | Almost none: runs as fast as it can |
| T4 (aggressive) | 0.13 seconds | |

### Parallel probes

| Option | Meaning |
|--------|---------|
| `--min-parallelism <numprobes>` | Minimum number of probes running at the same time |
| `--max-parallelism <numprobes>` | Maximum number of probes running at the same time |

By default Nmap adjusts this on its own: with a poor network it can fall to one probe, and with a perfect network it can reach hundreds.

### Packet rate

| Option | Meaning |
|--------|---------|
| `--min-rate <number>` | Minimum packets sent per second |
| `--max-rate <number>` | Maximum packets sent per second |

The rate applies to the **whole scan**, not to one host.

### Host timeout

| Option | Meaning |
|--------|---------|
| `--host-timeout <time>` | Maximum time to wait for a target. Good for slow hosts or slow connections |

### Summary

| Option | Explanation |
|--------|-------------|
| `-T<0-5>` | Timing template: paranoid (0), sneaky (1), polite (2), normal (3), aggressive (4), insane (5) |
| `--min-parallelism` / `--max-parallelism` | Minimum and maximum number of parallel probes |
| `--min-rate` / `--max-rate` | Minimum and maximum rate in packets per second |
| `--host-timeout` | Maximum time to wait for a target host |

---

## 6. Output: controlling what you see

### Verbosity (`-v`)

Long scans can take a long time to print anything. Verbose mode shows progress and extra information while the scan runs:

```bash
nmap -sS 192.168.139.1/24        # default output
nmap 192.168.139.1/24 -v         # verbose output
```

With `-v` you can follow Nmap through its stages: ARP ping scan, parallel DNS resolution, then the SYN stealth scan of each live host. It also reports discovered open ports as soon as they are found, and the raw packets sent and received.

| Option | Meaning |
|--------|---------|
| `-v` | Verbose output |
| `-vv`, `-vvvv` | More verbose: add more `v` letters |
| `-v2`, `-v4` | Set the verbosity level directly |

You can also press `v` while a scan is running to increase verbosity.

### Debugging (`-d`)

For even more detail, use debugging. Add more `d` letters or give the level directly. The maximum is `-d9`, which produces thousands of lines.

| Option | Meaning |
|--------|---------|
| `-d` | Debugging output |
| `-d9` | Maximum debugging level |

### Saving the scan report

| Option | Format |
|--------|--------|
| `-oN <filename>` | **Normal** output (human-friendly) |
| `-oX <filename>` | **XML** output |
| `-oG <filename>` | **Grepable** output, handy with `grep` and `awk` |
| `-oA <basename>` | **All** major formats at once |

```bash
nmap -sS 192.168.139.1 -oA gateway
ls
# gateway.gnmap  gateway.nmap  gateway.xml
```

`-oA` creates three files with the extensions `.nmap` (normal), `.xml` and `.gnmap` (grepable).

### Summary

| Option | Explanation |
|--------|-------------|
| `-v` | Verbosity level; for example `-vv` and `-v4` |
| `-d` | Debugging level; for example `-d` and `-d9` |
| `-oN` / `-oX` / `-oG` / `-oA` | Save as normal / XML / grepable / all formats |

---

## 7. Running Nmap with and without sudo

Run Nmap with `sudo` (or as root) to use all of its features. As a normal user it still works, but many features are unavailable.

| Run as | Default TCP scan |
|--------|------------------|
| `sudo` / root | **SYN scan** (`-sS`) |
| Normal user | **TCP connect scan** (`-sT`) |

Crafting some packets, such as a TCP SYN packet, needs root privileges. A normal user is limited to basic scans such as ICMP echo and TCP connect.

---

## 8. Worked example: scan, banner grab and port knocking

This example puts the options together and adds two helper tools.

### Step 1: default scan, then all ports

```bash
nmap TARGET_IP
nmap -p- TARGET_IP
```

The default scan finds the common open ports. The full scan also reveals a **filtered** port (a firewall rule is hiding it) that the default scan missed.

### Step 2: read the web page with `curl`

```bash
curl http://TARGET_IP
```

Fetches a web page in the terminal. In a browser, use right-click → **View Page Source**. Web interfaces often expose useful information, and developers may leave **comments and hints** in the source.

### Step 3: version detection on one port

```bash
nmap -sV -p 8080 TARGET_IP
```

`-sV` tells you *what* is running and its version, and `-p 8080` limits the scan to that port. An outdated version is a lead to check against vulnerability databases.

### Step 4: banner grabbing with `nc` (netcat)

```bash
nc TARGET_IP 3000
```

Instead of probing for versions, connect straight to the port and read what the service sends back, called its **banner**. Chatty services may reveal useful details. Press `Ctrl+C` to close the connection.

### Step 5: scan UDP

```bash
sudo nmap -sUVC -p 40311 TARGET_IP
```

| Flag | Meaning |
|------|---------|
| `-sU` | UDP scan mode |
| `-sV` | Service and version detection |
| `-sC` | Run Nmap's default scripts to help fingerprint the service |

`sudo` is needed for raw UDP probes. When the service replies, the port shows as `open` and Nmap prints the service's response, which may contain a hint.

### Step 6: port knocking

**Port knocking** is a firewall technique. A specific **sequence** of connection attempts to closed ports makes the firewall temporarily open a hidden port for your IP address. Think of an apartment where the owner only answers after three knocks in the right order.

Knock on the ports in exactly the right order with `&&`:

```bash
nmap -Pn -n -p 24 TARGET_IP && nmap -Pn -n -p 12 TARGET_IP && nmap -Pn -n -p 2026 TARGET_IP
```

- `&&` runs each command only after the previous one finishes, which keeps the order correct. If the ports arrive out of order, the knock fails and the port stays closed.
- `-Pn` skips host discovery and `-n` skips DNS resolution, so each scan finishes almost instantly. The knock must be completed within a short window, so slow scans can make it fail.

### Step 7: connect to the opened port

```bash
nmap -p 1225 TARGET_IP
nc TARGET_IP 1225
```

After a successful knock the port shows as `open`. Connect with `nc` to read what the service says.

---

## 9. Cheat sheet

### Host discovery

| Option | Meaning |
|--------|---------|
| `-sL` | List scan: list targets without scanning |
| `-sn` | Ping scan: host discovery only |
| `-PS[portlist]` / `-PA[portlist]` / `-PU[portlist]` | TCP SYN / TCP ACK / UDP discovery on given ports |
| `-Pn` | Treat all hosts as online |
| `-n` | No DNS resolution |

### Port scanning

| Option | Meaning |
|--------|---------|
| `-sT` | TCP connect scan: complete three-way handshake |
| `-sS` | TCP SYN scan: only the first step of the handshake |
| `-sU` | UDP scan |
| `-F` | Fast mode: 100 most common ports |
| `-p[range]` | Port range; `-p-` scans all ports |

### Service detection

| Option | Meaning |
|--------|---------|
| `-O` | OS detection |
| `-sV` | Service version detection |
| `-sC` | Default scripts |
| `-A` | OS detection, version detection and other additions |

### Timing

| Option | Meaning |
|--------|---------|
| `-T<0-5>` | Timing template: paranoid (0) to insane (5) |
| `--min-parallelism` / `--max-parallelism` | Minimum / maximum parallel probes |
| `--min-rate` / `--max-rate` | Minimum / maximum packets per second |
| `--host-timeout` | Maximum time to wait for a host |

### Output

| Option | Meaning |
|--------|---------|
| `-v` | Verbosity; `-vv`, `-v4` |
| `-d` | Debugging; `-d`, `-d9` |
| `-oN <file>` | Normal output |
| `-oX <file>` | XML output |
| `-oG <file>` | Grepable output |
| `-oA <basename>` | All major formats |

### Other tools used with Nmap

| Command | Meaning |
|---------|---------|
| `curl http://TARGET_IP` | Fetch a web page in the terminal |
| `nc TARGET_IP PORT` | Connect to a port and read the banner |

### Suggested workflow

1. Find live hosts: `nmap -sn NETWORK/24`
2. Default scan: `nmap TARGET_IP`
3. Scan all ports: `nmap -p- TARGET_IP`
4. Identify versions: `nmap -sV -p PORT TARGET_IP`
5. Check web pages and banners with `curl` and `nc`
6. Scan UDP when clues point to it: `sudo nmap -sUVC -p PORT TARGET_IP`
7. Slow down or speed up with `-T`, and save results with `-oA`
