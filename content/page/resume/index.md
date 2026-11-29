---
title: "About & CV"
url: "/page/resume/"
description: "Mohamed Meddah — Application, API & Cloud Security Researcher, Systems Engineer, and M.E. Candidate in Cybersecurity."
---

# Mohamed Meddah

**Application, API & Cloud Security Researcher · Systems Engineer**  
Master of Engineering Candidate, Cybersecurity & Network Infrastructure (EMSI Marrakech) · Specialized Degree in Networks & Systems Administration (ISTA / OFPPT)

Marrakech, Morocco · [mohamed@meddah.systems](mailto:mohamed@meddah.systems) · [GitHub](https://github.com/mrmeddah) · [LinkedIn](https://linkedin.com/in/meddah) · [PGP Key](/pgp.asc)

<div class="hero-cta-group" style="margin: 1.8rem 0 2.2rem;">
  <a href="/cv.pdf" class="cta-primary" target="_blank">Download CV — English (PDF)</a>
  <a href="/cv-fr.pdf" class="cta-secondary" target="_blank">Télécharger CV — Français (PDF)</a>
  <a href="/sample-report/" class="cta-secondary">View Sample Deliverable</a>
</div>

---

## Profile

My background started in systems and network administration before moving into offensive security and cloud architecture. Having built, segmented, and hardened production infrastructure, I approach application and cloud security from the trust boundaries up: looking at how identity, authorization, routing, and deployment assumptions fail under real-world pressure.

Currently a **Master of Engineering (M.E.) Candidate in Cybersecurity & Network Infrastructure** at EMSI Marrakech, my work spans manual Web/API vulnerability research, agentic security tooling, cloud infrastructure security, and detection engineering.

---

## What I Do

* **Application & API Vulnerability Research:** Manual grey-box testing focused on multi-tenant authorization flaws (BOLA/IDOR), OAuth 2.0 / OIDC SSO account takeover chains, Server-Side Request Forgery (SSRF), and business logic bypasses across SaaS and enterprise APIs.
* **Agentic Security Tooling:** Building scoped, evidence-driven research harnesses that combine LLM orchestration with deterministic scope enforcement, blind validation, and reproducible reporting.
* **Cloud & Infrastructure Security:** Architecting and hardening hybrid cloud environments using Terraform IaC, Ansible CIS benchmarks, Entra ID / Keycloak SSO, WireGuard, and SIEM detection engineering (Microsoft Sentinel KQL, Wazuh).
* **Network & Systems Engineering:** Designing and troubleshooting Linux/Windows environments, Active Directory, pfSense/IPsec segmentation, and BGP EVPN/VXLAN datacenter fabrics.

---

## Selected Achievements & Engineering Work

### PRAETOR: An Agentic Web/API Vulnerability Research Harness (2026)
*Python · Strix · Model Context Protocol (MCP) · LLM Agents · JSON · unittest*

Built a 37-module (~11.7k LOC) Python harness wrapping Strix into a scoped, evidence-first Web/API vulnerability research workflow, driven by **Offsecpsy** (my 23-playbook offensive-security methodology with 48 templates, 48 Nuclei templates, and 53 wordlists).
* Engineered a 13-stage resumable pipeline with a durable target map, impact-ranked focus planner, one-target hunter, blind validator, reportability gate, 12-pattern chain engine, and cross-run memory.
* Implemented 33 scoped MCP tools and 47 unit tests with independent scope enforcement in both the MCP layer and validator, fail-closed OSINT allowlisting, operator approval gates for destructive actions, and explicit delimiting of target-controlled text.
* Evaluated across 24 runs (2.6B tokens, ~$25 model spend), producing 35 validation records (18 confirmed, 4 rejected, 13 inconclusive) and 19 triage records, including four validated, report-ready findings: three High and one Medium (`CWE-647`, `CWE-306`, `CWE-639`, `CWE-918`).

### Vulnerability Research & Bug Bounty (HackerOne · Intigriti · Bugcrowd)
Active independent researcher across public and private programs (targets anonymized per disclosure terms):
* **Critical (CVSS 9.1) — SaaS Platform:** Chained unauthenticated account creation with a production Django `DEBUG` traceback leaking AWS and PostgreSQL credentials plus a live JWT, leading to cross-tenant BOLA/IDOR PII exfiltration (`CWE-200`, `CWE-284`).
* **Critical — Global E-Commerce Infrastructure:** Identified unauthenticated exposure of live AI API keys, search credentials, and internal endpoints (`CWE-548`).
* **High — Artifact Repository (GitLab SSO):** Exploited an OAuth `redirect_uri` validation bypass yielding 1-click account takeover (`CWE-601`).
* **High (CVSS 8.2) — Global Advertising Platform:** Bypassed Host header authentication to achieve unauthenticated SSRF against a live internal Kubernetes microservice (`CWE-918`).

### Security & Infrastructure Engineering Projects
* **Adversary Simulation & Detection Engineering Lab (2026):** Executed 5 end-to-end attack chains across 13 MITRE ATT&CK techniques in Azure and Containerlab (Terraform, Impacket, BloodHound, AADInternals), paired with Microsoft Sentinel KQL detection rules and coverage gap analysis.
* **DevSecOps CI/CD Security Pipeline (2026):** Automated Secure SDLC workflow in GitHub Actions integrating SAST (Semgrep), DAST (OWASP ZAP), secrets scanning (truffleHog), and container CVE scanning (Trivy) with strict build gates.
* **Zero-Trust Distributed Storage System (2026):** Content-addressed mini-IPFS in Go and Java featuring client-side AES-256-GCM encryption (`libsodium`), Merkle DAG integrity, 3-node replication, Attribute-Based Encryption (ABE), and Ed25519 JWT Proof-of-Possession anti-replay.
* **EVPN/VXLAN Spine-Leaf Datacenter Fabric (2025–2026):** Built a BGP EVPN overlay on an OSPF underlay using Linux networking and FRRouting in GNS3, validated via Wireshark with documented BGP route-poisoning and frame-injection attack surfaces ([Read Walkthrough](/post/infrastructure/evpn-vxlan-datacenter-fabric/)).

---

## Industry & Infrastructure Experience

| Role & Organization | Period | Key Contributions |
| :--- | :--- | :--- |
| **Information Security Intern** — Municipality of El Kelaa des Sraghna (ICT Logistics) | Jul 2026 – Sep 2026 | Architected a hybrid Azure PoC (App Service, PostgreSQL, Key Vault) via Terraform IaC; hardened hosts with Ansible CIS benchmarks; deployed Wazuh SIEM, Keycloak SSO/OIDC, and WireGuard; ran Trivy/OpenVAS vulnerability management; authored ISO 27001:2022 ISMS documentation (STRIDE, risk register, 93-control SoA, IR playbook) aligned with Moroccan Laws 05-20 and 09-08. |
| **Systems Development & Administration Intern** — Municipality of El Kelaa des Sraghna | Aug 2025 – Sep 2025 | Built a Django REST and React citizen request platform integrated with the national Chikaya workflow with RBAC department routing and Linux administration. |
| **Independent Contractor (Data Curator)** — Veeva Systems (Remote) | Mar 2024 – Sep 2024 | Delivered high-accuracy data validation and compliance integrity across multi-client pharmaceutical CRM pipelines under SLA expectations. |
| **IT Infrastructure Intern** — Menara Prefa | Apr 2024 – May 2024 | Deployed pfSense firewalling (packet filtering, NAT, segmentation), site-to-site IPsec VPN, and enterprise LAN switching/routing. |

---

## Core Technical Stack

* **Offensive & Application Security:** Web/API Penetration Testing, BOLA/IDOR, OAuth 2.0 / OIDC, SSRF, GraphQL, Active Directory (BloodHound, ADCS, NTLM Relay), Burp Suite Pro, Nuclei, ffuf, httpx, Subfinder, Amass, truffleHog, Semgrep, OWASP ZAP.
* **Cloud, IaC & Detection:** Microsoft Azure (Entra ID, Key Vault, App Service, Sentinel, KQL), AWS (EC2, VPC, IAM, S3, GuardDuty), Terraform, Ansible (CIS Benchmarks), Docker, GitHub Actions, Wazuh SIEM, Trivy, OpenVAS, Sysmon.
* **Networking & Systems:** Linux (Debian/Ubuntu/Kali), Windows Server, Active Directory, BGP, OSPF, EVPN/VXLAN, pfSense, WireGuard, IPsec VPN, Wireshark, GNS3, FRRouting.
* **Engineering & Languages:** Python, Go, Java, JavaScript, Bash, PowerShell, Django REST, React, Model Context Protocol (MCP), LLM Agent Harnesses.

---

## Education, Certifications & Distinctions

* **Master of Engineering (M.E.) Candidate in Cybersecurity & Network Infrastructure** — EMSI Marrakech (2024 – Expected Mid-2027)
* **Specialized Technician Diploma in Network & Systems Administration** — ISTA / OFPPT Marrakech (2022 – 2024)
* **AWS Certified Cloud Practitioner (CLF-C02)** — Amazon Web Services (July 2026) · [Verification](/page/certs/)
* **SecDojo National CTF (DGSSI)** — Ranked #100 / 3,500+ participants nationally (Top 3%, April 2026)
* **Languages:** Arabic (Native), French (Professional — CEFR B2), English (Professional — CEFR C1)
