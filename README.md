![Awesome Endpoint Protection Platform (EPP) — Curated SaaS & Open-Source EDR/XDR Stack](assets/banner.svg)

# Awesome Endpoint Protection Platform (EPP) & EDR/XDR Ecosystem

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Curated List of Enterprise SaaS Endpoint Security Platforms & Open-Source Host Defense Projects**  
*Focused on Anti-Malware, Next-Gen Antivirus (NGAV), Behavioral Prevention, Ransomware Protection, EDR/XDR & eBPF Runtime Security*  
**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Endpoint Protection Platforms (EPP)**. These tools prevent malware infections, block ransomware, detect fileless exploits, enforce application allowlisting, monitor file integrity, and provide real-time endpoint detection and response (EDR) across workstations, laptops, and servers.



**Examples** include Elastic Endpoint Security, CrowdStrike Falcon, SentinelOne Singularity, Microsoft Defender for Endpoint, Sophos Intercept X, Trend Micro, ESET PROTECT, Malwarebytes Nebula, Bitdefender GravityZone, and VMware Carbon Black (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, host-based intrusion prevention, antivirus scanning, binary authorization, eBPF runtime defense, and digital forensics — ideal for security engineers, SOC analysts, and IT administrators building transparent, vendor-neutral endpoint defense stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Endpoint Protection Platform (EPP) and EDR market is valued at approximately **$17.7B–$27.0B in 2026** (growing at ~10–11% CAGR), driven by ransomware defense, hybrid-workforce security, and cloud-workload protection. The market is **moderately to heavily concentrated** at the top—led by Microsoft, CrowdStrike, SentinelOne, and Palo Alto Networks—as enterprises increasingly consolidate EPP, EDR, and XDR onto unified platforms, while a fragmented long tail of specialized and open-source tools serves niche compliance and self-hosted needs.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Defender for Endpoint](https://microsoft.com)** | Enterprise cloud-native EPP and XDR solution providing attack surface reduction, next-generation antivirus, automated investigation, and deep Windows/macOS/Linux integration. | `$3.00/user/mo` (Defender for Business / Plan 1) | 30-day free trial (up to 5 devices/user, full enterprise features) | `$245B+ rev` (Microsoft) |
| **[VMware Carbon Black (Broadcom)](https://broadcom.com)** | Cloud-native endpoint protection platform unifying next-generation antivirus (NGAV), behavioral EDR, and real-time workload auditing. | `~$50/endpoint/yr` (est. baseline NGAV) | Sales-assisted PoC / custom evaluation (no self-serve free tier) | `$51B+ rev` (Broadcom) |
| **[CrowdStrike Falcon](https://crowdstrike.com)** | Cloud-native endpoint protection platform leveraging AI-powered behavioral analytics, threat intelligence, and a lightweight single agent to stop modern breaches. | `$7.99/device/mo` (Falcon Go, billed annually) | 15-day free trial (full NGAV & device control, no CC required) | `$3.9B+ ARR` |
| **[Trend Micro Vision One (Endpoint Security)](https://trendmicro.com)** | Cloud-native cybersecurity platform combining multi-layered anti-malware, behavioral monitoring, virtual patching, and XDR telemetry across hybrid endpoints. | `$24/endpoint/yr` (Core Endpoint Security) | 30-day free trial (full Vision One XDR & endpoint features) | `$1.8B+ rev` |
| **[Elastic Endpoint Security](https://elastic.co)** | Unified prevention, detection, and response capability within Elastic Security providing anti-malware, ransomware protection, memory threat prevention, and SIEM integration. | `$4.92/endpoint/mo` (Elastic Cloud Hosted) | 14-day cloud free trial + Free Basic tier (self-managed) | `$1.4B+ rev` |
| **[Sophos Intercept X](https://sophos.com)** | Deep-learning endpoint protection platform featuring anti-ransomware CryptoGuard technology, exploit prevention, and synchronized network firewall response. | `$30/endpoint/yr` (Intercept X Advanced) | 30-day free trial (full Sophos Central & Intercept X features) | `$1.0B+ rev` |
| **[SentinelOne Singularity](https://sentinelone.com)** | Autonomous endpoint protection and EDR platform offering real-time AI prevention, active threat containment, and automated one-click ransomware rollback. | `$69.99/endpoint/yr` (Singularity Core) | Partner-led PoC / guided evaluation (no self-serve free tier) | `$820M+ ARR` |
| **[ESET PROTECT](https://eset.com)** | Multi-layered endpoint protection platform combining machine learning, cloud reputation scanning, ransomware shield, and low-footprint endpoint agents. | `$35/endpoint/yr` (PROTECT Entry) | 30-day free trial (full PROTECT Advanced via ESET Hub) | `$650M+ rev` |
| **[Bitdefender GravityZone](https://bitdefender.com)** | Unified cloud security platform delivering tunable machine learning, process inspection, sandbox analyzer, and risk analytics for enterprise endpoints. | `$38/device/yr` (Business Security) | 30-day free trial (Business Security & Premium packages) | `$400M+ rev` |
| **[Malwarebytes Nebula (ThreatDown)](https://threatdown.com)** | Cloud-hosted endpoint protection and remediation platform engineered for zero-day exploit blocking, ransomware rollback, and automated threat removal. | `$69/endpoint/yr` (ThreatDown Core, 5-endpoint min) | 14-day free trial (ThreatDown business / Premium evaluation) | `$250M+ rev` |



## 🛠️ Open-Source GitHub Projects

- **[Osquery](https://github.com/osquery/osquery)** [![GitHub stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  Foundational open-source operating system instrumentation framework exposing endpoint processes, kernel modules, and network sockets as SQL tables for security monitoring.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Comprehensive open-source XDR and SIEM platform offering endpoint malware detection, File Integrity Monitoring (FIM), vulnerability assessment, and active response.

- **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** [![GitHub stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Modern open-source, collaborative intrusion prevention system (IPS) analyzing host logs to block malicious behavior and share real-time community threat intelligence.

- **[YARA](https://github.com/VirusTotal/yara)** [![GitHub stars](https://img.shields.io/github/stars/VirusTotal/yara?style=social&color=white)](https://github.com/VirusTotal/yara/stargazers)  
  Essential open-source pattern-matching tool for malware researchers and endpoint scanners to identify and classify malware families using binary and textual signatures.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF-graduated open-source runtime security engine using Linux eBPF and kernel probes to detect anomalous process executions and privilege escalations in real time.

- **[ClamAV](https://github.com/Cisco-Talos/clamav)** [![GitHub stars](https://img.shields.io/github/stars/Cisco-Talos/clamav?style=social&color=white)](https://github.com/Cisco-Talos/clamav/stargazers)  
  Industry-standard open-source antivirus engine maintained by Cisco Talos for detecting trojans, viruses, malware, and malicious payloads across Linux, Windows, and macOS.

- **[Fleet (FleetDM)](https://github.com/fleetdm/fleet)** [![GitHub stars](https://img.shields.io/github/stars/fleetdm/fleet?style=social&color=white)](https://github.com/fleetdm/fleet/stargazers)  
  Open-source osquery orchestration and device management platform enabling real-time endpoint posture checks, CVE tracking, and automated policy enforcement.

- **[Tetragon (Cilium)](https://github.com/cilium/tetragon)** [![GitHub stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers)  
  Open-source eBPF-based security observability and runtime enforcement tool capable of blocking malicious syscalls, file access, and network sockets synchronously in the kernel.

- **[GRR Rapid Response](https://github.com/google/grr)** [![GitHub stars](https://img.shields.io/github/stars/google/grr?style=social&color=white)](https://github.com/google/grr/stargazers)  
  Open-source incident response framework focused on remote live forensics, memory analysis, and artifact collection across enterprise endpoint fleets.

- **[OSSEC](https://github.com/ossec/ossec-hids)** [![GitHub stars](https://img.shields.io/github/stars/ossec/ossec-hids?style=social&color=white)](https://github.com/ossec/ossec-hids/stargazers)  
  Scalable, multi-platform open-source Host-based Intrusion Detection System (HIDS) performing log analysis, rootkit detection, and automated active blocking.

- **[Tracee (Aqua Security)](https://github.com/aquasecurity/tracee)** [![GitHub stars](https://img.shields.io/github/stars/aquasecurity/tracee?style=social&color=white)](https://github.com/aquasecurity/tracee/stargazers)  
  Open-source Linux runtime security and forensics tool powered by eBPF to trace system events and detect behavioral attack patterns on hosts and containers.

- **[Velociraptor](https://github.com/Velocidex/velociraptor)** [![GitHub stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source endpoint visibility, live threat hunting, and digital forensics/incident response (DFIR) platform for investigating compromised hosts at scale.

- **[OpenEDR (Comodo / Xcitium)](https://github.com/ComodoSecurity/openedr)** [![GitHub stars](https://img.shields.io/github/stars/ComodoSecurity/openedr?style=social&color=white)](https://github.com/ComodoSecurity/openedr/stargazers)  
  Open-source endpoint detection and response agent capturing granular telemetry events across Windows endpoints for behavioral analysis and threat hunting.

- **[Sysmon for Linux](https://github.com/Sysinternals/SysmonForLinux)** [![GitHub stars](https://img.shields.io/github/stars/Sysinternals/SysmonForLinux?style=social&color=white)](https://github.com/Sysinternals/SysmonForLinux/stargazers)  
  Open-source Linux port of Microsoft Sysinternals System Monitor leveraging eBPF to log process creations, network connections, and file changes for SIEM/EDR ingestion.

- **[Santa (North Pole Security)](https://github.com/northpolesec/santa)** [![GitHub stars](https://img.shields.io/github/stars/northpolesec/santa?style=social&color=white)](https://github.com/northpolesec/santa/stargazers)  
  Open-source binary authorization and execution control system for macOS monitoring and blocking unauthorized executables via cryptographic hash and certificate rules.

- **[AIDE (Advanced Intrusion Detection Environment)](https://github.com/aide/aide)** [![GitHub stars](https://img.shields.io/github/stars/aide/aide?style=social&color=white)](https://github.com/aide/aide/stargazers)  
  Lightweight open-source file and directory integrity checker that builds cryptographic baselines to detect unauthorized system modifications and rootkits.



### 🧩 Additional Strong Open-Source Options



- **[SELinux / AppArmor](https://github.com)** for kernel-level Mandatory Access Control (MAC) confining applications and preventing privilege escalation exploits.

- **[Auditd (Linux Audit Framework)](https://github.com)** for deep kernel-level system call auditing and security event logging on Linux endpoints.

- **[MISP](https://github.com)** for open-source threat intelligence sharing to feed fresh IoCs and YARA rules into endpoint detection agents.

- **[Cuckoo Sandbox / CAPE Sandbox](https://github.com)** for automated open-source malware detonation and behavioral analysis of suspicious endpoint files.

- Many community **Sysmon configurations (SwiftOnSecurity / Olaf Hartong)** and **Sigma endpoint detection rules** for portable threat detection.



**Frameworks for building custom systems**: Combine **Wazuh** (HIDS/XDR + File Integrity Monitoring) with **ClamAV + YARA** (malware scanning), **Osquery + Fleet** (live endpoint posture), **Sysmon / Falco** (deep process & syscall telemetry), and **SELinux / AppArmor** (kernel confinement) for a layered open-source endpoint protection stack.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Open-source security tools (such as ClamAV, Wazuh, and Osquery) provide powerful detection, auditing, and active response capabilities, but achieving parity with commercial next-gen EPP/ransomware rollback requires tuning rules, kernel hardening (SELinux/AppArmor), and continuous threat-intelligence feeds.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Endpoint-Protection-Platform-EPP&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Endpoint-Protection-Platform-EPP&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated Endpoint Protection Platform (EPP) & EDR/XDR resource! If you found it useful, please **star ⭐, fork 🍴, and share** this repository with your security and engineering teams.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007)
