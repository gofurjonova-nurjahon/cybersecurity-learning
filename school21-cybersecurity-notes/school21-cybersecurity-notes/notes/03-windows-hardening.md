# 03 — Windows Security Hardening

## What I learned
How to secure a standalone Windows machine using built-in tools.

## Key concepts

### Local Group Policy (`gpedit.msc`)
Settings I worked with:
- **Password policy:** minimum length, complexity, maximum age
- **Account lockout:** lock after several failed attempts (stops brute force)
- **Audit policy:** log logon events so attacks are visible in Event Viewer
- **User rights:** restrict who can log on locally or remotely

> In a domain, the same settings are pushed centrally with GPOs from Active Directory.

### BitLocker
- Full-disk encryption: protects data if the device is lost or stolen.
- Uses the **TPM** chip; the **recovery key** must be stored safely.
```powershell
Get-BitLockerVolume
manage-bde -status
```

### Windows Firewall with PowerShell
```powershell
Get-NetFirewallProfile | Select Name, Enabled
New-NetFirewallRule -DisplayName "Block Telnet" -Direction Inbound `
  -Protocol TCP -LocalPort 23 -Action Block
Get-NetFirewallRule -Enabled True | Select DisplayName, Direction, Action
```

### Useful security event IDs
| ID | Meaning |
|----|---------|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4740 | Account locked out |

## Takeaways
- Windows has strong built-in security when it's configured properly.
- PowerShell makes hardening repeatable and scriptable.
