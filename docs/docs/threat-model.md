# Threat Model – Project 25

## 1. Purpose
This threat model identifies possible security threats to the Cybersecurity Skill Lab and proposed campus systems using the STRIDE framework.

## 2. Lab Attack Surface

| Component | Observed / Potential Exposure |
|---|---|
| Kali Linux VM | Authorized security testing machine |
| Ubuntu Server | SSH service on TCP port 22 |
| UFW Firewall | Default deny incoming; SSH allowed |
| Host-only Network | Communication between Kali and Ubuntu VMs |

**Verified observation:** Nmap identified TCP port 22 (SSH) as open on Ubuntu Server. The remaining 999 scanned TCP ports were filtered.

## 3. STRIDE Threat Analysis

| STRIDE Category | Threat Scenario | Target Asset | Possible Mitigation |
|---|---|---|---|
| Spoofing | ARP spoofing to impersonate a trusted device | Host-only network | Network monitoring and ARP inspection |
| Tampering | Unauthorized modification of student records | Student records system (proposed) | Access controls, integrity checks and backups |
| Repudiation | User denies performing an action due to missing audit records | Ubuntu Server | Enable and review audit logs |
| Information Disclosure | SSH credentials or sensitive data are exposed | SSH service | SSH key authentication and secure configuration |
| Denial of Service | Excessive requests make a server unavailable | Ubuntu Server | Firewall rules, monitoring and rate limiting |
| Elevation of Privilege | Weak file permissions allow unauthorized access | Ubuntu Server | Least-privilege permissions and regular audits |

## 4. Trust Boundaries

- Kali Linux VM: authorized testing environment.
- Host-only network: isolated communication boundary.
- Ubuntu Server VM: protected target system.
- UFW: controls incoming network connections.
- SSH: authenticated remote administration service.

## 5. Scope and Assumptions

- Testing is restricted to the isolated VirtualBox lab.
- No scanning or attacks are performed against the real college network.
- Campus systems listed in threat scenarios are proposed assets, not systems tested in this lab.
- Threat scenarios are analytical possibilities, not confirmed incidents.

## 6. Conclusion

The STRIDE analysis identifies threats involving identity spoofing, data modification, accountability, information exposure, service availability and privilege escalation. Firewall configuration, SSH key authentication, logging and least-privilege access help reduce these risks.
