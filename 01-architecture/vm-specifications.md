# Home SOC Lab - VM & Network Specifications

## Host Machine Hardware
* **CPU** : Intel Core Ultra 9 290hx plus.  
* **RAM** : 64gb ddr5.
* **Storage** :  1Tb nvme ssd (splitted)
* **Hypervisor** : VMware Workstation Pro 26H1u1

## Virtual Networks (VMware Virtual Network Editor)

| Network Name | Subnet / CIDR | Adapter Type | Purpose |
| :--- | :--- | :--- | :--- |
| **VMnet4 (Host-Only)** | `10.10.30.0/24` | Host-Only | Isolated Malware / Attack Simulation |
| **VMnet8 (NAT)** | `192.168.20.0/24` | NAT | Management & Internet Access (Updates) |
| **VMnet2 (LAN Segment)** | `10.10.10.0/24` | Internal | Active Directory & Endpoint Traffic |
| **VMnet4 (Host-Only)** | `10.10.20.0/24` | Host-Only |  SOC MGMT |

## Virtual Machine Inventory

| VM Name | Role | OS | IP Address | vCPU | RAM | Disk | Installed Agents / Tools |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DC01** | Domain Controller | Windows Server 2022 | `10.10.10.10` | 2 | 4GB | 60GB | AD DS, DNS, Sysmon, Wazuh Agent |
| **WIN10-CLIENT** | Victim Endpoint | Windows 10 Pro | `10.10.10.20` | 2 | 4GB | 50GB | Sysmon, Wazuh Agent |
| **SIEM-SERVER** | SIEM / Log Collector | Ubuntu Server 22.04 | `192.168.20.10` | 4 | 8GB | 100GB | Wazuh / Splunk / Elastic |
| **KALI-ATTACK** | Red Team / Attacker | Kali Linux | `192.168.10.50` | 2 | 4GB | 50GB | Nmap, Metasploit, Atomic Red Team |

## Credentials & Access Notes
*(Reminder: Never push real passwords to a public GitHub repo—use placeholders or keep this local)*
* **Domain Name:** `soclab.local`
* **SIEM Web UI:** `https://192.168.20.10`
