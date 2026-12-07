# Family Skills

**English** | [简体中文](README.zh-CN.md)

A curated collection of reusable `SKILL.md`-based AI agent skills for research workspace organization, literature gap mapping, evidence-first experiment validation, ambitious project scoping, and research-grade technical writing.

Compatible with any AI coding or research agent that supports directory-based `SKILL.md` skills (such as Antigravity, Codex, Claude Code, Pi, and similar agents).

---

## Skills Included

| Skill | Focus | Purpose | Entry Point |
| --- | --- | --- | --- |
| `workspace` | Workspace & Organization | Establish and maintain a clean research workspace root containing projects, papers, isolated environments, models, data, experiment logs, weekly reports, and blog drafts. | [SKILL.md](skills/workspace/SKILL.md) |
| `research-gap-map` | Research Direction | Map a field along the levers it optimizes and the signals methods decide from, check recent months for scoops, and state the remaining gap in the closest work's own terms. | [SKILL.md](skills/research-gap-map/SKILL.md) |
| `research-idea-scout` | Research Design | Assess research questions against the closest mechanistic work, select fair baselines, design falsifiable experiments, and refine proposals with evidence. | [SKILL.md](skills/research-idea-scout/SKILL.md) |
| `idea-validation-ladder` | Empirical Validation | Validate an idea from the cheapest decisive evidence upward — log replays, paired dense metrics, controlled-state pilots, prompt-vs-interface diagnosis, oracle checks, and small pilots — before scaling. | [SKILL.md](skills/idea-validation-ladder/SKILL.md) |
| `research-review-template` | Literature Review | Expand a Markdown scaffold into a mechanism-grouped research review preserving required papers, source-faithful training recipes, original figures, and one consolidated transfer section. | [SKILL.md](skills/research-review-template/SKILL.md) |
| `technical-blog-writing` | Technical Writing | Turn papers, equations, empirical audits, and experiments into crisp Anthropic + Physical Intelligence style posts with 3 genre templates, readability/source/KaTeX linting (`scripts/check_blog.py`), unified house style, and a bundled static blog template kit (`assets/blog-template/`). | [SKILL.md](skills/technical-blog-writing/SKILL.md) |
| `ambitious-agent-scoping` | Scoping & Execution | Reframe conservative human-era plans and timelines for 10x–100x validated production with AI agents using Divide-by-30 audits, 4-layer validation gates, upfront kill criteria, and `IMPOSSIBLE.md`. | [SKILL.md](skills/ambitious-agent-scoping/SKILL.md) |

---

## How the Skills Fit Together

```text
workspace
  └── Organize projects, papers, environments, experiments, and drafts
        ├── research-gap-map ──▶ Pin the cost, map the field, check scoops, state the gap
        ├── research-idea-scout ──▶ Pick baselines and design falsifiable mechanisms
        ├── idea-validation-ladder ──▶ Climb from zero-cost log replay to a small pilot
        ├── research-review-template ──▶ Synthesize mechanism-grouped literature reviews
        └── technical-blog-writing ──▶ Turn verified evidence into readable technical posts

ambitious-agent-scoping
  └── Stress-test timelines, remove inherited constraints, and scale verification with ambition
```

---

## Repository Structure

```text
family-skills/
├── README.md
├── README.zh-CN.md
└── skills/
    ├── ambitious-agent-scoping/   # SKILL.md, agents/, references/
    ├── idea-validation-ladder/    # SKILL.md, agents/, references/
    ├── research-gap-map/          # SKILL.md, agents/, references/
    ├── research-idea-scout/       # SKILL.md, agents/, references/
    ├── research-review-template/  # SKILL.md, agents/, assets/, references/
    ├── technical-blog-writing/    # SKILL.md, agents/, assets/, references/, scripts/
    └── workspace/                 # SKILL.md, agents/, references/
```

---

## Installation

### Option 1: One-Prompt Installation for AI Agents

Copy and paste the following prompt into your agent:

```text
Install all skills from https://github.com/JoeSun-421/family-skills into this agent's supported user-level skills directory.

1. Determine the correct skills directory from this agent's local documentation or configuration. Use an existing explicit user preference if available. If the destination cannot be determined, ask me for it rather than guessing an agent-specific path.
2. Download or clone the repository's default branch into a temporary staging directory, using existing GitHub authentication if needed. If access is denied, stop and explain how I can authorize access; never request that I paste a password, token, or private key into chat.
3. Inspect README.md and discover each direct subdirectory of skills/ that contains SKILL.md. The current skills are workspace, research-gap-map, research-idea-scout, idea-validation-ladder, research-review-template, technical-blog-writing, and ambitious-agent-scoping.
4. Install each complete skill directory, including its references/, scripts/, assets/, and agents/ files, directly under the supported skills directory. Do not install the repository root or introduce an extra skills/ nesting level. Preserve the published instructions and relative paths.
5. If a skill already exists, leave identical copies in place. Before replacing a differing copy, preserve it in a timestamped backup outside the discovery directory and report the backup location. Leave unrelated skills unchanged.
6. Verify that every installed skill has valid name and description frontmatter, that its name matches its directory, and that all bundled relative file references resolve. Use the agent's existing skill validator if available.
7. Clean up the temporary staging directory and refresh skill discovery using the agent's documented mechanism if available. Report the installed names, absolute paths, source commit when available, and verification results. Distinguish files installed successfully from skills actually discovered by the agent; explain any reload or restart still required.

Complete the download, installation, and verification within the permissions already available. Do not modify unrelated agent settings or publish anything.
```

### Option 2: Manual Installation via Git

```bash
git clone https://github.com/JoeSun-421/family-skills.git /tmp/family-skills
# Replace <AGENT_SKILLS_DIR> with your agent's user-level skills directory
# e.g. ~/.gemini/config/skills, ~/.codex/skills, ~/.claude/skills, or ~/.pi/agent/skills
mkdir -p <AGENT_SKILLS_DIR>
cp -R /tmp/family-skills/skills/* <AGENT_SKILLS_DIR>/
rm -rf /tmp/family-skills
```

---

## Example Prompts

```text
Use $workspace to create a new workspace root at my chosen location, keeping projects, papers, isolated environments, models, data, runs, weekly reports, and blog drafts inside it.

Use $research-gap-map to map how the field cuts this cost, check the last three months for scoops, and write a gap statement against the closest work.

Use $research-idea-scout to assess this research question against the closest work and design the smallest fair experiment that could refute the hypothesis.

Use $idea-validation-ladder to validate this idea from my existing logs upward and stop at a small pilot; ask me before any longer run.

Use $research-review-template to expand my annotated Markdown into 6–8 source-checked papers in 3–4 mechanism classes, retaining my required papers and consolidating transfer at the end.

Use $technical-blog-writing to turn these notes and verified results into a clear blog draft with checked sources, figures, and equations.

Use $ambitious-agent-scoping to audit this roadmap with Divide by 30, identify verification and decision bottlenecks, and define upfront keep/kill criteria.
```
