# Wireshark Packet Details

Wireshark's packet details pane shows each packet in layers, matching the OSI model.

| Layer | Section in Wireshark | What it shows |
|-------|----------------------|---------------|
| 1 | **Frame** | Which frame or packet you are viewing, plus physical-layer details |
| 2 | **Source [MAC]** | Source and destination MAC addresses (Data Link layer) |
| 3 | **Source [IP]** | Source and destination IPv4 addresses (Network layer) |
| 4 | **Protocol** | TCP or UDP details and source and destination ports (Transport layer) |
| 4 | **Protocol Errors** | Continuation of layer 4: TCP segments that had to be reassembled |
| 5 | **Application Protocol** | Details of the protocol in use, such as HTTP, FTP or SMB (Application layer) |
| 5 | **Application Data** | Continuation of layer 5: the application-specific data |

Related note: [Tcpdump: The Basics](tcpdump.md) for capturing packets on the command line.
