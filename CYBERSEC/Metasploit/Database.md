---
tags: [metasploit]
---
# Metasploit Database

Back to [[Metasploit]]

Uses **PostgreSQL**. Keeps hosts, services and scan results so you don't juggle IPs by hand — handy on engagements with **many targets**. Already set up on the AttackBox.

## One-time setup (Kali / own install)
```
systemctl start postgresql
sudo -u postgres msfdb init     # must NOT run as root
sudo -u postgres msfdb delete   # to reset
```
`db_status` inside msfconsole → check it's connected.

## Workspaces (isolate projects)
```
workspace                 # list (* = current)
workspace -a tryhackme    # add
workspace tryhackme       # switch
workspace -d name         # delete
workspace -r old new      # rename
```

## Key db commands
| Command | Does |
|---|---|
| `db_nmap <args>` | Run Nmap, save results |
| `hosts` | List discovered hosts |
| `services` | List discovered services |
| `services -S netbios` | Search services by name |
| `hosts -R` | 🔑 Fill **RHOSTS** from the DB (all saved hosts) |
| `loot` / `notes` / `vulns` | Stored loot / notes / vulns |
| `db_export` / `db_import` | Save / load results |

## 🔁 Typical DB workflow
```
db_nmap -sV -p- <target>        # discover + save
services                        # review what's open
use auxiliary/scanner/smb/smb_ms17_010
hosts -R                        # auto-set RHOSTS
run
```
