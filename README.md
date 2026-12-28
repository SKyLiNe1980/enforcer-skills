# 🛡️ Enforcer Skills Repository

Structured, **Tailscale Aperture** & **Agent Skills (`agentskills.io`)** compliant skill repository for the Enforcer Autonomous Agentic SecOps Framework.

## Main Operational Manuals

| Manual | Description | Aperture Skill Copy |
|---|---|---|
| [Enforcer-Skills-Full.md](Enforcer-Skills-Full.md) | Complete unified handbook indexing all 10 curated skills, 792 Kali tools, 15 WooYun vulnerability databases, and 44 Hermes skills | [skills/enforcer-skills-full/SKILL.md](skills/enforcer-skills-full/SKILL.md) |
| [Enforcer-Skills-Curated.md](Enforcer-Skills-Curated.md) | Curated baseline SecOps methodology, Kali tool library, and WooYun business logic database | [skills/enforcer-skills-curated/SKILL.md](skills/enforcer-skills-curated/SKILL.md) |
| [Enforcer-Skills-Hermes.md](Enforcer-Skills-Hermes.md) | Hermes field-tested exploit engineering, red teaming, embedded/IoT, wireless, debugging, and Vigolium manual | [skills/enforcer-skills-hermes/SKILL.md](skills/enforcer-skills-hermes/SKILL.md) |

## Repository Structure

All **57 skills** live as flat, self-contained sibling directories under [`skills/`](skills/), with no `SKILL.md` at the repository root (so Tailscale Aperture discovers every skill individually rather than bundling the entire repo into one skill):

```text
enforcer-skills/
├── README.md
├── Enforcer-Skills-Full.md
├── Enforcer-Skills-Curated.md
├── Enforcer-Skills-Hermes.md
└── skills/
    ├── enforcer-skills-full/SKILL.md
    ├── enforcer-skills-curated/SKILL.md
    ├── enforcer-skills-hermes/SKILL.md
    ├── kali-tools/                  # SKILL.md + 21 category maps + 792 tool docs
    ├── wooyun-legacy/               # Self-contained Lite skill (references/, knowledge/, categories/)
    ├── pentest-orchestrator/        # SKILL.md
    ├── ...                          # 51 additional curated & Hermes skills
```

## Agent Skills / Aperture Compliance

Every `skills/<name>/SKILL.md` in this repository conforms strictly to the `agentskills.io` specification:
- Lowercase hyphenated `name:` matching its parent folder name exactly (`^[a-z0-9]+(-[a-z0-9]+)*$`, ≤ 64 chars)
- Non-empty `description:` ≤ 1024 chars
- Only spec-allowed top-level frontmatter keys (`name`, `description`, `license`, `compatibility`, `allowed-tools`, `metadata`) with flat string values in `metadata`
- Self-contained skill folders with portable relative links and no oversized (>30 MB) raw dumps
