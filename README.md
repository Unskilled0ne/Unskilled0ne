# Hi, I'm Vasilis Tsiamouras 👋

**Offensive Security & SecOps Engineer**  
*Detection & Response, Cloud and Kubernetes Security, and AI Red-Teaming*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vasilis-tsiamouras/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![AWS](https://img.shields.io/badge/AWS-IAM-FF9900?style=flat&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)](https://www.kernel.org/)

---

## 🎯 About Me

I am a cybersecurity engineer and Computer Science student at the University of Thessaly. My work centers on building deterministic security tools across both offensive and defensive disciplines: automated incident response orchestration, graph-based cloud privilege escalation analysis, and adversarial AI evaluation.

- 🔭 **Current Focus:** Graph-based cloud attack paths (AWS IAM) and adversarial testing of tool-using AI agents.
- 🛡️ **Specializations:** Security Orchestration, Automation & Response (SOAR), Penetration Testing, Cloud Identity Governance, and Application Security.
- 💬 **Ask me about:** Python for SecOps, MITRE ATT&CK / ATLAS frameworks, containerized CTF challenges, and LLM guardrails.

---

## 🚀 Security Projects

My tools live in three repositories grouped by discipline, followed by the control-proof labs and the homelab they run on. Every tool is proven in CI against a real engine, kernel, directory or cluster, not a mock.

### [defense-stack](https://github.com/Unskilled0ne/defense-stack): detection, deception and response

| Project | Domain | What it does |
| :--- | :--- | :--- |
| **[Cinder](https://github.com/Unskilled0ne/defense-stack/tree/main/cinder)** | DFIR & Incident Response | Linux triage from one command: tamper-evident evidence bundles (SHA-256 manifest, chain-of-custody record, redacted shadow), a merged filesystem/auth/wtmp/package timeline, and 49 ATT&CK-mapped persistence checks. CI plants an SSH brute force and 18 persistence techniques and requires every finding, while clean Debian/Ubuntu must stay silent. |
| **[Nightjar](https://github.com/Unskilled0ne/defense-stack/tree/main/nightjar)** | Runtime Security (eBPF) | eBPF runtime sensor written from scratch: CO-RE kernel programs in C, a Go userspace on `cilium/ebpf`, and eight detections proven by loading the sensor into a real kernel on every CI run. |
| **[Detection-Forge](https://github.com/Unskilled0ne/defense-stack/tree/main/detection-forge)** | Detection Engineering | Sigma-to-Wazuh compiler for a SIEM with no official backend: 114 Sigma rules compile to 179 Wazuh rules, and 166 compiled branches are proven in a real Wazuh engine on every CI run. |
| **[Specimen](https://github.com/Unskilled0ne/defense-stack/tree/main/specimen)** | Malware Analysis & CTI | Triage for honeypot-captured malware: cross-architecture sandbox detonation, YARA-X, ATT&CK mapping backed by syscall evidence, and STIX 2.1 publishing to OpenCTI. |
| **[Aegis-SOAR](https://github.com/Unskilled0ne/defense-stack/tree/main/aegis-soar)** | SecOps & IR | Incident response orchestration with LLM triage and human approval gates; real response drivers for nftables, Wazuh active response, Okta, Entra ID and TheHive, with Slack/Discord notifications. |
| **[ShadowPot](https://github.com/Unskilled0ne/defense-stack/tree/main/shadowpot)** | Deception & SIEM | Interactive SSH honeypot and payload trap with SSRF-safe capture, a live telemetry dashboard and Wazuh decoders; signed image with SBOM and provenance. |
| **[Pi4-NDR-Sensor](https://github.com/Unskilled0ne/defense-stack/tree/main/pi4-ndr-sensor)** | Network Detection | Network detection on a Raspberry Pi 4: Suricata and Zeek with IP and domain IOC matching and a forwarder into the SOAR pipeline. |
| **[Effigy](https://github.com/Unskilled0ne/defense-stack/tree/main/effigy)** · **[Harbinger](https://github.com/Unskilled0ne/defense-stack/tree/main/harbinger)** | Purple Team & Threat Intel | Effigy detonates ATT&CK techniques under a syscall sensor and scores detection coverage; Harbinger matches a STIX 2.1 feed against event streams, known-bad flagged and benign silent. |
| **[NIST-CSF Assessment](https://github.com/Unskilled0ne/defense-stack/tree/main/nist-csf-assessment)** | GRC & Governance | NIST CSF 2.0 assessment with POA&M reporting; `--evidence` reads findings from the other tools and maps them to CSF subcategories. |

### [offensive](https://github.com/Unskilled0ne/offensive): attack paths

| Project | Domain | What it does |
| :--- | :--- | :--- |
| **[CloudPath](https://github.com/Unskilled0ne/offensive/tree/main/cloudpath)** | Cloud Security | AWS IAM privilege-escalation graph with real per-statement policy evaluation (Deny, resource scoping, permission boundaries) and 20 escalation rules; reads an account live with read-only credentials or works offline from an export. |
| **[Revenant](https://github.com/Unskilled0ne/offensive/tree/main/revenant)** | Active Directory | Stands up a Samba AD DC seeded with Kerberoasting, AS-REP roasting, ACL abuse and DCSync misconfigurations, audits it from a low-privilege foothold, hardens it and re-audits to zero. |
| **[Kube-Gauntlet](https://github.com/Unskilled0ne/offensive/tree/main/kube-gauntlet)** | Kubernetes Security | Every attack must succeed with proof in an open namespace and be stopped by the right control in a hardened one (Kyverno CEL admission policies, Tetragon eBPF enforcement, API audit-log detection). |

### [ai-redteam](https://github.com/Unskilled0ne/ai-redteam): LLM and agent security

| Project | Domain | What it does |
| :--- | :--- | :--- |
| **[LLM Red-Team Suite](https://github.com/Unskilled0ne/ai-redteam/tree/main/llm-redteam-suite)** | AI / AppSec | Probes across the OWASP LLM Top 10 against a deliberately vulnerable assistant, unprotected and behind layered guardrails, benchmarked against a real model in CI. |
| **[Agent Breaker](https://github.com/Unskilled0ne/ai-redteam/tree/main/agent-breaker)** | Agentic AI Red-Team | Hijacks a tool-using agent through the email, web pages and MCP tool descriptions it reads, and measures how far five layers of mitigation stop it. |
| **[AI-CTF-Platform](https://github.com/Unskilled0ne/ai-redteam/tree/main/ai-ctf-platform)** | AI & AppSec CTF | Multi-team containerised CTF with progressive challenges across prompt injection, RAG persona impersonation, IDOR and SSRF, with HMAC-derived per-team flags. |

### Security control proofs

| Repository | What it holds |
| :--- | :--- |
| **[hardening-labs](https://github.com/Unskilled0ne/hardening-labs)** | 15 labs that each prove one control both ways in CI (supply chain, IaC, Kubernetes manifests, container hardening, Vault, HTTP edge): the control must reject the insecure version and accept the fixed one. |
| **[appsec-gates](https://github.com/Unskilled0ne/appsec-gates)** | 77 application-security guards in one Python package, plus an AST scanner with SARIF output and a GitHub Action that flags the unsafe patterns they replace. |
| **[snare](https://github.com/Unskilled0ne/snare)** · **[portcullis](https://github.com/Unskilled0ne/portcullis)** · **[sluice](https://github.com/Unskilled0ne/sluice)** · **[tessera](https://github.com/Unskilled0ne/tessera)** | Suricata rules against crafted PCAPs, OWASP CRS in front of an app, default-deny DNS egress and mutual TLS, each proven both ways. |

### [Homelab](https://github.com/Unskilled0ne/homelab): where it all runs

Docker Compose stacks deployed by GitOps (Doco-CD), SOPS-encrypted secrets, Authentik SSO with enforced MFA, Wazuh, CrowdSec, OpenCTI, Prometheus/Grafana and a host nftables firewall. CI replays detections through real engines and Trivy-scans every image.

---

## 🛠️ Technical Arsenal

```
├── Offensive Security   : Penetration Testing, Web App Security (OWASP Top 10), Wireless Attacks (802.11), Privilege Escalation
├── Defensive & SecOps   : DFIR & Evidence Handling, Detection Engineering (Sigma, Wazuh), SOAR, eBPF Runtime Detection, Threat Intel (STIX/OpenCTI)
├── Cloud & Infra        : AWS IAM, Kubernetes (Kyverno, Tetragon), Docker, GitOps, nftables, Linux System Administration
├── AI & AppSec Defense  : Prompt Injection Mitigation, Delimiter Encapsulation, RBAC Tool Guardrails, MITRE ATLAS Mapping
└── Development          : Python, Go, C (eBPF), Bash, GitHub Actions CI with tests that run real engines
```

---

## 📬 Connect With Me

- **LinkedIn:** [linkedin.com/in/vasilis-tsiamouras](https://www.linkedin.com/in/vasilis-tsiamouras/)
- **GitHub:** [@Unskilled0ne](https://github.com/Unskilled0ne)
