# 01 — Linux Administration & Networking

## What I learned
Core Linux system administration and how traffic moves between machines in a multi-VM network.

## Key concepts

### Users & permissions
- Every file has an **owner**, a **group** and **permissions** (read / write / execute).
- Principle of least privilege: give users only what they need.

```bash
sudo useradd -m alice          # create user with home dir
sudo usermod -aG sudo alice    # add to sudo group
chmod 640 file.txt             # rw- r-- ---
chown alice:devs file.txt      # change owner and group
```

### Networking basics
```bash
ip a                     # show interfaces and IPs
ip route                 # show routing table
ping -c 4 10.0.0.1       # test connectivity
ss -tulnp                # listening ports and processes
```

### Static routing
- A router (or Linux host with IP forwarding) needs a route to every network it doesn't directly touch.
```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo ip route add 192.168.2.0/24 via 10.0.0.2
```
- Persistent configuration goes in netplan (Ubuntu) or `/etc/network/interfaces`.

### SSH tunneling
| Type | Command | Use |
|------|---------|-----|
| Local forward | `ssh -L 8080:target:80 user@jump` | Reach an internal service from my machine |
| Remote forward | `ssh -R 9000:localhost:22 user@server` | Expose my service to a remote host |
| Dynamic (SOCKS) | `ssh -D 1080 user@jump` | Route traffic through a jump host |

🔐 **Security angle:** attackers use tunnels to pivot into internal networks, so defenders watch for unusual SSH forwarding.

## Takeaways
- Most "network doesn't work" problems are routing or IP configuration.
- SSH is a powerful admin tool, and powerful for attackers too.
