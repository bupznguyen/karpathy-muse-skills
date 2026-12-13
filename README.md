# Karpathy-Inspired Coding Guidelines for Muse

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Muse Skill](https://img.shields.io/badge/Muse-Skill_Ready-10b981.svg)](./skills/karpathy-muse/SKILL.md)
[![Muse Rules](https://img.shields.io/badge/Muse-MUSE.md-4285f4.svg)](./MUSE.md)

Karpathy engineering discipline for **Muse**, the personal AI agent: a drop-in `MUSE.md` ruleset and a Muse **Agent Skill** (`skills/karpathy-muse/SKILL.md`) for AI coding, code review, debugging, refactoring, automation, subagent orchestration, and scheduled jobs. Adapted from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls, [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), and the Gemini/Antigravity adaptation [bupznguyen/karpathy-gemini-skills](https://github.com/bupznguyen/karpathy-gemini-skills).

**English** | [Tiếng Việt](./README.vi.md)

---

## Why a Muse Adaptation?

The original [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) ships rules for Claude Code (`CLAUDE.md`) and Cursor (`.cursor/rules/`); the Gemini adaptation covers Gemini CLI and Antigravity IDE. Muse is a different kind of agent: it has long-term memory, custom skills, subagents, a real browser, connectors, and scheduled jobs that run while the user is away. The four classic LLM pitfalls (silent assumptions, overengineering, drive-by edits, unverified "done" claims) still apply, plus Muse-specific failure modes:

1. **Ungrounded Recall:** Acting on a summary or vague memory instead of searching memory and reading the real file, skill, or connector doc first.
2. **Unverified Completion:** Reporting "deployed", "posted", or "fixed" from a success response without checking the live result.
3. **Context & Delegation Bloat:** Flooding the main session with whole files and raw logs, or handing a subagent a brief too thin to act on.
4. **Durable-State Drift:** Editing scheduled jobs, memory, or published content beyond what the user approved, with no read-back verification.

This repository adapts Karpathy's principles into **five Muse-native rules**:

| # | Principle | What It Prevents |
|---|---|---|
| **1** | **Grounded Reasoning Before Coding** | Silent assumptions, unseen-file guessing, acting on summaries instead of sources |
| **2** | **Simplicity First** | Overengineered abstractions, speculative config flags, unrequested automations |
| **3** | **Surgical Changes** | Orthogonal refactors, formatting churn, unapproved edits to jobs and memory |
| **4** | **Evidence-First Goal-Driven Execution** | Claiming "fixed" or "deployed" without a repro, a test, or a live check |
| **5** | **Context & Tool Hygiene** | Context flooding, thin subagent briefs, secret leakage, noisy scheduled rounds |

See **[EXAMPLES.md](./EXAMPLES.md)** for concrete before-and-after cases across all five rules.

---

## Quick Install

### Option A: Muse Skill (Recommended)

Install the skill into your Muse custom skills folder so Muse discovers it for coding, review, debugging, and automation tasks:

```bash
mkdir -p ~/workspace/custom-skills/karpathy-muse
curl -fsSL https://raw.githubusercontent.com/bupznguyen/karpathy-muse-skills/main/skills/karpathy-muse/SKILL.md \
  -o ~/workspace/custom-skills/karpathy-muse/SKILL.md
```

Then ask Muse to confirm the skill is discoverable, for example: *"Search your skills for karpathy and apply it to this refactor."*

### Option B: Per-Project `MUSE.md` Rules

Drop the ruleset into a project, or merge it into your Muse standing instructions (`AGENTS.md`):

**New project:**
```bash
curl -fsSL https://raw.githubusercontent.com/bupznguyen/karpathy-muse-skills/main/MUSE.md -o MUSE.md
```

**Append to existing standing instructions:**
```bash
printf "\n\n" >> AGENTS.md
curl -fsSL https://raw.githubusercontent.com/bupznguyen/karpathy-muse-skills/main/MUSE.md >> AGENTS.md
```

### Option C: Compact System-Prompt Snippet (~160 Tokens)

Calling an LLM over a stateless API for code reviews, architecture critiques, or refactoring? Append this compact block to your `system` prompt (skip it for pure vision/aesthetic tasks to save tokens):

```text
Apply Karpathy engineering discipline to every code or architecture review:
1. Think Before Coding: State assumptions explicitly, surface ambiguity/inconsistencies, and push back if a simpler approach exists.
2. Simplicity First: Prefer minimum code and zero speculative abstractions; if 200 lines can be 50 without losing clarity or speed, say so.
3. Surgical Changes: Scope proposed diffs strictly to the target bug or hot path; never touch working adjacent code, formatting, or unrelated dead code (flag it instead).
4. Goal-Driven Execution: Tie every recommendation to a concrete, reproducible verification check (repro test, exact invariant, or measured benchmark).
```

---

## Repository Layout

```text
karpathy-muse-skills/
├── MUSE.md                          # Drop-in rules for a project or Muse standing instructions
├── skills/
│   └── karpathy-muse/
│       └── SKILL.md                   # Muse Agent Skill package
├── EXAMPLES.md                        # Concrete before/after examples for all 5 principles
├── README.md                          # English documentation
├── README.vi.md                       # Vietnamese documentation
└── LICENSE                            # MIT License
```

---

## How to Tell It's Working

- **Smaller, cleaner diffs:** Every changed line maps directly to the request, no opportunistic reformatting.
- **Grounding before code:** Memory, files, and existing skills are checked before anything new is built.
- **No "trust me, it's done":** Every fix, deploy, or post arrives with the command or live check that proves it.
- **Sharper long sessions:** Targeted reads, self-contained subagent briefs, and quiet scheduled rounds keep reasoning accurate deep into the work.

---

## Tradeoff

These guidelines bias toward **precision and verifiability over raw speed**. For trivial one-line edits or obvious typos, use judgment: not every change needs a formal verification loop.

---

## Credits & License

- Inspired by [Andrej Karpathy's observations on LLM coding workflows](https://x.com/karpathy/status/2015883857489522876).
- Adapted from [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (MIT License).
- Gemini CLI and Antigravity adaptation: [bupznguyen/karpathy-gemini-skills](https://github.com/bupznguyen/karpathy-gemini-skills).
- Muse adaptation maintained in [bupznguyen/karpathy-muse-skills](https://github.com/bupznguyen/karpathy-muse-skills).

Released under the [MIT License](./LICENSE).

**Keywords:** Muse, Muse skill, agent skills, Karpathy, Andrej Karpathy, AI coding, LLM coding guidelines, coding agent, prompt engineering, code review, software engineering discipline.
