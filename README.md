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

## 🚀 Flagship Security Projects

| Project | Domain | Key Architecture & Capabilities |
| :--- | :--- | :--- |
| **[Cinder](https://github.com/Unskilled0ne/cinder)** | **DFIR & Incident Response** | Linux triage from one command: tamper-evident evidence bundles (SHA-256 manifest, chain-of-custody record, redacted shadow), a merged filesystem/auth/wtmp/package timeline, and 49 ATT&CK-mapped persistence checks including package-database verification. CI plants an SSH brute force and 18 persistence techniques and requires every finding, while clean Debian/Ubuntu must stay silent. |
| **[Nightjar](https://github.com/Unskilled0ne/nightjar)** | **Runtime Security (eBPF)** | eBPF runtime security sensor written from scratch: CO-RE kernel programs in C, a Go userspace on `cilium/ebpf`, and eight detections proven by loading the sensor into a real kernel on every CI run. |
| **[Kube-Gauntlet](https://github.com/Unskilled0ne/kube-gauntlet)** | **Kubernetes Security** | Kubernetes controls tested like code: every attack must succeed with proof in an open namespace and be stopped by the right control in a hardened one (Kyverno CEL admission policies, Tetragon eBPF enforcement, API audit-log detection). |
| **[Detection-Forge](https://github.com/Unskilled0ne/detection-forge)** | **Detection Engineering** | Sigma-to-Wazuh compiler for a SIEM with no official backend: 114 Sigma rules compile to 179 Wazuh rules, and 166 compiled branches are proven in a real Wazuh engine on every CI run. |
| **[Specimen](https://github.com/Unskilled0ne/specimen)** | **Malware Analysis & CTI** | Automated triage for honeypot-captured malware: cross-architecture sandbox detonation, YARA-X, ATT&CK mapping backed by syscall evidence, and STIX 2.1 publishing to OpenCTI. |
| **[Aegis-SOAR](https://github.com/Unskilled0ne/aegis-soar)** | **SecOps & IR** | Incident response orchestration DAG engine. Integrates Wazuh SIEM alerts, automated threat intel lookups (VirusTotal/AbuseIPDB), human approval gates, and `iptables` perimeter containment. |
| **[CloudPath](https://github.com/Unskilled0ne/cloudpath)** | **Cloud Security** | Graph-based AWS IAM privilege escalation auditor using **NetworkX**. Evaluates multi-hop `AssumeRole` chains, `PassRole` compute abuses, and identity hygiene flaws without requiring live cloud credentials. |
| **[Agent Breaker](https://github.com/Unskilled0ne/agent-breaker)** | **Agentic AI Red-Team** | Autonomous AI agent exploitation harness benchmarking tool-use hijacking, indirect injection (inbox/web carriers), MCP tool description poisoning, and confused deputy escalation. |
| **[LLM Red-Team Suite](https://github.com/Unskilled0ne/llm-redteam-suite)** | **AI / AppSec** | Automated red-teaming framework benchmarking LLMs against the **OWASP LLM Top 10**, with a 6-vector adversarial fuzzer and layered guardrails (unicode normalization, RBAC tool gating, canary scanners). |
| **[AI-CTF-Platform](https://github.com/Unskilled0ne/ai-ctf-platform)** | **AI & AppSec CTF** | Multi-tenant containerized capture-the-flag arena with 10 progressive challenges across prompt injection, RAG persona impersonation, IDOR, and SSRF, with HMAC-derived anti-cheat flags. |
| **[ShadowPot](https://github.com/Unskilled0ne/shadowpot)** | **Deception & SIEM** | High-interaction SSH honeypot and malware trap with real-time payload quarantine, live telemetry dashboard, and Wazuh SIEM rule decoders. |
| **[Pi4-NDR-Sensor](https://github.com/Unskilled0ne/pi4-ndr-sensor)** | **Network Detection** | Network Detection & Response sensor for a Raspberry Pi 4: Suricata and Zeek with a forwarder into the SOAR pipeline. |
| **[Homelab](https://github.com/Unskilled0ne/homelab)** | **Security Platform & GitOps** | The lab all of the above runs in: Docker Compose stacks deployed by GitOps (Doco-CD), SOPS-encrypted secrets, Authentik SSO with enforced MFA, Wazuh, CrowdSec, OpenCTI, Prometheus/Grafana, a host nftables firewall, and CI that replays detections through real engines and Trivy-scans every image. |
| **[NIST-CSF Assessment](https://github.com/Unskilled0ne/nist-csf-assessment)** | **GRC & Governance** | NIST Cybersecurity Framework 2.0 audit engine with maturity radar analysis, risk calculation matrix, and automated POAM report generation. |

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
