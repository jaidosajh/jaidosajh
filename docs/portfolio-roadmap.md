# Portfolio roadmap

Existing repositories: FortiGate security lab, Active Directory security lab, SysAdmin security toolkit and Security Tooling & OSINT Automation Lab. Prioritize live validation over repository count.

| Project | Status | Next milestone |
|---|---|---|
| FortiGate | Templates and offline tools | Validate on licensed isolated appliances |
| Active Directory | Blueprint and offline tools | Validate WEF, Sysmon and Sentinel |
| SysAdmin toolkit | Documented tools | Record authorized platform-specific results |
| Security tooling and OSINT | Offline modules published | Validate Restic and Ghidra; plan authorized API integrations |
| SOC incident response | Proposed | Build synthetic incident timeline and test triage |
| Azure cloud security | Proposed | Validate least privilege in a dedicated sandbox |
| Vulnerability management | Proposed | Compare synthetic before/after remediation reports |

## Publication checklist

- [ ] Verify certification credential URLs and expiration dates.
- [ ] Pin completed project repositories on the GitHub profile.
- [ ] Record live lab results without exposing sensitive information.
- [ ] Publish case studies with explicit synthetic/live provenance.
- [ ] Review public artifacts for secrets and customer identifiers.

Each new lab should have README.md, docs/, samples/, tests/ (where code exists), a license, .gitignore, and CI for offline checks. Never label a design as a deployed system.
