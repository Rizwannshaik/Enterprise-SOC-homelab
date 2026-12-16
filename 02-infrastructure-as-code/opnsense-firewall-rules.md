# 🛡️ OPNsense Firewall Rules & Suricata IPS Configuration

## 1. Zero-Trust Inter-VLAN Firewall Policy
All cross-subnet traffic is strictly inspected and routed through **`01-OPNsense-FW`**. By default, OPNsense drops any traffic not explicitly matched by a `Pass` rule.

### Corporate LAN (`em1` — `10.10.10.0/24`)

| Priority | Action | Protocol | Source | Destination | Dest. Port | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `Pass` | `TCP` | `LAN net` | `10.10.20.10` | `8001, 8088, 9997` (`SOC_Telemetry_Ports`) | Permits Windows endpoints and Domain Controllers to stream Sysmon/Windows logs to Splunk (`9997`/`8088`) and Velociraptor DFIR telemetry (`8001`). |
| **2** | `Block` | `Any` | `LAN net` | `MGMT net` | `Any` | **Zero-Trust Containment:** Prevents a compromised corporate endpoint from accessing SIEM/SOAR web interfaces, APIs, or SSH management ports. |
| **3** | `Pass` | `Any` | `LAN net` | `Any` | `Any` | Allows standard outbound internet connectivity (Windows updates, DNS resolution) routed via NAT. |

### Security & Management VLAN (`em2` — `10.10.20.0/24`)

| Priority | Action | Protocol | Source | Destination | Dest. Port | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `Pass` | `Any` | `MGMT net` | `Any` | `Any` | Allows SOC infrastructure to pull Docker images, update MISP threat intelligence feeds, and initiate active DFIR containment against LAN hosts. |

### DMZ / Adversary Emulation Zone (`em3` — `10.10.30.0/24`)

| Priority | Action | Protocol | Source | Destination | Dest. Port | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `Block` | `Any` | `DMZ net` | `MGMT net` | `Any` | Isolates untrusted/vulnerable DMZ targets and offensive tools from the SOC management plane. |
| **2** | `Pass` | `Any` | `DMZ net` | `LAN net` | `Any` | **Lab Simulation Rule:** Permits controlled adversary emulation traffic from Kali (`10.10.30.50`) toward Corporate LAN targets while forcing every packet through inline Suricata IPS inspection. |
| **3** | `Pass` | `Any` | `DMZ net` | `Any` | `Any` | Permits outbound package updates for Kali Linux and vulnerable test machines. |

---

## 2. Suricata Intrusion Prevention System (IPS) Setup
* **Mode:** Inline IPS Mode (`Promiscuous Mode` enabled)
* **Pattern Matcher:** `Hyperscan` (hardware-accelerated regex matching)
* **Monitored Interfaces:** `LAN (em1)` and `DMZ (em3)` *(WAN excluded to prevent NAT translation conflicts)*
* **Active Rulesets (Proofpoint ET Open):**
  * `ET open/emerging-exploit`
  * `ET open/emerging-malware`
  * `ET open/emerging-scan`
  * `ET open/emerging-shellcode`
* **Telemetry Forwarding:** Remote Syslog configured over **`UDP 514`** to **`10.10.20.10`** (`02-SOC-Stack`) for real-time alert ingestion into Splunk.
