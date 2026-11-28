# Virtual Lab Setup

## 1. Host Environment
- Host OS: Zorin OS
- Hypervisor: Oracle VirtualBox
- Available RAM: 5.7 GiB

## 2. Virtual Machines

### Kali Linux
- Role: Attacker / Assessment VM
- Host-only IP: 192.168.56.101
- Network: Host-only + NAT

### Ubuntu Server
- VM Name: Ubuntu-Server-CyberLab
- OS: Ubuntu Server 24.04.5 LTS
- Username: vboxuser
- Host-only IP: 192.168.56.102
- NAT IP: 10.0.2.15

## 3. Network Connectivity
- Kali-to-Ubuntu connectivity verified using ping.
- SSH connectivity verified.
- SSH key authentication configured successfully.

## 4. Firewall Configuration
- UFW enabled.
- Default incoming policy: Deny.
- Default outgoing policy: Allow.
- OpenSSH allowed on TCP port 22.

## 5. Reconnaissance
Command executed from Kali:

`nmap -sV 192.168.56.102`

Verified observations:
- 22/tcp open – OpenSSH 9.6p1
- 999 TCP ports filtered.

## 6. Log Analysis
- SSH authentication logs reviewed using journalctl.
- Successful public-key authentication observed.
- UFW BLOCK entries correlated with the Nmap scan.

## 7. Scope and Safety
All security testing was performed within the isolated virtual lab environment.

