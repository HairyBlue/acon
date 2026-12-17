# Agentic Conventions & Control Plane Network (ACON)

> **Firstmate Architectural Standard:** *"Talk to one agent. Ship with a crew."*

**ACON** is a clean, provider-neutral agent constitution (`AGENTS.md` / `CLAUDE.md`) and **6-category progressive-disclosure skill library** (`.agents/skills/<category>/SKILL.md` + zero-idle-token `references/`) for CLI coding agents (`pi`, `claude-code`, `codex`, `agy`) and multi-agent crews.

---

## Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/HairyBlue/acon.git
   ```
2. **Adopt ACON into a project**
   Open `acon` in your AI coding CLI and ask:
   > `"Adopt ACON into my project at ~/my-project"`
   Your agent follows [`.agents/skills/productivity/references/adopt-acon.md`](.agents/skills/productivity/references/adopt-acon.md) to merge ACON's Command Bridge rules with your project's local Workshop Manual using zero symlinks.

3. **Or link ACON globally (`~/.gemini/config/` for Antigravity / `agy`)**
   ```bash
   ACON_DIR="$(pwd)"
   ln -s "$ACON_DIR/AGENTS.md" ~/.gemini/config/AGENTS.md
   mkdir -p ~/.gemini/config/skills
   for skill_dir in "$ACON_DIR"/.agents/skills/*/; do
     ln -sfn "$skill_dir" ~/.gemini/config/skills/"$(basename "$skill_dir")"
   done
   ```

---

## Repository Structure

```text
acon/
├── AGENTS.md                                  # Single always-on rules & safety constitution
├── CLAUDE.md -> AGENTS.md                     # Claude Code entry point
├── README.md                                  # Human guide
└── .agents/
    ├── README.md                              # Agent folder overview
    └── skills/                                # 6 Auto-Discoverable Category Skills (0 nested SKILL.md files)
        ├── business/                          # SKILL.md (SOPs + Mermaid gates, client scope, spend audit)
        │                                      #   + references/ (amazon-ops.md, sales-outreach.md, case-1/)
        ├── design/                            # SKILL.md + references/ (figma-use, figma/*, prototype), craft/, styles/ (68 presets)
        ├── engineering/                       # SKILL.md + references/ (ponytail, codebase-design, api-and-migrations,
        │                                      #   debugging-and-refactoring, fowler-smells, automation-ai, browser-use, spec-and-plan, tdd)
        ├── marketing/                         # SKILL.md + references/ (seo-growth, socials, content-creation, visual-storyboarding)
        ├── productivity/                      # SKILL.md + references/ (mpor-report, daily-progress-report, job-hunt-onlinejobs,
        │                                      #   prompt-master + templates, grill-me, crew-orchestration, personal-assistant, adopt-acon)
        └── security-devops/                   # SKILL.md + references/git-worktrees.md, core/, threat-models/, reporting/
```

---

## Core Design Principles

1. **Single Always-On Constitution (`AGENTS.md`):** Operating modes (`Normal Agent` default vs. opt-in `ORCHESTRATOR`), Search-First before asking the user, 7-Rung Ponytail simplicity, Conventional Commits hygiene, Zero Autonomous Git Commit/Push, and Critical Filesystem Redlines all live in one place without redundant `.agents/rules/` or `.agents/reference/` folders.
2. **1-Level Categorized Progressive Disclosure (~160 Idle Tokens Total):** CLI scanners auto-discover all 6 `.agents/skills/<category>/SKILL.md` suites natively while keeping detailed workflows, worked examples, prompt templates, OWASP threat models, and 68 UI style presets in `references/` at **0 idle tokens** until read.
3. **Provider-Neutral Crew Orchestration:** Multi-agent crew creation, parallel non-overlapping file slicing, Reasoning Lead + Workhorse Worker routing, standalone handoffs, and 4-part Bearings recaps live cleanly in [`.agents/skills/productivity/references/crew-orchestration.md`](.agents/skills/productivity/references/crew-orchestration.md).
4. **Dynamic Documentation Standard:** Agents inspect target dependency manifests (`package.json`, `pyproject.toml`, `composer.json`, `Cargo.toml`, `go.mod`) for exact pinned versions before relying on framework APIs.

---

## References & Prior Art

ACON draws architectural inspiration from open-source agent tooling and engineering conventions:
- **[Firstmate](https://github.com/kunchenguid/firstmate)**: Agent Control Plane liaison model, Ship vs. Scout task shaping, disjoint file scopes, and Bearings status digests.
- **[nidhinjs / prompt-master](https://github.com/nidhinjs/prompt-master)**: 9-dimension intent extraction, engine-specific prompt calibration, and Templates A to M ([LICENSE](.agents/skills/productivity/references/prompt-master/LICENSE)).
- **[Matt Pocock's Skills](https://github.com/mattpocock/skills)**: Deep-module codebase design, `grill-me` design-tree frontier interviews, domain modeling, spec synthesis, and vertical-slice TDD.
- **[dietrichgebert / ponytail](https://github.com/dietrichgebert/ponytail)**: 7-Rung Decision Ladder (YAGNI, codebase reuse, stdlib, platform natives, zero new deps, inline clarity, minimum working diff).
- **[Dammyjay93 / interface-design](https://github.com/Dammyjay93/interface-design)**, **[bergside / awesome-design-skills](https://github.com/bergside/awesome-design-skills)**, **[referodesign / refero_skill](https://github.com/referodesign/refero_skill)**, and **[nexu-io / open-design](https://github.com/nexu-io/open-design)**: Craft-first UI hierarchy, 68 aesthetic presets, 5-state coverage, and WCAG 2.2 AA accessibility baselines.
- **[3stoneBrother / code-audit](https://github.com/3stoneBrother/code-audit)** & **[Addy Osmani / agent-skills](https://github.com/addyosmani/agent-skills)** (MIT License): Taint-trace security auditing and capability-evidenced multi-agent discipline.
