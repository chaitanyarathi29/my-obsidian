---
tags: [metasploit, cheatsheet]
---
# msfconsole Cheat Sheet

Back to [[Metasploit]] · Details: [[msfconsole]]

| Command | Does |
|---|---|
| `msfconsole` | Start the console |
| `help [cmd]` | Help |
| `history` | Commands you typed earlier |
| `search <term>` / `search type:auxiliary <x>` | Find modules |
| `use <path>` / `use <#>` | Select a module (enter its context) |
| `info` | Module details |
| `show options` | Required and optional params |
| `show payloads` | Compatible payloads |
| `set X val` / `setg X val` | Set a param (module / global) |
| `unset X` / `unset all` / `unsetg X` | Clear params |
| `check` | Is the target vulnerable? (no exploit) |
| `run` / `exploit` | Launch |
| `exploit -z` | Launch and background the session |
| `back` | Leave the module |
| `background` / `Ctrl+Z` | Background a session |
| `sessions` | List sessions |
| `sessions -i N` | Interact with session N |

## Typical flow
```
search <vuln>
use <#>
show options
set RHOSTS <target>
set LHOST <me>
check
run
```
