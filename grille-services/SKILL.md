---
name: grille-services
description: "Use when listing, inspecting, starting, stopping, or restarting Windows services via Grille. WHEN: 'service status', 'start service', 'stop service', 'restart service', 'is service running', 'service_list', 'service_get'. DO NOT USE WHEN: 'run PowerShell Get-Service' (use grille-powershell for read-only PS queries); 'Docker container' (use grille-docker)."
---

## Overview

This skill covers Grille's Windows Services module — 5 tools for service lifecycle management. Apply it when Claude needs to check service state, enumerate running services, or control service lifecycle as part of a deployment, diagnostic, or maintenance workflow.

Listing and inspecting work for every service. Starting, stopping and restarting normally need administrator rights, and Grille applies its own rules first.

## Tools

- `service_list` — List services. Optional `filter` (pattern for the service name or display name) and `status` (`running`, `stopped`, `all`).
- `service_get` — One service: state, startup type, binary path, description, process ID, account. `name` can be a service name or a display name.
- `service_start` — Start a stopped service and wait until it runs.
- `service_stop` — Stop a running service and wait until it has stopped.
- `service_restart` — Stop, wait, then start.

The last three take the **service name** in `name`, not the display name.

## Rules Grille enforces

1. **Never stopped or restarted, even when listed:** Defender and other security products, the firewall, the Event Log, Windows Hello and UAC services, core Windows services, and any service Windows marks as protected. Starting one follows `service_allowed`.
2. **Exact name needed in `service_allowed`:** services such as Windows Update (`wuauserv`, `BITS`, `CryptSvc`), WMI, networking, backup and remote access. `"*"` and patterns do not cover them.
3. **Drivers:** always refused.
4. **Everything else:** follows `service_allowed`.

| Refusal | Meaning |
|---|---|
| `[service_protected]` | Rule 1. No setting changes it |
| `[service_exact_name]` | Rule 2, or Grille could not identify the service's program |
| `[service_driver]` | Rule 3 |
| `[service_not_allowed]` | Not in `service_allowed` |

## Patterns

**Always check state before a change:**
```
1. grille:service_get name="MyApp"
   → Confirm the current state
2. Only then call service_start / service_stop / service_restart
```

**List services:**
```
grille:service_list status="running"
grille:service_list filter="myapp*"
grille:service_list filter="*Spooler*"     ← also finds display names
```

**Restart a service after a config change:**
```
1. grille:service_get name="MyApp"
2. grille:service_restart name="MyApp"
   → Reports success only when the service is running again
```

**Diagnose a service that won't start:**
```
1. grille:service_get name="MyApp"
   → Does the program in the binary path exist?

2. grille:eventlog_query source="MyApp" hours=1
   → Read startup errors

3. grille:fs_stat path="<binary path from service_get>"
```

## Constraints

⛔ **When Grille refuses a service action, stop.** Do not try the same thing with `ps_run`, `process_run` (`sc`, `net`), `ps_kill`, a scheduled task or a script. Tell the user what was refused and why. If they want it done, they can do it themselves.

- **Administrator rights.** If Windows refuses access, the user has to do it from an elevated terminal, or run the AI app as administrator. Do not retry.
- **Do not guess a service name.** The names differ: display name "Windows Update", service name `wuauserv`. When a display name is used, Grille answers with the service name and changes nothing. Check that it is the service the user meant, then call again.
- **Per-user services** have an ending that changes at every sign-in, such as `AarSvc_110ee5`. Use the full name from `service_list`.
- **Dependent services are never stopped.** If a stop is refused because other running services depend on it, show the user the list. Do not stop them one by one without asking.
- **A start can be refused because of a dependency.** Starting a service also starts the stopped services it needs, and each of those must be allowed too. The message names the one that is not.

## Examples

**Example 1: Verify a service started correctly after deployment**
```
grille:service_get name="GrilleWebhook"
→ Status: Running
→ No action needed
```

**Example 2: Recover a stopped service**
```
grille:service_get name="nginx"
→ Status: Stopped  ← unexpected

grille:eventlog_query source="nginx" hours=2
→ Read the crash reason

grille:service_start name="nginx"
→ [OK] service_start 'nginx' — the service is running
```
