---
name: grille-powershell
description: "Use when running PowerShell cmdlets or pipeline expressions on Windows via Grille ps_run. WHEN: 'run Get-Process', 'run PowerShell', 'run cmdlet', 'Test-NetConnection', 'ps_run'. DO NOT USE WHEN: 'run cargo', 'run git', 'run npm' (use grille-process); 'list services', 'start service', 'stop service' (use grille-services)."
---

## Overview

This skill covers `ps_run` — Grille's PowerShell execution tool. Apply it when Claude needs to run PowerShell cmdlets for system inspection, network testing, data formatting, or object pipeline operations that are not available as direct Win32 tools.

`ps_run` uses PowerShell 7 if it is installed (MSI or Microsoft Store package), otherwise Windows PowerShell 5.1. It enforces Constrained Language Mode (CLM) by default and an exact-name cmdlet allowlist per role. It reduces risk but is not a containment boundary: an allowed cmdlet runs with the user's own rights, and `fs_allowed_paths` does not apply to it. Prefer Grille's own tool whenever one exists.

## Tools

- `ps_run` — Execute a PowerShell cmdlet or pipeline. Parameter `command`; optional `timeout_seconds` (default 60, max 300). Every command in it must be on `allow_cmdlets` in `[roles.<name>.powershell]`.

## Patterns

**What is allowed:** exact cmdlet names listed in `allow_cmdlets`. `"Get-*"` matches nothing; `"*"` alone means all. These are allowed in every role without listing: `Select-Object`, `Where-Object`, `ForEach-Object`, `Sort-Object`, `Group-Object`, `Measure-Object`, `Format-Table`, `Format-List`, `Format-Wide`, `Out-String`, `Write-Output`, `ConvertTo-Json`.

A good starting list: `Get-Date`, `Get-Process`, `Get-NetRoute`, `Test-Path`, `Test-NetConnection` (the network ones need `approved_modules = ["NetTCPIP"]`).

**Read-only inspection — the primary use case:**
```
grille:ps_run
  command="Get-Process | Where-Object { $_.CPU -gt 10 } | Select-Object Name, CPU, Id"
```

**Network connectivity check:**
```
grille:ps_run
  command="Test-NetConnection -ComputerName <remote-host> -Port 5432"
```

**File system test:**
```
grille:ps_run
  command="Test-Path 'C:\\dev\\grille\\target\\release\\grille.exe'"
```

**Format output for readability:**
```
grille:ps_run
  command="Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, CPU | Format-Table -AutoSize"
```

## Constraints

- **Do not attempt cmdlets outside the allowlist.** The call is refused and nothing in it runs. Do not look for another cmdlet or spelling that does the same; use Grille's own tool, or ask the user to add the cmdlet.
- **Use Grille's tools instead of these cmdlets:** `Get-Service` → `service_list`; `Get-WinEvent`, `Get-EventLog` → `eventlog_query`; `Get-NetTCPConnection` → `net_connections`; `Get-ScheduledTask` → `task_list`; `Get-CimInstance` → `wmi_query`; `Get-Content`, `Get-ChildItem` → the `fs_*` tools; registry paths → the `registry_*` tools.
- **Some syntax is always refused:** redirection to a file (`2>$null` is fine), `$env:NAME` and `${C:\file}`, `switch -File`, functions, `param()`, classes, `using`, `#requires`. The error names what was refused.
- **An approved module that does not load** is usually the computer's execution policy. Grille follows that policy. Tell the user; do not try to change it.
- **Do not use `ps_run` for service mutations (`Start-Service`, `Stop-Service`, `Restart-Service`).** Use `grille:service_start`, `grille:service_stop`, `grille:service_restart` instead.

⛔ **Do not start or stop services with ps_run. STOP — use `service_start` / `service_stop` / `service_restart` via the grille-services skill.**
- **Do not use `$` characters in passwords or secret values passed through ps_run.** PowerShell interpolates `$` in double-quoted strings. Use single-quoted strings, or better, use the secrets module to avoid passing credentials through PowerShell at all.
- **Do not invoke `az` without the `.cmd` extension.** The Azure CLI on Windows is installed as `az.cmd`. Without a shell, `az` alone fails to resolve. Use `grille:process_run executable="az.cmd"` for Azure CLI calls — not `ps_run`.
- **Do not expect `ps_run` to resolve `.cmd` or `.bat` extensions.** PowerShell via Grille does not invoke a shell. Batch files and `.cmd` scripts must be run via `process_run`, not `ps_run`.
- **Do not use `ps_run` for file writes.** CLM blocks `[System.IO.File]::WriteAllText(...)` and similar .NET patterns. Use `fs_write_file` or `fs_str_replace` for file writes.

⛔ **File writes via PowerShell .NET types are blocked by CLM. STOP — use `fs_write_file` or `fs_str_replace` via the grille-filesystem skill.**

## Examples

**Example 1: Find processes consuming significant memory**
```
grille:ps_run
  command="Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 10 Name, Id, @{N='MB';E={[math]::Round($_.WorkingSet64/1MB,1)}} | Format-Table"
```

**Example 2: Check if a TCP port is reachable before a SQL connection**
```
grille:ps_run
  command="Test-NetConnection -ComputerName <remote-host> -Port 5432 -InformationLevel Detailed"

→ TcpTestSucceeded: True = proceed with sql_query
→ TcpTestSucceeded: False = check Docker container status with docker_ps
```
