# Integrated security lab — proposed design

Status: design only; not deployed. Existing standalone FortiGate and AD labs retain their own documented addressing. This integration is a separate future design, not a claim that those configurations interoperate unchanged.

```mermaid
flowchart TD
  T[Isolated test transit] --> F[FortiGate lab firewall]
  F --> U[VLAN 10 - test endpoints]
  F --> S[VLAN 20 - AD and DNS]
  F --> G[VLAN 30 - guest tests]
  F --> M[VLAN 99 - management and collector]
  U -->|Selected event forwarding| M
  S -->|Selected event forwarding| M
  M --> Q[Offline synthetic analysis]
```

Use private virtual switches on Proxmox or Hyper-V; no production or bridged uplink. Deny inter-VLAN flows by default and document explicit DNS, domain membership and event forwarding requirements before allowing them. Keep administrative access on the management segment. Do not expose management interfaces to test transit. Use unique lab credentials outside Git.

## Acceptance criteria

- Confirm guest isolation and intended domain services using benign connectivity tests.
- Confirm authorized management access and denial from endpoint networks.
- Confirm event delivery and timestamp alignment.
- Capture sanitized evidence, software versions, expected/observed results and rollback steps.
- Validate each standalone lab before integration; review addressing and firewall rules anew.

## Evidence

No live evidence collected yet. Record date, test ID, expected outcome, observed outcome, pass/fail, limitations and sanitized evidence path.
