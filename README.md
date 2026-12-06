# 🛡️ Enterprise SOC & Purple Team Homelab

![Status](https://img.shields.io/badge/github-Status-yellow?logo=github)
![SOC LAB](https://img.shields.io/badge/github-SOC_LAB-blue?logo=github)


## 📌 Executive Summary
This repository documents the end-to-end architecture, deployment, detection engineering, and incident response workflows of a virtualized **Enterprise Security Operations Center (SOC) & Purple Team Homelab**. 

Built to mirror real-world corporate network segmentation and security telemetry pipelines, this environment simulates multi-stage cyberattacks against an Active Directory domain while utilizing enterprise SIEM, SOAR, EDR/DFIR, and Network IPS tools to detect, enrich, investigate, and contain threats.

---

## 🎯 Core Objectives & Skills Demonstrated
* **Network Segmentation & Perimeter Defense:** Configured zero-trust inter-VLAN routing and inline Intrusion Prevention (Suricata IPS) using OPNsense to inspect lateral movement and block malicious payloads.
* **Endpoint Telemetry & Log Ingestion:** Deployed Sysmon with custom rulesets alongside Splunk/Sentinel agents across Windows Server (Active Directory) and Windows 11 endpoints to capture granular process, network, and registry events.
* **SOAR & Threat Intelligence Automation:** Integrated **Splunk/Sentinel** alerts directly into **TheHive** for case management, utilizing **Cortex** analyzers and **MISP** threat intelligence feeds to automate IOC enrichment.
* **DFIR & Live Response:** Leveraged **Velociraptor** for rapid artifact collection, memory/disk triage, and remote host quarantine during simulated incidents.
* **Detection Engineering & Purple Teaming:** Executed adversary emulation techniques mapped to the **MITRE ATT&CK** framework (via Kali Linux & Atomic Red Team) and authored custom Splunk/Sentinel detection rules and Sigma conversions.

---

## 🏗️ Lab Architecture & Network Topology

![Network Architecture Diagram]

<img width="1426" height="1725" alt="SOC homelab - Network Topology" src="https://github.com/user-attachments/assets/7c442a9f-10df-442e-b6df-102ed134de74"/>

### Network Segmentation (VMware Virtual Switches)
Traffic between corporate endpoints, management infrastructure, and the attack/DMZ zone is strictly isolated and routed through the OPNsense edge firewall:

| Network Segment | Virtual Switch | Subnet | Purpose & Security Policy |
| :--- | :--- | :--- | :--- |
| **WAN** | `VMnet8 (NAT)` | `192.168.x.0/24` | External internet access and threat feed updates. |
| **Corporate LAN** | `VMnet2 (Host-Only)` | `10.10.10.0/24` | Active Directory Domain Controller & Windows 11 endpoints. Blocked from accessing `MGMT` except on SIEM ingestion ports (`TCP 1514/1515`). |
| **Security & MGMT** | `VMnet3 (Host-Only)` | `10.10.20.0/24` | Dedicated isolated VLAN hosting SIEM, SOAR, Threat Intel, and DFIR servers. |
| **DMZ / Attacker** | `VMnet4 (Host-Only)` | `10.10.30.0/24` | Offensive testing box (Kali Linux) and on-demand vulnerable targets. Routed through Suricata IPS for controlled attack simulations. |

---

## 💻 Infrastructure & Resource Allocation
Hosted on a high-performance local workstation (**64GB DDR5 RAM / NVMe Storage**) running **VMware Workstation Pro**, combining standalone enterprise VMs with a containerized Docker security stack:

| Node / Hostname | OS / Platform | IP Address | vCPU / RAM | Installed Security & Infrastructure Stack |
| :--- | :--- | :--- | :--- | :--- |
| **`01-OPNsense-FW`** | FreeBSD | `10.10.10.1` / `.20.1` / `.30.1` | 2 vCPU / 4 GB | OPNsense Edge Firewall, **Suricata IPS** (ET Open Rulesets), DHCP/DNS |
| **`02-SOC-Stack`** | Ubuntu Server 24.04 | `10.10.20.10` | 6 vCPU / 24 GB | **Docker Compose:** Splunk/Sentinel (SIEM), TheHive (Case Mgmt), Cortex (SOAR), MISP (Threat Intel), Velociraptor (DFIR) |
| **`03-AD-DC01`** | Windows Server 2022 | `10.10.10.10` | 2 vCPU / 4 GB | Active Directory Domain Services, DNS, Sysmon, Splunk/Sentinel Agent |
| **`04-WIN11-CLIENT`** | Windows 11 Pro | `10.10.10.20` | 2 vCPU / 6 GB | Corporate Endpoint, Sysmon (Custom Config), Splunk/Sentinel Agent, Velociraptor Client |
| **`05-KALI-RED`** | Kali Linux | `10.10.30.50` | 2 vCPU / 6 GB | Atomic Red Team, Metasploit, Impacket, BloodHound, Nmap |
| **`06-VULN-TARGET`** | Ubuntu / Win Server | `10.10.30.60` | 2 vCPU / 4 GB | *(Boot-on-Demand)* Metasploitable 3 / OWASP Broken Web Apps |

---

## 📂 Repository Structure

```text
enterprise-soc-homelab/
├── README.md                        # Project overview, architecture, and portfolio index
├── 01-architecture/
│   ├── network-topology.png         # Visual diagram of VLANs, subnets, and telemetry flows
│   └── vm-specifications.md         # Detailed hardware & virtualization setup notes
├── 02-infrastructure-as-code/
│   ├── opnsense-config-baseline.xml # Sanitized OPNsense firewall & Suricata configuration
│   ├── opnsense-firewall-rules.md   # Zero-trust firewall rule matrix and rationale
│   ├── docker-compose.yml           # Unified SIEM/SOAR/DFIR container orchestration
│   └── sysmon-config.xml            # Customized Sysmon telemetry filtering configuration
├── 03-detection-engineering/
│   ├── custom-Splunk/Sentinel-rules/          # Custom XML rules for lateral movement & credential access
│   └── sigma-conversions/           # Sigma rules translated to SIEM detection queries
└── 04-incident-response-playbooks/
    ├── IR-01-network-recon-ips.md   # Nmap/Exploit simulation caught by Suricata IPS
    ├── IR-02-kerberoasting.md       # AD credential attack detection via Sysmon & Splunk/Sentinel
    └── IR-03-phishing-to-c2.md      # End-to-end triage with TheHive, Cortex, MISP & Velociraptor
```

---

## 🧪 Incident Response & Attack Simulation Index
Each simulation in [`04-incident-response-playbooks/`](./04-incident-response-playbooks/) follows a structured **L2 SOC Triage & Reporting Methodology** (Executive Summary → MITRE ATT&CK Mapping → Log Telemetry → SOAR Enrichment → Containment & Rule Tuning):

| Case ID | Scenario | MITRE ATT&CK Techniques | Detection & Response Stack | Status |
| :--- | :--- | :--- | :--- | :--- |
| **IR-01** | Perimeter Reconnaissance & Exploit Attempt | `T1595`, `T1190` | Suricata IPS → Splunk/Sentinel | 🟡 Planned |
| **IR-02** | Active Directory Kerberoasting & Lateral Movement | `T1558.003`, `T1021` | Sysmon → Splunk/Sentinel → TheHive | 🟡 Planned |
| **IR-03** | Malicious Payload Execution & C2 Beaconing | `T1059.001`, `T1071` | Splunk/Sentinel → Cortex/MISP → Velociraptor | 🟡 Planned |

---

## 🚀 Roadmap & Progress Tracker
- [x] **Phase 1:** Network Segmentation (`VMnet2/3/4`), OPNsense Edge Firewall & Suricata IPS
- [ ] **Phase 2:** Ubuntu Server Deployment & Dockerized SIEM/SOAR/DFIR Stack
- [ ] **Phase 3:** Windows Server Active Directory Domain & Sysmon Telemetry Pipeline
- [ ] **Phase 4:** SOAR Automation (Splunk/Sentinel Webhook → TheHive/Cortex/MISP Enrichment)
- [ ] **Phase 5:** Purple Team Attack Simulations & L2 Incident Response Case Reports

---

## 👤 Author
**Rizwann Shaik** — *Cybersecurity Analyst | CompTIA Security+ | CEH*  
* Connect on [LinkedIn](https://www.linkedin.com/in/rizwann-shaik/) 
* Explore more security write-ups and repositories on [GitHub](https://github.com/Rizwannshaik)
