---
title: "Demonstration Security Assessment"
description: "Sanitized multi-tenant B2B SaaS and cloud infrastructure penetration test deliverable."
date: 2026-11-26
url: "/sample-report/"
slug: "sample-report"
math: true
---

## Executive Overview

This sanitized, 20-page deliverable illustrates the manual grey-box assessment methodology, evidence rigor, and compliance attestation structure developed through real-world vulnerability research across SaaS APIs, OAuth identity brokers, AI agent gateways, and cloud infrastructure.

<div class="deliverable-download-box" style="display: flex; gap: 1rem; margin: 2rem 0; flex-wrap: wrap;">
  <a href="/files/sample-pentest-report.pdf" class="btn btn-primary" target="_blank" style="padding: 0.8rem 1.5rem; background: var(--brand-accent, #2563EB); color: white; border-radius: 6px; text-decoration: none; font-weight: 600;">
    📄 Download Full Redacted Report (PDF)
  </a>
  <a href="/files/sample-pentest-teaser.pdf" class="btn btn-secondary" target="_blank" style="padding: 0.8rem 1.5rem; border: 1px solid var(--card-border, #1E293B); color: var(--card-text-color-main); border-radius: 6px; text-decoration: none; font-weight: 600;">
    ⚡ Download Executive Teaser (PDF)
  </a>
</div>

### Scope & Compliance Alignment

* **Standards Evaluated:** OWASP WSTG v4.2, OWASP API Top 10, NIST SP 800-115
* **Compliance Framework Mapping:** SOC 2 Type II (CC4.1, CC6.1, CC6.6, CC7.1) · ISO 27001 (Annex A 8.8, 8.29)
* **Testing Boundary:** Primary web application, authenticated REST/GraphQL APIs, OAuth 2.0 SSO identity broker, Model Context Protocol (MCP) AI gateway, and Kubernetes ingress.

### Findings Summary (7 Identified · 7 Remediated)

| Ref ID | Severity | Finding Title | CVSS v3.1 | Remediation Status |
| :--- | :--- | :--- | :---: | :---: |
| **SEC-01** | High | Cross-Tenant BOLA/IDOR on Attendee Endpoints | 7.7 | ✅ Verified Remediated |
| **SEC-02** | High | Unauthenticated Tenant & Administrator Provisioning | 8.2 | ✅ Verified Remediated |
| **SEC-03** | High | Application Debug Mode Credential & Secret Leak | 7.5 | ✅ Verified Remediated |
| **SEC-04** | High | OAuth 2.0 `redirect_uri` Validation Bypass Account Takeover | 8.1 | ✅ Verified Remediated |
| **SEC-05** | High | Host-Header SSRF Bypassing Ingress to K8s Services | 8.2 | ✅ Verified Remediated |
| **SEC-06** | Medium | MCP AI Gateway Indirect Prompt Injection via SSE | 6.9 | ✅ Verified Remediated |
| **SEC-07** | High | Publicly Exposed Swagger UI Leaking Cloud Storage Secrets | 8.2 | ✅ Verified Remediated |

### The Breach Chain

The technical highlight of this assessment demonstrated how three distinct flaws cascaded into a complete cross-tenant platform breach:

$$\text{SEC-02 (Unauth Account Creation)} \longrightarrow \text{SEC-03 (Debug Leak)} \longrightarrow \text{SEC-01 (Cross-Tenant BOLA)}$$

An unauthenticated external attacker registered an unauthorized account, triggered a debug stack trace leaking the database credentials and JWT signing keys, and abused object-level authorization (BOLA) to exfiltrate all tenant records.

### Included Deliverables

In addition to detailed vulnerability findings and developer-ready patch code, this deliverable includes:

1. **Signed Remediation Attestation Letter (Appendix A):** Standalone letter for enterprise security review and compliance auditors (Vanta, Drata, SafeBase).
2. **Penetration Testing Policy Template (Appendix B):** Standard operating procedure for formal audit records.
