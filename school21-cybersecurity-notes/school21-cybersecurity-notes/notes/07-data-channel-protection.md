# 07 — Data Channel Protection

## What I learned
How to protect data in transit with TLS and VPNs, and how certificates (PKI) make that trust work.

## Why protect the channel?
Unencrypted traffic can be read or modified by anyone on the path (man-in-the-middle). Encryption gives:
- **Confidentiality:** nobody can read it
- **Integrity:** nobody can change it unnoticed
- **Authentication:** you're talking to the real server

## TLS with nginx
- HTTPS = HTTP inside TLS.
- The server proves its identity with a **certificate** signed by a trusted **CA**.
```nginx
server {
    listen 443 ssl;
    ssl_certificate     /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;
}
```
**Checking it in Wireshark:** plain HTTP shows readable content; HTTPS shows only the TLS handshake and encrypted "Application Data".

## PKI basics
| Term | Meaning |
|------|---------|
| **CA** | Certificate Authority: signs and vouches for certificates |
| **Root certificate** | The CA's own certificate, trusted by clients |
| **Certificate** | Public key + identity, signed by a CA |
| **Private key** | Secret; never shared or committed to Git |

```bash
openssl x509 -in server.crt -text -noout   # inspect a certificate
```

## VPN
- Creates an encrypted tunnel between a user (or office) and the network.
- **OpenVPN (SSL VPN):** uses TLS and certificates for both server and client.
```bash
sudo openvpn --config client.ovpn
ip a          # a tun0 interface appears when connected
```
- **VPN gateways** (enterprise appliances) provide remote access for many users. In some countries they must use nationally certified cryptography (GOST algorithms in Russia/CIS).

## Takeaways
- TLS protects one application; a VPN protects all traffic through the tunnel.
- Certificate management is the hard part: expired or leaked keys break security.
