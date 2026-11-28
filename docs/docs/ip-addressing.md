# IP Addressing Plan

## 1. Network Details

Host-only network: 192.168.56.0/24

## 2. IP Address Table

| Device | Interface / Network | IP Address | Purpose |
|---|---|---|---|
| Kali Linux | Host-only | 192.168.56.101 | Attacker VM |
| Ubuntu Server | enp0s8 | 192.168.56.102 | Target VM |
| Ubuntu Server | enp0s3 | 10.0.2.15 | NAT connectivity |

## 3. Communication Paths

| Source | Destination | Protocol | Port |
|---|---|---|---|
| Kali | Ubuntu | ICMP | N/A |
| Kali | Ubuntu | SSH/TCP | 22 |
| Kali | Ubuntu | ARP | N/A |

## 4. Verification

Connectivity was tested using ping.

SSH connectivity was verified using:

`ssh vboxuser@192.168.56.102`

Service availability was checked using:

`nmap -sV 192.168.56.102`

## 5. Network Scope

All testing was performed within the authorized VirtualBox host-only lab network.
