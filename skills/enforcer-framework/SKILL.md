---
name: enforcer-framework
description: "Enforcer UE Framework development — interactive exploit console, module registry, executor pipeline, adding new CVEs, git backup workflow. Use when extending the Enforcer exploit framework with new CVE modules, fixing module wiring, or debugging the executor-to-script bridge."
---
# Enforcer UE Framework Development

## Philosophy
- **Quality over speed** — don't rush a 15-minute launcher when a proper rebuild is needed. Build solid foundations, then add modules.
- **Metasploit-style workflow** — `use <module>`, `show options`, `set RHOST`, `set PAYLOAD`, `run`.
- **Plugin registry pattern** — dynamic module loading, per-CVE scripts, executor bridges console to real exploits.
- **Cherry-pick from PentaSploit v2** — the code quality is actually high (29/38 files KEEP). Just the CVE integration and CLI were broken. Extract what works, discard what's hallucinated.

## Framework Structure
```
Enforcer.v2/
├── enforcer-console.py      # Interactive msfconsole-style CLI (10+ modules)
├── module_executor.py       # Bridges console options → exploit script argv
├── arch/                    # 7 architectures (amd64→riscv64, NSS payloads)
├── evasion/stealth.py        # Crown jewel: 868-line OPSEC pipeline
├── payloads/                # 6 types (command, reverse, bind, file_r/w, staged)
├── protocols/listener.py    # TCP listener for reverse shells
├── targets/                 # erlang_ssh, fortiweb, nextjs profiles
├── nss/                     # glibc 2.39+ group timing exploit
└── tools/build_payloads.py  # Cross-compiler for 7 arches
```

## Adding a New CVE Module (3-Step Process)

### Step 1: Add module to console registry (`enforcer-console.py`)
```python
MODULES = {
    # ...
    "remote/new_exploit": {
        "cve": "CVE-2026-XXXXX",
        "desc": "Short description of the exploit",
        "rhost": True,              # True if needs target host
        "rport": 443,               # Default port
        "payloads": ["check", "exploit"],  # Available payload types
        "type": "remote",           # recon, remote, or local
    },
}
```

### Step 2: Add mapping to executor (`module_executor.py`)
```python
MODULE_SCRIPTS = {
    # ...
    "remote/new_exploit": {
        "script": "../new_exploit.py",    # Path relative to Enforcer/ symlink dir
        "arg_map": {
            "RHOST": "target",            # Positional or host/target
            "RPORT": "-p",                # Or "" if script doesn't accept port flag
            "TIMEOUT": "-t",
        },
        "flag_actions": {                 # Boolean flags (no value)
            "check": "--check",
        },
        "payload_actions": {              # Flags that take values
            "reverse_shell": "--shell bash",
        },
    },
}
```

### Step 3: Deploy exploit script to `/root/sploits/Enforcer/`
```bash
cp exploit.py /root/sploits/Enforcer/new_exploit.py
# Or symlink:
ln -sf /path/to/original/exploit.py /root/sploits/Enforcer/new_exploit.py
```

## Protocol Mapping Per Module
The executor auto-detects the protocol scheme for target URLs:
- **SSH modules** (erlang_ssh_rce, erlang_fingerprint): bare host + `-p` flag
- **HTTPS modules** (unifi_*, citrix_*, fortiweb_*): `https://host` URL
- **Target modules** (langflow, pbx): bare host (script handles URL format)
- Modules with no port flag: set `"RPORT": ""` in arg_map

## Current Module Count: 15 (June 2026)

| Category | Count | Modules |
|----------|-------|---------|
| Recon | 4 | erlang_fingerprint, citrix_detect, unifi_detect, http_sys_detect |
| Remote | 10 | ivanti_sentry_rce, fortisandbox_rce, langflow_rce, erlang_ssh_rce, citrix_bleed, freepbx_sqli, unifi_auth_bypass, mongoose_tls, fortiweb_bypass, **redis_rce** |
| Local | 1 | sudo_chroot (7 arches: amd64→riscv64) |

## Per-Module Option Configuration (`module_options.json`)

Each module gets only the options it actually supports — no PAYLOAD on recon, no ARCH on remote. Redis includes PASSWORD:

```json
{
  "recon/erlang_fingerprint": ["RHOST", "RPORT", "TIMEOUT"],
  "remote/citrix_bleed": ["RHOST", "TIMEOUT", "PAYLOAD", "DURATION", "INTERVAL", "NO_FLOOD", "OUTPUT"],
  "remote/redis_rce": ["RHOST", "RPORT", "TIMEOUT", "PAYLOAD", "COMMAND", "LHOST", "LPORT", "PASSWORD"],
  "local/sudo_chroot": ["ARCH", "PAYLOAD", "LHOST", "LPORT", "STEALTH"]
}
```

## Pitfalls
- **KeyError: 'PAYLOAD' on recon modules** — `do_run()` accesses `ctx.options['PAYLOAD']` but recon modules don't have PAYLOAD in `module_options.json`. Fix: use `ctx.options.get('PAYLOAD')` instead of direct key access.
- **`show info` alias** — `show info` was routing to `options` instead of `info`. Fix: `do_show()` dispatches to correct handler: `show info → do_info()`, `show options → do_options()`, `show payloads` → print payload list.
- **Don't use symlinks for the executor-to-script mapping** — copy scripts into the Enforcer/ directory. Symlinks broke in earlier versions.
- **Don't rush** — the user prefers solid rebuilt foundations over 15-minute quick hacks.
- **Don't add Docker-only demos** — every module must work against real targets, not lab containers.
- **PentaSploit v2 salvage**: 29/38 files KEEP. Extract good code, discard hallucinated CVE integration. The `evasion/stealth.py` (868 lines), `engine/orchestrator.py` (plugin registry), and `chwoot/arch/*.py` (7 NSS payloads) are the crown jewels.
- **Redis filename collision** — naming the exploit script `redis.py` shadows the `redis` Python library. Workaround: name it `pentaredis.py` and update all references.

## Git Backup
- Framework lives on VPS at `/root/sploits/Enforcer.v2/`
- GitHub remote: `SKyLiNe1980/hermes` (private, fine-grained PAT)
- Push after major changes: `git add -A && git commit -m "..." && git push origin main`
- Token must be in remote URL: `https://x-access-token:TOKEN@github.com/...`

## Color Scheme
Matches Enforcer App theme:
- `YELLOW` — banners, accents, module names
- `GREEN` — success states, READY markers, payload lists
- `GREY` — info text, descriptions, muted elements
- `RED` — errors, MISSING markers
