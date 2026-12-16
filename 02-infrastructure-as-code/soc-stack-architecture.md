# ⚙️ Unified SIEM, SOAR, Threat Intel & DFIR Stack (`02-SOC-Stack`)

## 1. Architectural Design
To maximize hardware efficiency on a single 24GB RAM Ubuntu Server (`10.10.20.10`), core SOC platforms are deployed as isolated Docker services alongside a native Velociraptor DFIR server. Host-port mapping prevents binding collisions across web interfaces and telemetry receivers.


## 2. Service & Port Allocation Matrix

| Platform | Deployment | Web Interface | Ingestion / Telemetry Ports | Primary SOC Function |
| :--- | :--- | :--- | :--- | :--- |
| **Splunk Enterprise** | Docker | `http://10.10.20.10:8005` | `9997/tcp` (UF)<br>`8088/tcp` (HEC)<br>`514/udp` (Syslog) | Centralized log ingestion (`windows`, `firewall`, `soar` indexes), SPL threat hunting, and correlation alerts. |
| **TheHive 5** | Docker | `http://10.10.20.10:9000` | Internal Docker Bridge | Incident case management, observable tracking, and alert triage workflows. |
| **Cortex** | Docker | `http://10.10.20.10:9001` | Internal Docker Bridge | Automated IOC enrichment (file hashes, IPs, domains) via MISP and VirusTotal analyzers. |
| **MISP** | Docker | `https://10.10.20.10:8443` | `8443/tcp` (REST API / Web) | Open-source threat intelligence platform ingesting CIRCL and abuse.ch IOC feeds. |
| **Velociraptor** | Native Binary | `https://10.10.20.10:8889` | `8001/tcp` (VQL Frontend) | Live endpoint artifact collection, memory/registry triage, and remote host quarantine. |


## 3. Kernel & Host Optimizations
* Configured `vm.max_map_count=262144` in `/etc/sysctl.conf` to support OpenSearch memory-mapped indices for TheHive 5.
* Deployed `Splunk Add-on for Microsoft Sysmon` to parse raw Windows XML event logs into CIM-compliant SPL fields (`Image`, `ParentImage`, `CommandLine`, `Hashes`).
