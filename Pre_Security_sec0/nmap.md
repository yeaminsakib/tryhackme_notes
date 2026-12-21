# Nmap Port Scanning

**Nmap** (Network Mapper) is the standard tool for port scanning. It sends packets to a target's ports and reads the replies to decide whether each port is open, closed or filtered.

Think of a building with many doors: you knock on each one, and if someone answers, that port is open.

> Use Nmap only on systems you own or have permission to test, such as TryHackMe labs. Replace `TARGET_IP` with the machine's IP address.

## Port states

| State | Meaning |
|-------|---------|
| `open` | A service is listening and answered |
| `closed` | The port replied, but nothing is listening |
| `filtered` | No reply, usually because a firewall is blocking it |

## Nmap commands

| # | Command | What it does |
|---|---------|--------------|
| 1 | `nmap TARGET_IP` | Default scan of the 1000 most common TCP ports |
| 2 | `nmap -p- TARGET_IP` | Scan all 65535 TCP ports (slower) |
| 3 | `nmap -sV -p 8080 TARGET_IP` | Detect the service name and version on port 8080 |
| 4 | `sudo nmap -sUVC -p 40311 TARGET_IP` | UDP scan with version detection and default scripts on port 40311 |
| 5 | `nmap -Pn -n -p 24 TARGET_IP` | Quick scan of one port, with no host check and no DNS lookup |
| 6 | `nmap -p 1225 TARGET_IP` | Check whether a single port is open |

### 1. Default scan

```bash
nmap TARGET_IP
```

Scans the top 1000 TCP ports and shows the open ones with Nmap's best guess of the service. The guess comes from the port number only, so it can be wrong and does not show software versions.

### 2. Full port scan

```bash
nmap -p- TARGET_IP
```

`-p-` means "all ports". It takes longer, but it finds services hiding on unusual ports and shows `filtered` ports that the default scan can miss.

### 3. Service and version detection

```bash
nmap -sV -p 8080 TARGET_IP
```

| Flag | Meaning |
|------|---------|
| `-sV` | Probe the port to find the real service name and version |
| `-p 8080` | Scan only port 8080 |

Version numbers matter: an old version may have known vulnerabilities you can look up.

### 4. UDP scan

```bash
sudo nmap -sUVC -p 40311 TARGET_IP
```

UDP has no handshake. If nothing replies, Nmap cannot tell whether the port is open or silent, so UDP scans are slower and less certain than TCP. They need `sudo` because they use raw packets.

| Flag | Meaning |
|------|---------|
| `-sU` | UDP scan |
| `-sV` | Service and version detection |
| `-sC` | Run Nmap's default scripts to learn more about the service |

### 5. Fast single-port scan

```bash
nmap -Pn -n -p 24 TARGET_IP
```

| Flag | Meaning |
|------|---------|
| `-Pn` | Skip the "is the host up?" check and treat it as online |
| `-n` | Skip DNS lookups so the scan finishes quickly |
| `-p 24` | Scan only port 24 |

### 6. Check one port

```bash
nmap -p 1225 TARGET_IP
```

Useful to confirm that a specific port is open, for example after a firewall change.

## Port knocking

Some firewalls hide a port until you "knock" on a secret sequence of closed ports, in the right order. Once the pattern is seen, the firewall opens the hidden port for your IP address.

Scan the ports one after another, in order, with `&&`:

```bash
nmap -Pn -n -p 24 TARGET_IP && nmap -Pn -n -p 12 TARGET_IP && nmap -Pn -n -p 2026 TARGET_IP
```

- `&&` runs the next command only after the previous one finishes, which keeps the order correct.
- `-Pn -n` keep each scan fast. If the scans are slow, the knock can time out and fail.
- Afterwards, check the hidden port with `nmap -p 1225 TARGET_IP`.

## Other useful commands

### `curl` - read a web page

```bash
curl http://TARGET_IP
```

Fetches a web page in the terminal. In a browser, use right-click → **View Page Source**. Web pages sometimes contain useful comments and hints.

### `nc` (netcat) - banner grabbing

```bash
nc TARGET_IP 3000
nc TARGET_IP 1225
```

Connects directly to a port and shows what the service sends back, called its **banner**. Press `Ctrl+C` to close the connection.

## Quick reference

| Flag | Meaning |
|------|---------|
| `-p 80` | Scan a specific port |
| `-p-` | Scan all 65535 ports |
| `-sV` | Detect service versions |
| `-sU` | UDP scan |
| `-sC` | Run default scripts |
| `-Pn` | Skip host discovery |
| `-n` | No DNS resolution |

## Suggested workflow

1. Run a default scan: `nmap TARGET_IP`
2. Scan all ports: `nmap -p- TARGET_IP`
3. Identify versions on interesting ports: `nmap -sV -p PORT TARGET_IP`
4. Look at web pages and banners with `curl` and `nc`
5. Scan UDP if the clues point to it: `sudo nmap -sUVC -p PORT TARGET_IP`
6. Follow any port-knocking sequence, then re-scan the newly opened port
