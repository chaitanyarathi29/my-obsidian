---
tags: [metasploit]
---
# msfconsole

Back to [[Metasploit]] · Quick list: [[msfconsole Cheat Sheet]]

## Basics
- Launch with `msfconsole`. The prompt becomes `msf6 >`
- Works like a shell: Linux commands run (`ls`, `ping -c 1`, `clear`), but **no output redirection** (`help > x.txt` ❌)
- `help [cmd]`, `history`, **Tab completion** all work

## The 5 prompts (always check where you are!)
| Prompt | Where you are |
|---|---|
| `root@ip:~#` | Normal Linux shell. No msf commands |
| `msf6 >` | msfconsole, no module selected |
| `msf6 exploit(windows/smb/ms17_010_eternalblue) >` | **Context**: a module is selected, so you can `set` and `run` |
| `meterpreter >` | Meterpreter agent running on the target |
| `C:\Windows\system32>` | Raw shell on the target |

## Context
- `use <module>` sets the context. It does **not** "cd into a folder"
- Settings made with `set` **live only inside that module**. Switching modules loses them, unless you use `setg`
- `back` leaves the context
- `show options` lists **module options + payload options + target**. The output depends on the module (a post module mostly needs `SESSION`)
- `show payloads` (inside an exploit) lists *compatible* payloads. At `msf6 >`, `show` lists everything
- `info` gives author, CVEs, description and rank. It is **not** help

## Search
```
search ms17-010
search type:auxiliary telnet
search cve:2009 type:exploit
```
- Columns: `# | Name | Disclosure Date | Rank | Check | Description`
- `use 2` picks a module by its result number
- **Check = Yes** means the module supports `check` (test for the vuln without exploiting)

### Exploit ranks (best → worst)
Excellent → Great → Good → Normal → Average → Low → Manual
⚠️ The rank only describes reliability. A low-ranked exploit can work fine, and an excellent one can still crash the target.

## Parameters
`set PARAM VALUE` · `unset PARAM` · `unset all` · `setg` / `unsetg` = **global** (lasts until you exit msf)

| Param | Meaning |
|---|---|
| **RHOSTS** | Target IP(s): single IP, CIDR `/24`, range `x-y`, or `file:/path.txt` |
| **RPORT** | Port of the vulnerable service on the target (check the default! 80 vs 8080) |
| **PAYLOAD** | Payload to use with the exploit |
| **LHOST** | **Your** (attacker) IP |
| **LPORT** | Your port for the reverse shell to call back to (any free port) |
| **SESSION** | Session ID, used by post modules |

🧠 **R = Remote (target) · L = Local (you)**

## Running
- `exploit` = `run` (`run` exists because "exploit" sounds odd for a scanner)
- `exploit -z` runs it and **backgrounds the session** as soon as it opens
- `check` tests whether the target is vulnerable, without exploiting (if supported)

## Sessions
A session is the communication channel to the target after a successful exploit.
- `background` or `Ctrl+Z` backgrounds the session (from meterpreter)
- `sessions` lists sessions (works from any prompt)
- `sessions -i 2` interacts with session 2

## Example used: EternalBlue (MS17-010)
`exploit/windows/smb/ms17_010_eternalblue`: SMBv1 bug, port **445**, NSA-made, leaked by Shadow Brokers (Apr 2017), used by **WannaCry** (May 2017).
The default payload is `windows/x64/meterpreter/reverse_tcp`. Scanner for it: `auxiliary/scanner/smb/smb_ms17_010`.
