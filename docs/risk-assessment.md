# Risk Assessment — Project 25

## Purpose and scoring method

This document prioritises the six **proposed STRIDE threat scenarios** listed in `threat-model.md`.

Risk score is calculated as:

**Risk score = Likelihood × Impact**

Both likelihood and impact use a scale from 1 (lowest) to 5 (highest).

| Score | Suggested interpretation |
|---:|---|
| 1 | Very low |
| 2 | Low |
| 3 | Moderate |
| 4 | High |
| 5 | Very high |

For this initial assessment, the following bands are used:

- **1–5:** Low
- **6–10:** Medium
- **11–15:** High
- **16–25:** Critical

> **Important:** The scores below are preliminary estimates for classroom analysis, not measured probabilities or confirmed vulnerabilities. The scenarios have not been demonstrated as attacks in the lab. Reassess scores when more asset, configuration and traffic evidence is available.

## Initial risk register

| ID | STRIDE category and proposed scenario | Example asset | Likelihood (1–5) | Impact (1–5) | Score | Initial rating |
|---|---|---|---:|---:|---:|---|
| R1 | Spoofing — unauthorised host impersonates DHCP or another host | Student subnet / DHCP service | 3 | 4 | 12 | High |
| R2 | Tampering — unauthorised modification of marks or student records | Student-records database | 3 | 5 | 15 | High |
| R3 | Repudiation — administrative actions are not adequately logged or logs can be altered | Ubuntu server / audit logs | 3 | 4 | 12 | High |
| R4 | Information Disclosure — credentials or sensitive records are sent over unencrypted HTTP | LMS / user credentials | 4 | 5 | 20 | Critical |
| R5 | Denial of Service — excessive requests make a DNS service unavailable | DNS service / dependent clients | 3 | 4 | 12 | High |
| R6 | Elevation of Privilege — weak `sudo` or file permissions permit unauthorised privileged access | Ubuntu server / protected files | 3 | 5 | 15 | High |

## Risk treatment and controls

| ID | Preventive controls | Detective controls | Corrective controls |
|---|---|---|---|
| R1 | Segment networks; restrict authorised DHCP service; use DHCP snooping where supported | Monitor DHCP changes and unusual ARP/network behaviour | Remove unauthorised device/configuration and restore trusted settings |
| R2 | Enforce least privilege and database write permissions; protect backups | Audit record changes; perform integrity checks | Restore trusted backup and investigate the modification |
| R3 | Centralise logs; restrict log modification; synchronise system time | Review authentication and administrative logs; alert on logging changes | Preserve available evidence and restore reliable logging |
| R4 | Use HTTPS/TLS; do not transmit credentials in cleartext; restrict sensitive data access | Review web configuration and monitor insecure HTTP use | Rotate exposed credentials and assess possible data exposure |
| R5 | Apply suitable rate limits and service hardening; plan capacity | Monitor DNS availability, request rates and resource usage | Restore service, apply filtering/rate limits and review configuration |
| R6 | Apply least privilege; review `sudoers` and file permissions; patch systems | Monitor privileged commands and unexpected permission changes | Revoke unauthorised access, correct permissions and restore trusted state |

## Current lab evidence and limitations

The work log records the following verified observations:

- Kali assessment VM: `192.168.56.101` on the host-only network.
- Ubuntu target VM: `192.168.56.102` on the host-only network.
- SSH key authentication from Kali to Ubuntu was tested successfully.
- UFW was enabled with incoming traffic denied by default and OpenSSH allowed.
- An Nmap scan observed `22/tcp` open and 999 TCP ports filtered.
- SSH and UFW log entries were reviewed and correlated with the lab scan.

The uploaded UFW screenshot initially showed an additional incoming allow rule for `8080/tcp`. The user subsequently reported removing that rule. Capture a fresh `sudo ufw status verbose` screenshot to document the corrected final state.

The current evidence does **not** establish the presence or vulnerability of a campus LMS, marks database, DHCP server, DNS server, cleartext HTTP login, or weak `sudo` configuration. Those remain illustrative scenarios for the wider campus-network threat model unless such assets are added to the isolated lab and assessed.

## Review priorities

1. Review R4 (Information Disclosure) first because its initial estimated score is the highest.
2. Review R2 and R6 next because unauthorised changes or privileged access could have severe consequences.
3. Validate asset ownership, data sensitivity, exposure and existing controls before treating these estimates as final.
4. Keep any future validation authorised and confined to the isolated virtual lab; do not test the real college network.

---
**Status:** Initial risk assessment for proposed STRIDE scenarios. Scores are estimates for analysis and are not evidence that an attack occurred.
