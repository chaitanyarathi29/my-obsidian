---
tags: [metasploit, moc]
---
# Metasploit

Back to [[00 Home]]

> The most widely used exploitation framework. Covers **every phase of a pentest**, from info gathering to post-exploitation. Also used for vuln research and exploit development.

## Two versions
| Version | Notes |
|---|---|
| **Metasploit Pro** | Commercial, GUI, automates tasks |
| **Metasploit Framework** | Open source, command line. **The one we use** |

## Main components
- **msfconsole**: main CLI → [[msfconsole]]
- **Modules**: exploits, scanners, payloads… → [[Modules]]
- **Tools**: standalone, e.g. `msfvenom` → [[msfvenom]] (also `pattern_create`/`pattern_offset` for exploit dev)

## Map of notes
**Foundations** — [[Vulnerability, Exploit, Payload]] · [[Modules]]
**Console** — [[msfconsole]] · [[msfconsole Cheat Sheet]]
**Recon** — [[Scanning]] · [[Database]]
**Attack** — [[Exploitation and Payloads]] · [[msfvenom]]

## Big picture: typical engagement
```
1. Recon      db_nmap → hosts/services        [[Database]] [[Scanning]]
2. Enumerate  auxiliary scanners (smb_version, vnc_login…)
3. Exploit    use exploit → set → run         [[Exploitation and Payloads]]
   (or)       msfvenom + multi/handler        [[msfvenom]]
4. Session    shell / meterpreter
5. Post       post/ modules (need SESSION)
```

## Open questions
-
