---
tags: [metasploit]
---
# Metasploit Modules

Back to [[Metasploit]]

A module is a small component that does **one task** (exploit a vuln, scan, brute force…).
Location on disk (AttackBox): `/opt/metasploit-framework/embedded/framework/modules`

## The 7 types
| Type | What it does | Remember |
|---|---|---|
| **Auxiliary** | Supporting work: scanners, crawlers, fuzzers, sniffers, dos | No payload, does not exploit |
| **Encoders** | Encode the exploit/payload so **signature-based** AV might miss it | Low success rate. Not real evasion |
| **Evasion** | Actually *try* to evade AV (e.g. Windows Defender, AppLocker) | Only `windows/` for now |
| **Exploits** | Organized by target OS (windows, linux, multi…) | Uses the vuln |
| **NOPs** | Do nothing (`0x90` on x86 = 1 idle cycle) | Padding for consistent payload size |
| **Payloads** | Code that runs on the target | See below |
| **Post** | Post-exploitation (gather, enumerate…) | Needs an existing **SESSION** |

## Payload subfolders
- **Singles (inline)**: self-contained. Do not download anything else (add user, launch notepad)
- **Stagers**: set up the connection channel, then pull down the stage
- **Stages**: the big part, downloaded by the stager
- **Adapters**: wrap a single payload in another format (e.g. one PowerShell command)

**Why staged?** The first thing sent is small, and the large payload comes over afterwards.

## 🔑 Single vs staged: read the name
```
generic/shell_reverse_tcp        →  _  = SINGLE (inline)
windows/x64/shell/reverse_tcp    →  /  = STAGED
```
**Underscore = single · Slash = staged**
