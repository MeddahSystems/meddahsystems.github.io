---
title: "About"
description: "Mohamed Meddah — Application, API & Cloud Security Researcher, Systems Engineer, and M.E. Candidate in Cybersecurity."
---

### Background & Approach

Cybersecurity came through infrastructure. Before studying offensive security, I spent time building networks, managing Linux and Windows servers, configuring firewalls, and troubleshooting production environments. That foundation shapes how I read attack surfaces: I look for what is implicitly trusted, what is assumed between layers, and what breaks when those assumptions are tested.

I am currently a **Master of Engineering (M.E.) Candidate in Cybersecurity & Network Infrastructure** at EMSI Marrakech, building on a **Specialized Technician Diploma in Networks & Systems Administration** (ISTA / OFPPT). My work bridges systems engineering and manual application security—moving from network protocols and cloud infrastructure to API authorization logic and agentic security tooling.

### Research & Engineering Work

* **Agentic Security Tooling ([PRAETOR](/page/resume/)):** Built a 37-module (~11.7k LOC) Python research harness on top of Strix with a 13-stage resumable pipeline, 33 scoped MCP tools, blind live validation, a reportability gate, and cross-run memory—driven by **Offsecpsy**, a 23-playbook offensive-security methodology. Across 24 test runs, it produced 35 validation records and four validated, report-ready findings (`CWE-647`, `CWE-306`, `CWE-639`, `CWE-918`).
* **Production Vulnerability Research:** Active researcher on HackerOne, Intigriti, and Bugcrowd with confirmed findings across SaaS, e-commerce, and advertising infrastructure—including a CVSS 9.1 Django `DEBUG` credential-leak-to-BOLA chain, OAuth `redirect_uri` account takeover, and Host-header SSRF into an internal Kubernetes microservice.
* **Cloud & Infrastructure Engineering:** Designed and hardened hybrid Azure architectures (Terraform IaC, Ansible CIS benchmarks, Wazuh SIEM, Keycloak SSO/OIDC, WireGuard), built an EVPN/VXLAN Spine-Leaf fabric in FRRouting/GNS3, and engineered a 13-technique MITRE ATT&CK adversary simulation and Sentinel KQL detection lab.

### This Site

This site serves as a public research archive and engineering lab notebook—documenting reproducible vulnerability research, infrastructure walkthroughs, and methodology notes.

* [Demonstration Security Assessment](/sample-report/) — Sanitized 20-page sample penetration test deliverable.
* [Engineering Labs](/projects/) — Infrastructure, detection, DevSecOps, and cryptography architectures.
* [About & CV](/page/resume/) — Full technical track, experience, and downloadable English/French CVs.
