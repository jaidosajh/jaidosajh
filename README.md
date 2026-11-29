![Jai Dosajh — Cybersecurity and Systems Administration](assets/banner.svg)

# Jai Dosajh

### Cybersecurity Analyst | Security-Focused Systems Administrator

I secure and support Windows and Linux environments, with hands-on experience in incident response, Fortinet firewall administration, vulnerability remediation, endpoint security, and infrastructure operations. I build practical automation in Python, PowerShell, and Bash to make security work more repeatable.

Based in Durham, North Carolina · [LinkedIn](https://www.linkedin.com/in/jai-dosajh-7434b3137) · [Email](mailto:jaidosajh@gmail.com)

## Career highlights

| Impact | Credentials | Portfolio |
| --- | --- | --- |
| ~30% reduction in critical vulnerabilities (professional experience) | 3 certifications listed | 4 public security projects |

## What I work on

- **Security operations:** NIST-based incident response, threat detection, log analysis, vulnerability management, endpoint protection, and hardening
- **Network security:** FortiGate administration, firewall policies, NAT, site-to-site and remote-access VPN, VLAN segmentation, routing, and access control
- **Systems administration:** Windows Server, Linux, Active Directory, Group Policy, DNS, DHCP, Microsoft 365, and Google Workspace
- **Virtualization and resilience:** Hyper-V, Proxmox, VM provisioning, resource management, backup, and recovery
- **Automation:** Python, PowerShell, Bash, and Rewst

## Technical stack

**Security & networking**  
![Fortinet](https://img.shields.io/badge/Fortinet-334155?style=flat-square) ![Tenable Nessus](https://img.shields.io/badge/Tenable%20Nessus-334155?style=flat-square) ![Incident Response](https://img.shields.io/badge/Incident%20Response-334155?style=flat-square) ![VLANs](https://img.shields.io/badge/VLANs-334155?style=flat-square) ![VPN](https://img.shields.io/badge/VPN-334155?style=flat-square)

**Infrastructure**  
![Windows Server](https://img.shields.io/badge/Windows%20Server-1e40af?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-1e40af?style=flat-square) ![Active Directory](https://img.shields.io/badge/Active%20Directory-1e40af?style=flat-square) ![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-1e40af?style=flat-square) ![Hyper-V](https://img.shields.io/badge/Hyper--V-1e40af?style=flat-square) ![Proxmox](https://img.shields.io/badge/Proxmox-1e40af?style=flat-square)

**Automation**  
![Python](https://img.shields.io/badge/Python-0369a1?style=flat-square) ![PowerShell](https://img.shields.io/badge/PowerShell-0369a1?style=flat-square) ![Bash](https://img.shields.io/badge/Bash-0369a1?style=flat-square) ![Rewst](https://img.shields.io/badge/Rewst-0369a1?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0369a1?style=flat-square)

## Featured projects

### [FortiGate Security Lab](https://github.com/jaidosajh/fortigate-security-lab)
A documented two-site firewall lab with VLAN segmentation, least-privilege policies, IPsec VPN templates, a Python policy auditor, and synthetic-log triage. Includes a traffic matrix, build and validation guides, tests, and CI. **Configuration templates are still awaiting live-device validation.**

### [Active Directory Security & Detection Lab](https://github.com/jaidosajh/active-directory-security-lab)
An isolated AD lab blueprint with read-only identity inventory, WEF/Sysmon setup guidance, Sigma examples, synthetic event triage, an investigation case study, and Microsoft Sentinel KQL examples. **Windows-host and Sentinel validation are still pending.**

### [SysAdmin Security Toolkit](https://github.com/jaidosajh/sysadmin-security-toolkit)
A collection of defensive tools for Windows and Linux administration, with synthetic examples, tests, and documentation for security operations and routine systems checks.

### [Security Tooling & OSINT Automation Lab](https://github.com/jaidosajh/security-tooling-lab)
A modular defensive tooling portfolio featuring Restic encrypted backup and recovery drills, Ghidra headless static analysis of a self-authored C program, and Python-based offline OSINT indicator correlation. Includes synthetic fixtures, tests, documentation and CI. **Live Restic and Ghidra validation remains pending; live OSINT collection is not implemented.**

## Integrated lab architecture

A proposed isolated virtual security environment connecting network segmentation, identity services and centralized event collection. **Design only — not yet deployed.**

```mermaid
flowchart TD
  F[FortiGate lab firewall] --> U[VLAN 10 - Endpoints]
  F --> S[VLAN 20 - AD and DNS]
  F --> G[VLAN 30 - Guest]
  F --> M[VLAN 99 - Management and collector]
  U -->|Event forwarding| M
  S -->|Event forwarding| M
```

[Architecture and acceptance criteria](docs/lab-architecture.md) · [Portfolio roadmap](docs/portfolio-roadmap.md)

## Experience

**Cyber Security Analyst / Systems Administrator · Sam IT Solutions**  
*September 2023 – Present*

- Lead NIST-based incident response for ransomware, credential theft, and lateral movement by analyzing endpoint, firewall, and authentication logs.
- Administer Fortinet FortiGate firewalls across multi-site environments, including policies, NAT, VPNs, segmentation, and access control.
- Perform vulnerability assessments with Tenable Nessus and coordinate remediation and patching; helped reduce critical vulnerabilities by approximately **30%**.
- Administer Windows and Linux servers, Active Directory, Group Policy, DNS/DHCP, and file services with a focus on secure configuration and least privilege.
- Support Hyper-V and Proxmox environments, endpoint security, and automation for log analysis, triage, and remediation.

**Graduate Assistant – Lead Simulation Technician & IT Technician · Minnesota State University, Mankato**  
*October 2021 – May 2023*

- Supported lab infrastructure, workstations, networking, AV equipment, Windows systems, user accounts, and permissions.
- Deployed and troubleshot simulation software and hardware, helping maintain availability and reduce downtime.

## Certifications

- **Microsoft Certified: Azure AI Engineer Associate** — June 2026
- **Fortinet FortiGate 7.4 Administrator** — January 2025
- **NinjaOne Certified Technician | MSP** — July 2024

Credential verification links will be added once the individual public credential URLs and validity are confirmed.

## Technical case studies

[Identity detection, network policy review and vulnerability remediation](docs/case-studies.md) — synthetic investigations and proposed validation work.

## Education

- **M.S., Information Technology and Project Management** — Indiana Wesleyan University, 2025–2026
- **M.S., Information Technology and Cyber Security** — Minnesota State University, Mankato, 2021–2024
- **B.Tech, Information Technology** — Manipal University Jaipur, 2015–2019

## GitHub activity

[View public repositories](https://github.com/jaidosajh?tab=repositories) · [View contribution activity](https://github.com/jaidosajh)

[![GitHub public stats](https://github-readme-stats.vercel.app/api?username=jaidosajh&show_icons=true&hide_rank=true&theme=transparent)](https://github.com/jaidosajh)

---

I use this profile to share practical security and systems engineering work. Portfolio examples use synthetic or authorized test data.
