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

## 🧪 Security Control Proofs

A library of focused repositories that each take **one security control and prove it works both ways in CI** — the control must *reject* an insecure/malicious sample and *pass* a hardened/benign one, asserted against a real engine (not a mock) on every push. Same discipline as the flagship projects, one control at a time.

| Project | Domain | What CI proves (both directions) |
| :--- | :--- | :--- |
| **[revenant](https://github.com/Unskilled0ne/revenant)** | Active Directory | Audits a live Samba AD DC for weak objects (Kerberoastable SPN, AS-REP, over-privileged admins, LDAP signing off) → hardens → re-audits to zero |
| **[sigil](https://github.com/Unskilled0ne/sigil)** | Supply-chain AppSec | SAST + secret + dependency + SBOM gates trip on a vulnerable sample and pass its clean twin; keyless Sigstore signing |
| **[strata](https://github.com/Unskilled0ne/strata)** | SBOM diff + VEX | Syft/Grype show a real CVE present before a dependency bump and gone after; an OpenVEX statement suppresses an advisory with its justification |
| **[harbinger](https://github.com/Unskilled0ne/harbinger)** | Threat Intel | Parses a STIX 2.1 feed (official `stix2`) and flags every known-bad event while staying silent on benign traffic |
| **[bulwark](https://github.com/Unskilled0ne/bulwark)** | IaC Policy-as-Code | conftest (OPA/Rego) + checkov reject insecure Terraform and pass the secure baseline |
| **[phalanx](https://github.com/Unskilled0ne/phalanx)** | Kubernetes Manifests | conftest + kube-score reject an insecure Deployment and pass a hardened one (shift-left pod security) |
| **[carapace](https://github.com/Unskilled0ne/carapace)** | Container Hardening | hadolint + Trivy + dockle reject a sloppy image and accept a pinned, non-root, distroless build |
| **[effigy](https://github.com/Unskilled0ne/effigy)** | Adversary Emulation | Detonates 6 ATT&CK techniques under a syscall sensor; each trips exactly its detection, benign baseline trips none |
| **[snare](https://github.com/Unskilled0ne/snare)** | Network IDS | Crafted attack PCAPs each raise their Suricata rule; benign traffic stays silent |
| **[portcullis](https://github.com/Unskilled0ne/portcullis)** | WAF | OWASP CRS / ModSecurity blocks SQLi/XSS/traversal/Log4Shell (403) and passes benign requests (200) |
| **[sluice](https://github.com/Unskilled0ne/sluice)** | DNS Egress | Default-deny CoreDNS resolves an allowlist, sinkholes known-bad domains, and refuses everything else |
| **[tessera](https://github.com/Unskilled0ne/tessera)** | Mutual TLS | Only a trusted-CA client certificate is admitted; no-cert and rogue-CA clients are refused |
| **[keyward](https://github.com/Unskilled0ne/keyward)** | Secrets (Vault) | A least-privilege token reads only its own secret and encrypts via the transit engine without ever exporting the key |
| **[warden](https://github.com/Unskilled0ne/warden)** | OIDC / JWT | Admits a valid JWT and rejects every forgery: expired, wrong aud/iss, rogue key, `alg:none`, tampered payload |
| **[augur](https://github.com/Unskilled0ne/augur)** | API Security | Schemathesis flags an API that breaks its OpenAPI contract and passes its conformant twin |
| **[splinter](https://github.com/Unskilled0ne/splinter)** | Fuzzing / Memory Safety | libFuzzer + AddressSanitizer find a planted stack-buffer-overflow and stay clean on the bounds-checked fix |
| **[vellum](https://github.com/Unskilled0ne/vellum)** | Log Integrity | A hash-chained audit log verifies when pristine and detects + locates every edit, deletion, reorder and splice |
| **[moat](https://github.com/Unskilled0ne/moat)** | SSRF Defense | Blocks fetches to the cloud metadata endpoint, loopback and private/link-local ranges (checking every resolved address) and allows only public ones |
| **[lazaret](https://github.com/Unskilled0ne/lazaret)** | Malware Scanning | A real ClamAV engine flags the EICAR test file and passes benign samples clean |
| **[brine](https://github.com/Unskilled0ne/brine)** | Password Storage | Argon2id verifies the right password, rejects wrong/tampered hashes, and classifies md5/sha1/plaintext storage as insecure |
| **[lintel](https://github.com/Unskilled0ne/lintel)** | HTTP Security Headers | A hardened nginx carries CSP, HSTS, nosniff, DENY, Referrer-Policy, Permissions-Policy and COOP; the baseline carries none |
| **[weir](https://github.com/Unskilled0ne/weir)** | Rate Limiting | A request burst is throttled to 429 on the `limit_req` endpoint and served in full on the unthrottled one |
| **[cartouche](https://github.com/Unskilled0ne/cartouche)** | XXE Defense | Demonstrates a naive XML parser leaking a local file via an external entity, then proves defusedxml refuses XXE and billion-laughs bombs |
| **[golem](https://github.com/Unskilled0ne/golem)** | Insecure Deserialization | Shows a real pickle RCE, then proves a JSON loader and an HMAC-signed loader refuse the payload without executing code |
| **[palisade](https://github.com/Unskilled0ne/palisade)** | CORS Policy | A hardened nginx reflects and credentials only allowlisted origins; the misconfigured one reflects any Origin with `Allow-Credentials: true` |
| **[bailey](https://github.com/Unskilled0ne/bailey)** | Path Traversal | Demonstrates `../` escaping a naive file root, then proves the safe server realpath-confines every request to the root |
| **[cleave](https://github.com/Unskilled0ne/cleave)** | Command Injection | Demonstrates a real RCE via `shell=True` string interpolation, then proves an argv list with `shell=False` runs the same payload as inert data |
| **[wafer](https://github.com/Unskilled0ne/wafer)** | Cookie Security | A hardened nginx sets `HttpOnly`, `Secure` and `SameSite=Lax` on the session cookie; the insecure baseline sets none |
| **[bind](https://github.com/Unskilled0ne/bind)** | SQL Injection | Demonstrates a real auth bypass and `UNION` data-exfiltration via string-built SQL, then proves bound parameters neutralise the same payloads |
| **[escapement](https://github.com/Unskilled0ne/escapement)** | XSS Output Encoding | Shows a live script injection and attribute breakout without autoescaping, then proves Jinja2 autoescaping renders the payload as inert text |
| **[tether](https://github.com/Unskilled0ne/tether)** | Open Redirect | Keeps `?next=` targets on-site (relative paths or allowlisted hosts) and blocks off-site, `//host`, backslash, `javascript:` and userinfo bypasses |
| **[warrant](https://github.com/Unskilled0ne/warrant)** | Object-Level Authz (IDOR) | Demonstrates a naive handler leaking another user's record by id, then proves an ownership/role check denies non-owners while allowing the owner and admins |
| **[backstop](https://github.com/Unskilled0ne/backstop)** | ReDoS | Demonstrates a catastrophic-backtracking blow-up on a crafted input with the stdlib engine, then proves RE2 matches the same pattern in linear time |
| **[stencil](https://github.com/Unskilled0ne/stencil)** | Mass Assignment | Demonstrates over-posting escalating `role`/`balance` by binding a whole request body, then proves an allowlist applies only permitted fields |
| **[countersign](https://github.com/Unskilled0ne/countersign)** | CSRF | Demonstrates a naive handler performing a state change for a tokenless forged request, then proves an HMAC synchronizer token rejects missing/cross-session/tampered tokens |
| **[pinion](https://github.com/Unskilled0ne/pinion)** | JWT Verification | Demonstrates `alg:none`, attacker-signed and tampered tokens all trusted when read without verification, then proves verifying the RS256 signature with a pinned algorithm rejects every forgery |
| **[corral](https://github.com/Unskilled0ne/corral)** | Zip Slip | Demonstrates a `../` tar entry escaping the target directory with a naive extractor, then proves realpath confinement refuses traversal/absolute/link members |
| **[inert](https://github.com/Unskilled0ne/inert)** | Template Injection (SSTI) | Demonstrates `{{7*7}}` executing when user input is compiled as the template, then proves passing it as context data keeps it literal and the sandbox blocks internals escapes |
| **[anchor](https://github.com/Unskilled0ne/anchor)** | Host-Header Injection | Demonstrates reset-link poisoning by trusting a spoofed `Host` header, then proves an allowlist-plus-canonical-host builder ignores spoofed/look-alike/ported headers |
| **[sieve](https://github.com/Unskilled0ne/sieve)** | NoSQL Injection | Demonstrates a Mongo operator object (`{$ne:null}`) smuggled in as a password bypassing login against mongomock, then proves a scalar type check refuses operator objects |
| **[postmark](https://github.com/Unskilled0ne/postmark)** | Email-Header Injection | Demonstrates a CRLF payload injecting a `Bcc` header in a raw build, then proves the `EmailMessage` API refuses embedded CR/LF while building clean messages |
| **[fathom](https://github.com/Unskilled0ne/fathom)** | GraphQL Depth Limit | Demonstrates an abusively nested recursive query executing with no guard against graphql-core, then proves a pre-execution depth limit rejects the over-deep query |
| **[entropy](https://github.com/Unskilled0ne/entropy)** | Insecure Randomness | Performs the real attack — reconstructs a Mersenne Twister from 624 observed outputs and predicts its future exactly — then proves the same attack fails against `secrets` |
| **[ration](https://github.com/Unskilled0ne/ration)** | Decompression Bomb | Demonstrates a tiny zlib payload expanding to 20 MB with a naive inflate, then proves a bounded inflate stops at a byte cap without materialising the bomb |
| **[glyph](https://github.com/Unskilled0ne/glyph)** | Unicode Normalization | Demonstrates a fullwidth look-alike bypassing a naive reserved-name check, then proves NFKC+casefold canonicalization catches look-alikes and case variants |
| **[decant](https://github.com/Unskilled0ne/decant)** | Unsafe YAML Load | Demonstrates PyYAML's full loader executing attacker-chosen calls via `!!python/object` tags, then proves `safe_load` refuses those tags while parsing benign YAML |
| **[scribe](https://github.com/Unskilled0ne/scribe)** | Log Injection | Demonstrates a newline in a logged value forging a second log line, then proves sanitizing CR/LF/control characters keeps each record on one line |
| **[cadence](https://github.com/Unskilled0ne/cadence)** | TOTP Replay | Demonstrates a valid 2FA code being replayed against a bare validity check, then proves a replay-guarded verifier consumes each code so it works exactly once |
| **[tranche](https://github.com/Unskilled0ne/tranche)** | Unbounded Pagination | Demonstrates an unbounded client `limit` dumping a whole collection, then proves clamping into `[1, max_limit]` with a default for invalid values bounds the response |
| **[assay](https://github.com/Unskilled0ne/assay)** | File-Upload Type | Demonstrates a disguised file (HTML named `.png`) passing a declared-Content-Type check, then proves magic-byte sniffing accepts only allowlisted real types |
| **[gasket](https://github.com/Unskilled0ne/gasket)** | Prototype Pollution | Demonstrates a `__proto__` payload polluting `Object.prototype` via a naive merge (Node/JS), then proves a merge that blocks dangerous keys leaves the prototype clean |
| **[abacus](https://github.com/Unskilled0ne/abacus)** | Business Logic (Quantity) | Demonstrates a negative line quantity driving a checkout total negative (self-credit), then proves validating quantities are positive bounded integers rejects it |
| **[attest](https://github.com/Unskilled0ne/attest)** | TLS Verification | Demonstrates an HTTPS client with `verify=False` accepting an untrusted self-signed cert (MITM-open), then proves verification rejects it and a pinned CA accepts the real one |
| **[keystone](https://github.com/Unskilled0ne/keystone)** | Weak JWT Secret | Cracks a weak HS256 secret offline from one token and forges an admin token the server accepts, then proves a high-entropy secret resists the same attack |
| **[axis](https://github.com/Unskilled0ne/axis)** | XPath Injection | Demonstrates a string-built XPath login bypassed by `' or '1'='1` against lxml (matches all users), then proves XPath variable binding neutralises the payload |
| **[distil](https://github.com/Unskilled0ne/distil)** | LDAP Injection | Demonstrates a raw `(cn=…)` filter matching all entries for a `*` wildcard against an ldap3 mock directory, then proves RFC-4515 escaping neutralises it |
| **[interlock](https://github.com/Unskilled0ne/interlock)** | Race Condition (TOCTOU) | Forces the interleaving so two concurrent withdrawals overdraw a non-atomic account (double-spend), then proves a lock serializes them so only one succeeds |
| **[quill](https://github.com/Unskilled0ne/quill)** | CSV Formula Injection | Demonstrates a user cell staying a live `=HYPERLINK` formula in a naive CSV export, then proves neutralizing cells that start with formula triggers keeps them inert |
| **[imprint](https://github.com/Unskilled0ne/imprint)** | Subresource Integrity | Demonstrates a tampered third-party script loading with no integrity check, then proves verifying it against a pinned SRI hash rejects the tamper |
| **[rekey](https://github.com/Unskilled0ne/rekey)** | Session Fixation | Demonstrates an attacker-known session id becoming authenticated after an in-place login, then proves rotating the id on login makes the fixated id useless |
| **[winnow](https://github.com/Unskilled0ne/winnow)** | Breached Passwords | Demonstrates a complexity-only policy accepting a known-breached password, then proves a HIBP k-anonymity breach-corpus check rejects breached passwords |
| **[shroud](https://github.com/Unskilled0ne/shroud)** | Secret Redaction | Demonstrates passwords/API keys/tokens leaking verbatim into a log, then proves recursive key-based redaction masks them while keeping benign fields |
| **[notary](https://github.com/Unskilled0ne/notary)** | Webhook Signatures | Demonstrates a forged webhook processed by a no-check handler, then proves HMAC signature + timestamp verification rejects forgery, tampering and replay |
| **[ticket](https://github.com/Unskilled0ne/ticket)** | Signed Capability URLs | Demonstrates an unsigned `?file=&exp=` link letting the client swap the file id (IDOR), then proves HMAC-signed expiring links reject tampering and expiry |
| **[veil](https://github.com/Unskilled0ne/veil)** | Error Leakage | Demonstrates a raw exception handler leaking a database DSN and password to the client, then proves a generic response with a correlation id hides the detail while logging it server-side |
| **[mirror](https://github.com/Unskilled0ne/mirror)** | User Enumeration | Demonstrates login and reset flows revealing whether an account exists, then proves uniform responses give the same answer either way |
| **[launder](https://github.com/Unskilled0ne/launder)** | HTML Sanitization | Demonstrates a hostile comment storing XSS when rendered raw, then proves the nh3 (ammonia) allowlist sanitizer strips script/onerror/javascript: while keeping legitimate formatting |
| **[prehash](https://github.com/Unskilled0ne/prehash)** | bcrypt Truncation | Demonstrates a long password with a wrong tail authenticating under raw bcrypt (72-byte truncation), then proves SHA-256 pre-hashing makes the full length count |
| **[fuse](https://github.com/Unskilled0ne/fuse)** | Reset Tokens | Demonstrates a password-reset token being replayed and never expiring, then proves the safe token burns on first use and is rejected past its TTL |
| **[berth](https://github.com/Unskilled0ne/berth)** | OAuth redirect_uri | Demonstrates a prefix/`startswith` check accepting lookalike redirect URIs (code hijack), then proves exact matching against registered URIs rejects them |
| **[splice](https://github.com/Unskilled0ne/splice)** | Response Splitting | Demonstrates a CR/LF header value injecting a Set-Cookie and splitting the response body, then proves rejecting control characters in header values stops it |
| **[brim](https://github.com/Unskilled0ne/brim)** | Body Size Limit | Demonstrates an unbounded `stream.read()` buffering a whole 5 MB body into memory (DoS), then proves a capped reader rejects oversized bodies without buffering past the limit |
| **[clamp](https://github.com/Unskilled0ne/clamp)** | Regex Anchoring | Demonstrates a prefix-anchored `re.match` and a `^...$` regex admitting crafted inputs (evil suffix, trailing newline), then proves `re.fullmatch` rejects them |
| **[relay](https://github.com/Unskilled0ne/relay)** | X-Forwarded-For Trust | Demonstrates a forged `X-Forwarded-For` header impersonating an allowlisted IP, then proves resolving the client IP only from trusted-proxy hops defeats the spoof |
| **[cloister](https://github.com/Unskilled0ne/cloister)** | File Permissions | Demonstrates a credentials file written group/world-readable (0644), then proves atomic `O_CREAT\|O_EXCL` creation at mode 0600 makes it owner-only |
| **[ordinal](https://github.com/Unskilled0ne/ordinal)** | ORDER BY Injection | Demonstrates an interpolated sort column becoming a blind-SQLi oracle that leaks a secret via row ordering, then proves a column + direction allowlist blocks it |
| **[plumb](https://github.com/Unskilled0ne/plumb)** | JSON Depth Limit | Demonstrates deeply nested JSON crashing `json.loads` with RecursionError (a tiny-request DoS), then proves a non-recursive depth scan rejects it |
| **[obscura](https://github.com/Unskilled0ne/obscura)** | Authenticated Encryption | Demonstrates AES-ECB leaking repeated plaintext blocks and being deterministic, then proves AES-GCM with a random nonce hides patterns and detects tampering |
| **[canon](https://github.com/Unskilled0ne/canon)** | Parameter Pollution | Demonstrates `role=user&role=admin` making a first-value filter and last-value handler disagree (privilege bypass), then proves rejecting duplicate parameters stops it |
| **[operand](https://github.com/Unskilled0ne/operand)** | Argument Injection | Demonstrates a user value like `--force` being parsed as a command option even with `shell=False`, then proves a `--` end-of-options separator makes it an inert operand |
| **[lacquer](https://github.com/Unskilled0ne/lacquer)** | Template Autoescaping | Demonstrates Jinja2 `autoescape=False` reflecting a `<script>` value as live HTML, then proves autoescaping HTML-escapes data in text and attribute contexts |
| **[lapse](https://github.com/Unskilled0ne/lapse)** | JWT Expiry | Demonstrates an expired token accepted when `exp` verification is disabled, then proves enforcing `exp` rejects expired and claim-less tokens while a valid one works |
| **[ephemera](https://github.com/Unskilled0ne/ephemera)** | Cache-Control | Demonstrates a shared cache retaining a secret response sent without cache directives, then proves `Cache-Control: no-store` keeps it out while public assets stay cacheable |
| **[facet](https://github.com/Unskilled0ne/facet)** | Excessive Data Exposure | Demonstrates whole-object serialization leaking password hashes and internal flags, then proves an allowlist serializer exposes only public fields and fails closed on new fields |
| **[bellows](https://github.com/Unskilled0ne/bellows)** | Entity Expansion | Demonstrates a tiny nested-entity XML document amplifying 10,000× in the real expat parser (billion laughs), then proves defusedxml forbids entity definitions |
| **[vigil](https://github.com/Unskilled0ne/vigil)** | Symlink Following | Demonstrates a write following an attacker-planted symlink to clobber a protected file (CWE-59), then proves opening with `O_NOFOLLOW` refuses the symlinked path |
| **[enclave](https://github.com/Unskilled0ne/enclave)** | Cookie Scope | Demonstrates a `Domain=example.com` cookie being sent to an attacker-controlled sibling subdomain, then proves a host-only cookie stays confined to the exact host |
| **[muster](https://github.com/Unskilled0ne/muster)** | Unsafe Reflection | Demonstrates `getattr(handler, user_name)()` invoking an internal destructive method and reaching dunder attributes (CWE-470), then proves an action allowlist blocks it |
| **[lockstep](https://github.com/Unskilled0ne/lockstep)** | Timing-Safe Compare | Demonstrates a byte-at-a-time attack recovering a secret through an early-exit comparator's timing side channel, then proves a constant-time compare leaks no signal |
| **[reveal](https://github.com/Unskilled0ne/reveal)** | Trojan Source | Demonstrates bidi-override and zero-width characters passing a naive ASCII-control check (CVE-2021-42574), then proves a dangerous-set scan catches and pinpoints them |
| **[mint](https://github.com/Unskilled0ne/mint)** | Token Randomness | Demonstrates a UUIDv1 token leaking the host MAC and creation time and being time-ordered, then proves UUIDv4 tokens carry neither and are unpredictable |
| **[reckon](https://github.com/Unskilled0ne/reckon)** | Eval Injection | Demonstrates `eval()` on a calculator string executing arbitrary code (`__import__`), then proves an AST-allowlist evaluator rejects all code while computing real arithmetic |
| **[consign](https://github.com/Unskilled0ne/consign)** | JWT Audience | Demonstrates a token minted for one service being accepted by another when `aud` is unchecked, then proves verifying `aud` rejects cross-service tokens |
| **[precinct](https://github.com/Unskilled0ne/precinct)** | Path Containment | Demonstrates a symlink inside a base directory passing a lexical containment check and reading an outside file, then proves a `realpath` + `commonpath` check rejects it |
| **[holdfast](https://github.com/Unskilled0ne/holdfast)** | Tar Extraction | Demonstrates a tar member named `../escape.txt` escaping the destination under bare `extractall` (tar-slip), then proves `extractall(filter="data")` refuses it |
| **[touchstone](https://github.com/Unskilled0ne/touchstone)** | Artifact Pinning | Demonstrates a tampered downloaded artifact being used without a hash check (supply-chain attack), then proves verifying it against a pinned SHA-256 rejects it |
| **[brace](https://github.com/Unskilled0ne/brace)** | Format-String Injection | Demonstrates a user-controlled `str.format` string reading object attributes and a module `SECRET_KEY`, then proves treating input as a value blocks it |
| **[knead](https://github.com/Unskilled0ne/knead)** | Key Derivation | Demonstrates a padded-password encryption key shared across users and containing the password, then proves a salted PBKDF2 KDF gives per-user, password-free keys |
| **[sortie](https://github.com/Unskilled0ne/sortie)** | ORDER BY Injection | Demonstrates a blind-SQLi ordering oracle leaking a secret via row order (ORDER BY can't be parameterized), then proves a column+direction allowlist blocks it |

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
