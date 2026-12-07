# 02 — Linux Security

## What I learned
How to harden a Linux server: users, SSH, firewall, and automating checks with Bash.

## Key concepts

### User hardening
- Strong password policy (`/etc/login.defs`, `pam_pwquality`)
- Lock unused accounts, remove unnecessary sudo rights
```bash
sudo passwd -l olduser          # lock account
sudo chage -M 90 alice          # password expires every 90 days
sudo grep -E ':0:' /etc/passwd  # find accounts with UID 0
```

### SSH hardening (`/etc/ssh/sshd_config`)
```
PermitRootLogin no
PasswordAuthentication no      # use keys instead
MaxAuthTries 3
AllowUsers alice
```
```bash
ssh-keygen -t ed25519
ssh-copy-id alice@server
sudo systemctl restart ssh
```

### Firewall with iptables
Default-deny, then allow only what's needed:
```bash
sudo iptables -P INPUT DROP
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -L -v -n
```

### Bash automation
Scripts are useful for repeatable checks, e.g. listing failed SSH logins:
```bash
#!/bin/bash
# Top IPs with failed SSH logins
grep "Failed password" /var/log/auth.log \
  | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head
```

## Takeaways
- Hardening = reducing attack surface: fewer users, fewer open ports, fewer privileges.
- Logs (`/var/log/auth.log`) are the first place to look for attacks.
