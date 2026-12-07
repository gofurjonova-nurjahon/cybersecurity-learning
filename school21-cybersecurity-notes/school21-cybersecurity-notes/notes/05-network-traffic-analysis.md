# 05 — Network Security & Traffic Analysis

## What I learned
How to read network traffic in Wireshark, spot suspicious activity like reverse shells, and craft packets with Scapy.

## Wireshark essentials

### Useful display filters
```
ip.addr == 10.0.0.5          # traffic to/from a host
tcp.port == 445              # SMB
smb2                         # SMB2 protocol only
tcp.flags.syn == 1 && tcp.flags.ack == 0   # connection attempts (scans)
http.request                 # HTTP requests
```

### Handy features
- **Follow → TCP Stream:** read a whole conversation as text
- **Statistics → Conversations:** who talks to whom, and how much
- **File → Export Objects → SMB/HTTP:** extract transferred files

## SMB (port 445)
- Windows file-sharing protocol.
- 🔐 Things to watch: file transfers, authentication attempts, access to admin shares (`C$`, `ADMIN$`), which often signal lateral movement.

## Reverse shells
- **Normal shell:** attacker connects *to* the victim.
- **Reverse shell:** the victim connects *out* to the attacker, which bypasses inbound firewall rules.

**How to spot one in traffic:**
- An internal host opens an outbound connection to an unusual IP or port (e.g. 4444)
- The TCP stream contains plain-text shell commands (`whoami`, `ipconfig`, `dir`)
- A long-lived session with small, interactive packets

## Scapy (packet crafting in Python)
```python
from scapy.all import IP, TCP, ICMP, sr1, rdpcap

# Send a ping
reply = sr1(IP(dst="10.0.0.1")/ICMP(), timeout=2)

# SYN to a port
resp = sr1(IP(dst="10.0.0.1")/TCP(dport=80, flags="S"), timeout=2)

# Read a capture
packets = rdpcap("capture.pcap")
print(len(packets))
```

## Takeaways
- Traffic doesn't lie: even if logs are deleted, network captures show what happened.
- Outbound connections deserve as much attention as inbound ones.
