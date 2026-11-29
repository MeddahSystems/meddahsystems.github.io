---
title: "Engineering Labs"
description: "Systems engineering, cloud infrastructure, adversary simulation, and offensive security lab architectures."
url: "/projects/"
---

## Agentic Security & Research Tooling

### [PRAETOR: An Agentic Web/API Vulnerability Research Harness](/post/offensive/praetor-agentic-vulnerability-research-harness/)
`Python` · `Strix` · `Model Context Protocol (MCP)` · `LLM Agents` · `Offsecpsy` · `unittest`

A 37-module (~11.7k LOC) Python harness wrapping Strix into a scoped, evidence-first Web/API vulnerability research workflow: 13-stage resumable pipeline, durable target map, impact-ranked focus planner, one-target hunter, blind live validator, reportability gate, 12-pattern chain engine, 33 scoped MCP tools with fail-closed OSINT allowlisting, and 47 unit tests. Driven by **Offsecpsy** (23 playbooks, 48 templates, 48 Nuclei templates, 53 wordlists). Across 24 runs (2.6B tokens, ~$25 model spend), produced 35 validation records (18 confirmed) and four validated, report-ready findings (3 High, 1 Medium: `CWE-647`, `CWE-306`, `CWE-639`, `CWE-918`).

## Infrastructure & Systems Engineering

### [EVPN/VXLAN Spine-Leaf Datacenter Fabric](/post/infrastructure/evpn-vxlan-datacenter-fabric/)
`FRRouting` · `GNS3` · `BGP EVPN` · `OSPF` · `Linux iproute2` · `Wireshark`

Full EVPN/VXLAN overlay fabric built on native Linux networking and FRRouting with OSPF underlay, BGP EVPN Route Reflector control plane, Wireshark packet validation, and BGP route poisoning attack surface analysis.

---

## Security & Detection Engineering Labs

### Adversary Simulation & Detection Engineering Lab
`Azure` · `Terraform` · `Microsoft Sentinel` · `KQL` · `Impacket` · `AADInternals`

Five end-to-end attack chains across 13 MITRE ATT&CK techniques — phishing-to-domain compromise, Entra ID identity attacks, on-prem-to-cloud lateral movement via PRT abuse, and persistence via backdoor Service Principal — paired with KQL analytic rules and coverage gap analysis.

### DevSecOps CI/CD Security Pipeline
`GitHub Actions` · `Semgrep` · `Trivy` · `OWASP ZAP` · `truffleHog` · `Docker`

Secure SDLC pipeline integrating SAST, DAST, secrets scanning, and container image CVE scanning with automated build gates rejecting critical exposures.

### Zero-Trust Distributed Storage System
`Go` · `Java` · `libsodium` · `AES-256-GCM` · `ABE` · `JWT Ed25519`

Content-addressed distributed storage (mini-IPFS) with client-side AES-256-GCM encryption, Merkle DAG integrity verification, 3-node replication, Attribute-Based Encryption, and nonce-based anti-replay Proof-of-Possession tokens.

---

## Domain Skill References

* [Cloud Security Architecture](/page/cloud-security/) — Azure CSPM, Entra ID, AWS GuardDuty/IAM, Terraform IaC, Ansible CIS hardening
* [Offensive Security & Bug Bounty](/page/offensive-security/) — Web/API pentesting, OAuth 2.0, BOLA/IDOR, SSRF, Active Directory
* [Detection Engineering & GRC](/page/detection-grc/) — Microsoft Sentinel, Wazuh SIEM, KQL, STRIDE, ISO 27001:2022, DORA, NIS2
* [Network Infrastructure](/page/network-infra/) — BGP, OSPF, EVPN/VXLAN, pfSense, WireGuard/IPsec, GNS3
