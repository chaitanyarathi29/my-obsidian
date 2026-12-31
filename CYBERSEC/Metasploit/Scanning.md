---
tags: [metasploit]
---
# Scanning with Metasploit

Back to [[Metasploit]]

Finding vulns depends on how well you **scan and fingerprint** the target. Better recon → more modules Metasploit can offer you. Most scanners are **auxiliary** modules.

## Port scanning
`search portscan` lists the modules. Common one: `auxiliary/scanner/portscan/tcp`.

Options: `RHOSTS`, `PORTS`, `THREADS` (more = faster), `CONCURRENCY` (hosts at once).

⚠️ **Metasploit vs Nmap defaults:** msf scans ports **1–10000**; Nmap's default scans the **1000 most used** ports. Not the same thing.

> 🧠 Metasploit is **not** the fastest scanner. For speed, use Nmap. But its scanners integrate with the database.

## Nmap inside msfconsole
- `nmap -sS 10.10.12.229` → runs Nmap, **output NOT saved**
- `db_nmap -sV -p- 10.10.12.229` → runs Nmap and **saves results to the DB** ← prefer this. See [[Database]]

## Service-specific scanners
| Module | Finds |
|---|---|
| `scanner/discovery/udp_sweep` | Quick UDP services (DNS, NetBIOS). Not exhaustive |
| `scanner/smb/smb_version` | Windows/SMB version, hostname, workgroup |
| `scanner/smb/smb_enumshares` | Shared folders |
| `scanner/vnc/vnc_login` | Brute-force VNC creds (wordlist) |

**Don't skip "exotic" services like NetBIOS.** The NetBIOS/hostname can reveal a machine's **role** (CORP-DC, SALES, DEVOPS…) and open shares may have weak/blank passwords.

## 🍏 Low-hanging fruit to look for
| Service | Why it's juicy |
|---|---|
| **HTTP** | Web app → SQLi, RCE |
| **FTP** | Anonymous login, interesting files |
| **SMB** | MS17-010 and friends |
| **SSH** | Default / guessable creds |
| **RDP** | BlueKeep, weak creds = desktop access |
