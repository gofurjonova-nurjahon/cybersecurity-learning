# 08 — Digital Forensics: Windows Registry

## What I learned
How to investigate user activity on a Windows machine using registry artifacts.

## What is the registry?
A database of Windows settings, and a goldmine for investigators: it records what users ran, opened and connected.

## Main hives
| Hive | File location | Contains |
|------|---------------|----------|
| SYSTEM | `C:\Windows\System32\config\SYSTEM` | Services, USB devices, timezone |
| SOFTWARE | `...\config\SOFTWARE` | Installed programs |
| SAM | `...\config\SAM` | Local user accounts |
| NTUSER.DAT | `C:\Users\<user>\NTUSER.DAT` | That user's activity |

## Key artifacts

### UserAssist
- Location: `NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist`
- Records **programs the user launched via the GUI**, with run count and last run time.
- Names are **ROT13-encoded**: `Pzq.rkr` → `Cmd.exe`.

### Other useful keys
- **RecentDocs:** recently opened files
- **Run / RunOnce:** programs that start automatically (persistence!)
- **USBSTOR:** USB devices that were plugged in
- Application keys (e.g. archivers) can show recently used archives and paths

## Example investigation logic
1. User ran an archive tool → UserAssist
2. Archive tool history shows which files were packed → app registry keys
3. A credential-dumping tool name appears in execution artifacts → suspicious
4. Build a **timeline** to tell the story

🔐 **Example threat:** tools like **KeeFarce** extract passwords from a running KeePass database. Seeing them in execution artifacts is a strong sign of credential theft.

## Tools
`Registry Explorer` · `RegRipper` · `CyberChef` (ROT13 decoding) · `Eric Zimmerman's tools`

## Takeaways
- Attackers can delete files, but registry traces often remain.
- Forensics is about connecting small artifacts into a timeline.
