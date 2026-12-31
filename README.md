# Awesome-Endpoint-Protection-Platform-EPP

# Top Endpoint Protection Platform (EPP) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Anti-Malware, Behavioral Prevention, Ransomware Protection, EDR/XDR & Host Defense*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Endpoint Protection Platforms (EPP)**. These tools prevent malware infections, block ransomware, detect fileless exploits, enforce application allowlisting, monitor file integrity, and provide real-time endpoint detection and response (EDR) across workstations, laptops, and servers.

**Examples** include Elastic Endpoint Security, CrowdStrike Falcon, SentinelOne Singularity, Microsoft Defender for Endpoint, Sophos Intercept X, Trend Micro, ESET PROTECT, Malwarebytes Nebula, Bitdefender GravityZone, and VMware Carbon Black (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, host-based intrusion prevention, antivirus scanning, binary authorization, eBPF runtime defense, and digital forensics — ideal for security engineers, SOC analysts, and IT administrators building transparent, vendor-neutral endpoint defense stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Elastic Endpoint Security](https://elastic.co)**  
  Unified prevention, detection, and response capability within Elastic Security providing anti-malware, ransomware protection, memory threat prevention, and SIEM integration.

- **[CrowdStrike Falcon](https://crowdstrike.com)**  
  Cloud-native endpoint protection platform leveraging AI-powered behavioral analytics, threat intelligence, and a lightweight single agent to stop modern breaches.

- **[SentinelOne Singularity](https://sentinelone.com)**  
  Autonomous endpoint protection and EDR platform offering real-time AI prevention, active threat containment, and automated one-click ransomware rollback.

- **[Microsoft Defender for Endpoint](https://microsoft.com)**  
  Enterprise cloud-native EPP and XDR solution providing attack surface reduction, next-generation antivirus, automated investigation, and deep Windows/macOS/Linux integration.

- **[Sophos Intercept X](https://sophos.com)**  
  Deep-learning endpoint protection platform featuring anti-ransomware CryptoGuard technology, exploit prevention, and synchronized network firewall response.

- **[Trend Micro Vision One (Endpoint Security)](https://trendmicro.com)**  
  Cloud-native cybersecurity platform combining multi-layered anti-malware, behavioral monitoring, virtual patching, and XDR telemetry across hybrid endpoints.

- **[ESET PROTECT](https://eset.com)**  
  Multi-layered endpoint protection platform combining machine learning, cloud reputation scanning, ransomware shield, and low-footprint endpoint agents.

- **[Malwarebytes Nebula (ThreatDown)](https://threatdown.com)**  
  Cloud-hosted endpoint protection and remediation platform engineered for zero-day exploit blocking, ransomware rollback, and automated threat removal.

- **[Bitdefender GravityZone](https://bitdefender.com)**  
  Unified cloud security platform delivering tunable machine learning, process inspection, sandbox analyzer, and risk analytics for enterprise endpoints.

- **[VMware Carbon Black (Broadcom)](https://broadcom.com)**  
  Cloud-native endpoint protection platform unifying next-generation antivirus (NGAV), behavioral EDR, and real-time workload auditing.

## Open-Source GitHub Projects

- **[Wazuh](https://github.com)**  
  Comprehensive open-source XDR and SIEM platform offering endpoint malware detection, File Integrity Monitoring (FIM), vulnerability assessment, and active response.

- **[ClamAV](https://github.com)**  
  Industry-standard open-source antivirus engine maintained by Cisco Talos for detecting trojans, viruses, malware, and malicious payloads across Linux, Windows, and macOS.

- **[OSSEC](https://github.com)**  
  Scalable, multi-platform open-source Host-based Intrusion Detection System (HIDS) performing log analysis, rootkit detection, and automated active blocking.

- **[Velociraptor](https://github.com)**  
  Advanced open-source endpoint visibility, live threat hunting, and digital forensics/incident response (DFIR) platform for investigating compromised hosts at scale.

- **[Osquery](https://github.com)**  
  Foundational open-source operating system instrumentation framework exposing endpoint processes, kernel modules, and network sockets as SQL tables for security monitoring.

- **[Fleet (FleetDM)](https://github.com)**  
  Open-source osquery orchestration and device management platform enabling real-time endpoint posture checks, CVE tracking, and automated policy enforcement.

- **[Santa (North Pole Security / Google)](https://github.com)**  
  Open-source binary authorization and execution control system for macOS monitoring and blocking unauthorized executables via cryptographic hash and certificate rules.

- **[Falco](https://github.com)**  
  CNCF-graduated open-source runtime security engine using Linux eBPF and kernel probes to detect anomalous process executions and privilege escalations in real time.

- **[Tetragon (Cilium)](https://github.com)**  
  Open-source eBPF-based security observability and runtime enforcement tool capable of blocking malicious syscalls, file access, and network sockets synchronously in the kernel.

- **[Tracee (Aqua Security)](https://github.com)**  
  Open-source Linux runtime security and forensics tool powered by eBPF to trace system events and detect behavioral attack patterns on hosts and containers.

- **[YARA](https://github.com)**  
  Essential open-source pattern-matching tool for malware researchers and endpoint scanners to identify and classify malware families using binary and textual signatures.

- **[CrowdSec](https://github.com)**  
  Modern open-source, collaborative intrusion prevention system (IPS) analyzing host logs to block malicious behavior and share real-time community threat intelligence.

- **[AIDE (Advanced Intrusion Detection Environment)](https://github.com)**  
  Lightweight open-source file and directory integrity checker that builds cryptographic baselines to detect unauthorized system modifications and rootkits.

- **[Chkrootkit / Rkhunter](https://github.com)**  
  Classic open-source Unix/Linux security auditing utilities designed to scan endpoints for known rootkits, backdoors, and suspicious local file changes.

- **[OpenEDR (Comodo / Xcitium)](https://github.com)**  
  Open-source endpoint detection and response agent capturing granular telemetry events across Windows endpoints for behavioral analysis and threat hunting.

- **[GRR Rapid Response](https://github.com)**  
  Open-source incident response framework focused on remote live forensics, memory analysis, and artifact collection across enterprise endpoint fleets.

- **[Linux Malware Detect (Maldet)](https://github.com)**  
  Open-source malware scanner for Linux servers designed around threat data extracted from network edge intrusion detection systems.

- **[Sysmon for Linux / Sysmon Modular](https://github.com)**  
  Open-source Linux port of Microsoft Sysinternals System Monitor leveraging eBPF to log process creations, network connections, and file changes for SIEM/EDR ingestion.

### Additional Strong Open-Source Options

- **[SELinux / AppArmor](https://github.com)** for kernel-level Mandatory Access Control (MAC) confining applications and preventing privilege escalation exploits.
- **[Auditd (Linux Audit Framework)](https://github.com)** for deep kernel-level system call auditing and security event logging on Linux endpoints.
- **[MISP](https://github.com)** for open-source threat intelligence sharing to feed fresh IoCs and YARA rules into endpoint detection agents.
- **[Cuckoo Sandbox / CAPE Sandbox](https://github.com)** for automated open-source malware detonation and behavioral analysis of suspicious endpoint files.
- Many community **Sysmon configurations (SwiftOnSecurity / Olaf Hartong)** and **Sigma endpoint detection rules** for portable threat detection.

**Frameworks for building custom systems**: Combine **Wazuh** (HIDS/XDR + File Integrity Monitoring) with **ClamAV + YARA** (malware scanning), **Osquery + Fleet** (live endpoint posture), **Sysmon / Falco** (deep process & syscall telemetry), and **SELinux / AppArmor** (kernel confinement) for a layered open-source endpoint protection stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Open-source security tools (such as ClamAV, Wazuh, and Osquery) provide powerful detection, auditing, and active response capabilities, but achieving parity with commercial next-gen EPP/ransomware rollback requires tuning rules, kernel hardening (SELinux/AppArmor), and continuous threat-intelligence feeds.
