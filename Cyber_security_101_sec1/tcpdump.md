# Tcpdump: The Basics

**Tcpdump** is a command-line tool that captures and displays network packets. This note is split into four sections for exam revision. Each command has a short explanation.

> Capturing live traffic needs `sudo` (or root). Reading a saved `.pcap` file does not.
> Capture only on networks you own or are allowed to monitor, such as TryHackMe labs.

## Contents

1. [Basic Packet Capture](#1-basic-packet-capture)
2. [Filtering Expressions](#2-filtering-expressions)
3. [Advanced Filtering](#3-advanced-filtering)
4. [Displaying Packets](#4-displaying-packets)
5. [Exam Cheat Sheet](#5-exam-cheat-sheet)

---

## 1. Basic Packet Capture

Running `tcpdump` with no options only proves it is installed. In real use you decide **where to listen**, **where to save** and **how to display** the packets.

### Choose the network interface (`-i`)

| Command | Explanation |
|---------|-------------|
| `ip address show` | List the network interfaces on the machine |
| `ip a s` | Short form of `ip address show` |
| `tcpdump -i INTERFACE` | Capture on one specific interface |
| `tcpdump -i any` | Capture on all interfaces |
| `tcpdump -i eth0` | Capture on `eth0` (wired Ethernet) |

An interface list normally shows `lo` (loopback) plus a network card such as `ens5`.

### Save and read capture files

| Command | Explanation |
|---------|-------------|
| `tcpdump -w FILE` | Write packets to a file instead of the screen. Use the `.pcap` extension, e.g. `data.pcap` |
| `tcpdump -r FILE` | Read packets back from a file |

- The saved file can be opened later in tools such as **Wireshark**.
- While using `-w` you will not see packets scroll on the screen.
- Reading a file is useful for studying a protocol or investigating an attack after it happened.

### Limit the number of packets (`-c`)

| Command | Explanation |
|---------|-------------|
| `tcpdump -c COUNT` | Stop after capturing `COUNT` packets |

Without `-c`, the capture runs until you press `Ctrl+C`.

### Do not resolve names (`-n`, `-nn`)

| Command | Explanation |
|---------|-------------|
| `tcpdump -n` | Do not resolve IP addresses to names (avoids DNS lookups, so it is faster) |
| `tcpdump -nn` | Do not resolve IP addresses **or** port numbers (e.g. show `80` instead of `http`) |

Example: capture 5 packets on `ens5` without name resolution:

```bash
sudo tcpdump -i ens5 -c 5 -n
```

At the end tcpdump prints: packets captured, packets received by filter, and packets dropped by kernel.

### Verbose output (`-v`, `-vv`, `-vvv`)

| Command | Explanation |
|---------|-------------|
| `tcpdump -v` | More detail: time to live, identification, total length and IP options |
| `tcpdump -vv` | Even more detail |
| `tcpdump -vvv` | Maximum detail |

For the full list of options, read the manual:

```bash
man tcpdump
```

### Summary of Section 1

| Command | Explanation |
|---------|-------------|
| `tcpdump -i INTERFACE` | Capture on a specific interface |
| `tcpdump -w FILE` | Write packets to a file |
| `tcpdump -r FILE` | Read packets from a file |
| `tcpdump -c COUNT` | Capture a set number of packets |
| `tcpdump -n` | Do not resolve IP addresses |
| `tcpdump -nn` | Do not resolve IP addresses or port numbers |
| `tcpdump -v` | Verbose output (add `-vv` or `-vvv` for more) |

### Examples

| Command | Explanation |
|---------|-------------|
| `tcpdump -i eth0 -c 50 -v` | Capture 50 packets on the wired interface and show them verbosely |
| `tcpdump -i wlo1 -w data.pcap` | Capture on the WiFi interface and save to `data.pcap` until `Ctrl+C` |
| `tcpdump -i any -nn` | Capture on all interfaces with no IP or port name resolution |

---

## 2. Filtering Expressions

Networks carry thousands of packets, so you must filter to see only what matters. A filter is placed **after** the options.

### Filter by host

| Command | Explanation |
|---------|-------------|
| `tcpdump host IP` | Packets to or from this IP address |
| `tcpdump host HOSTNAME` | Packets to or from this hostname |
| `tcpdump src host IP` | Packets **from** this source IP (or `src host HOSTNAME`) |
| `tcpdump dst host IP` | Packets **to** this destination IP (or `dst host HOSTNAME`) |

Example: capture all traffic with `example.com` and save it:

```bash
sudo tcpdump host example.com -w http.pcap
```

### Filter by port

| Command | Explanation |
|---------|-------------|
| `tcpdump port PORT_NUMBER` | Packets to or from this port |
| `tcpdump src port PORT_NUMBER` | Packets from this source port |
| `tcpdump dst port PORT_NUMBER` | Packets to this destination port |

Example: capture DNS traffic (DNS uses port 53 over UDP and TCP) without name resolution:

```bash
sudo tcpdump -i ens5 port 53 -n
```

The output shows DNS queries, for example an `A` query (IPv4 address) and an `AAAA` query (IPv6 address) for the same name.

### Filter by protocol

| Command | Explanation |
|---------|-------------|
| `tcpdump PROTOCOL` | Packets of one protocol. Valid names: `ip`, `ip6`, `tcp`, `udp`, `icmp`, `arp` |

Example: capture ICMP packets only. Echo request and reply are what `ping` produces, and "time exceeded" messages can come from `traceroute`:

```bash
sudo tcpdump -i ens5 icmp -n
```

Example: show only ARP packets from a saved file. ARP is how a host asks "who has this IP address?" to find a MAC address:

```bash
tcpdump -r traffic.pcap -n arp
```

### Logical operators

| Operator | Explanation | Example |
|----------|-------------|---------|
| `and` | Both conditions must be true | `tcpdump host 1.1.1.1 and tcp` captures TCP traffic with host 1.1.1.1 |
| `or` | Either condition is enough | `tcpdump udp or icmp` captures UDP or ICMP traffic |
| `not` | The condition must be false | `tcpdump not tcp` captures everything except TCP (UDP, ICMP, ARP...) |

### Summary of Section 2

| Command | Explanation |
|---------|-------------|
| `tcpdump host IP` / `tcpdump host HOSTNAME` | Filter by IP address or hostname |
| `tcpdump src host IP` | Filter by source host |
| `tcpdump dst host IP` | Filter by destination host |
| `tcpdump port PORT_NUMBER` | Filter by port |
| `tcpdump src port PORT_NUMBER` | Filter by source port |
| `tcpdump dst port PORT_NUMBER` | Filter by destination port |
| `tcpdump PROTOCOL` | Filter by protocol (`ip`, `ip6`, `icmp`...) |

### Examples

| Command | Explanation |
|---------|-------------|
| `tcpdump -i any tcp port 22` | All interfaces, TCP traffic on port 22 (SSH) |
| `tcpdump -i wlo1 udp port 123` | WiFi interface, UDP traffic on port 123 (NTP, network time) |
| `tcpdump -i eth0 host example.com and tcp port 443 -w https.pcap` | Wired interface, HTTPS traffic with `example.com`, saved to `https.pcap` |

### Working with a saved capture (`traffic.pcap`)

| Command | Explanation |
|---------|-------------|
| `tcpdump -r traffic.pcap -c 5 -n` | Show the first 5 packets of the file without resolving IPs |
| `tcpdump -r traffic.pcap src host 192.168.124.1 -n \| wc` | Count the packets from one source. `wc` counts lines; the first number is the packet count |

---

## 3. Advanced Filtering

### Filter by packet length

| Command | Explanation |
|---------|-------------|
| `tcpdump greater LENGTH` | Packets with length **greater than or equal to** `LENGTH` |
| `tcpdump less LENGTH` | Packets with length **less than or equal to** `LENGTH` |

```bash
tcpdump -r traffic.pcap -n greater 15000   # packets of 15000 bytes or more
tcpdump -r traffic.pcap -n less 60         # short packets
```

- Use the words `greater` and `less`, not the symbols `>` and `<`.
- Put them **after** the file name.
- If a filter contains brackets or symbols (such as the TCP flag filters below), **wrap the whole filter in quotes**. Single or double quotes both work.
- Learn more in the manual: `man pcap-filter`

### Binary operations

A TCP flag is one bit inside a byte. Tcpdump tests it by combining the byte with a **mask**, like covering all light switches except the one you care about.

**`&` (AND)** returns 1 only when both inputs are 1.

| Input 1 | Input 2 | Input 1 & Input 2 |
|---------|---------|-------------------|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**`|` (OR)** returns 1 unless both inputs are 0.

| Input 1 | Input 2 | Input 1 \| Input 2 |
|---------|---------|--------------------|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

**`!` (NOT)** inverts one bit.

| Input 1 | ! Input 1 |
|---------|-----------|
| 0 | 1 |
| 1 | 0 |

### Header bytes: `proto[expr:size]`

Tcpdump can filter on the contents of any byte in a protocol header.

| Part | Meaning |
|------|---------|
| `proto` | The protocol: `arp`, `ether`, `icmp`, `ip`, `ip6`, `tcp`, `udp` |
| `expr` | Byte offset, where `0` is the first byte |
| `size` | Number of bytes to read: 1, 2 or 4 (optional, default is 1) |

Two examples from the `pcap-filter` manual (you do not need to master them):

| Filter | Explanation |
|--------|-------------|
| `ether[0] & 1 != 0` | Takes the first byte of the Ethernet header and tests its lowest bit. True for packets sent to a **multicast** address |
| `ip[0] & 0xf != 5` | Takes the first byte of the IP header and checks the header length. True for **IP packets that have options** |

### Filter by TCP flags: `tcp[tcpflags]`

`tcp[tcpflags]` refers to the TCP flags field. Flags you can compare with:

| Flag name | Meaning |
|-----------|---------|
| `tcp-syn` | SYN (Synchronize) |
| `tcp-ack` | ACK (Acknowledge) |
| `tcp-fin` | FIN (Finish) |
| `tcp-rst` | RST (Reset) |
| `tcp-push` | PUSH |

| Command | Explanation |
|---------|-------------|
| `tcpdump "tcp[tcpflags] == tcp-syn"` | Packets with **only** the SYN flag set; all other flags unset |
| `tcpdump "tcp[tcpflags] & tcp-syn != 0"` | Packets with **at least** the SYN flag set |
| `tcpdump "tcp[tcpflags] & (tcp-syn\|tcp-ack) != 0"` | Packets with **at least** SYN **or** ACK set |

Remember: `==` means *exactly these flags*, while `& flag != 0` means *this flag is set, others may be too*. You can write your own filters in the same pattern.

---

## 4. Displaying Packets

These options change how each packet is printed. The examples read a small file, `TwoPackets.pcap`.

| Option | Explanation |
|--------|-------------|
| `-q` | Quick output: brief packet information |
| `-e` | Print the link-level header (MAC addresses) |
| `-A` | Show packet data as ASCII text |
| `-xx` | Show packet data in hexadecimal |
| `-X` | Show packet headers and data in both hex and ASCII |

### Default output

```bash
tcpdump -r TwoPackets.pcap
```

Shows timestamp, IPs, ports, TCP flags, sequence and acknowledgement numbers, window size and options.

### Brief output (`-q`)

```bash
tcpdump -r TwoPackets.pcap -q
```

Shows only the timestamp, source and destination IP and port, and the protocol and length (e.g. `tcp 25`).

### Link-level header (`-e`)

```bash
tcpdump -r TwoPackets.pcap -e
```

Adds the source and destination **MAC addresses** and the ethertype (e.g. IPv4). Helpful when learning ARP or DHCP, or when tracking the source of unusual packets.

Example used to find who sent an ARP request:

```bash
tcpdump -r traffic.pcap -n -e arp
```

### ASCII output (`-A`)

```bash
tcpdump -r TwoPackets.pcap -A
```

Prints the packet bytes as readable characters. It works well for plain-text content, but not for encrypted, compressed or non-English data.

### Hexadecimal output (`-xx`)

```bash
tcpdump -r TwoPackets.pcap -xx
```

Prints every byte (octet) as two hex digits, regardless of content. One hex digit equals 4 bits. You can inspect the IP and TCP headers and the payload.

### Hex and ASCII together (`-X`)

```bash
tcpdump -r TwoPackets.pcap -X
```

Shows hex on the left and the matching ASCII on the right, which makes it the most useful option for inspecting a packet.

### Summary of Section 4

| Command | Explanation |
|---------|-------------|
| `tcpdump -q` | Quick and quiet: brief packet information |
| `tcpdump -e` | Include MAC addresses |
| `tcpdump -A` | Print packets as ASCII |
| `tcpdump -xx` | Display packets in hexadecimal |
| `tcpdump -X` | Show packets in both hexadecimal and ASCII |

---

## 5. Exam Cheat Sheet

### Options

| Option | Meaning |
|--------|---------|
| `-i IFACE` / `-i any` | Interface to listen on / all interfaces |
| `-w FILE` | Write to file |
| `-r FILE` | Read from file |
| `-c N` | Stop after N packets |
| `-n` / `-nn` | No IP resolution / no IP or port resolution |
| `-v` `-vv` `-vvv` | More verbose |
| `-q` | Brief output |
| `-e` | Show MAC addresses |
| `-A` | ASCII |
| `-xx` | Hex |
| `-X` | Hex and ASCII |

### Filters

| Filter | Meaning |
|--------|---------|
| `host IP` / `src host IP` / `dst host IP` | By host |
| `port N` / `src port N` / `dst port N` | By port |
| `ip` `ip6` `tcp` `udp` `icmp` `arp` | By protocol |
| `greater N` / `less N` | By packet length |
| `and` `or` `not` | Combine filters |
| `"tcp[tcpflags] == tcp-syn"` | Only SYN set |
| `"tcp[tcpflags] & tcp-syn != 0"` | SYN set (others allowed) |
| `"tcp[tcpflags] & (tcp-syn\|tcp-ack) != 0"` | SYN or ACK set |

### Remember

- Live capture needs `sudo`; reading a file does not.
- Options go first, filters last. Filters with symbols need quotes.
- `-n` speeds up output because it skips DNS lookups.
- `wc` after a pipe counts the matching packets.
