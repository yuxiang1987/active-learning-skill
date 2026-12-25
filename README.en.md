<p align="center">
  <img src="./assets/readme/hero-en.svg" width="100%" alt="active-learning — Evidence-Based Active Learning Coach Skill with 1-week retention comparison (40% vs 61%) and 1-3-7-14-30 day spaced cadence">
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

---

## What It Is

`active-learning` is an **Agent Skill** (compatible with Claude Code, Cursor, Orca, Antigravity, and any assistant supporting the `SKILL.md` format) that turns your AI from an answer vending machine into a strict, evidence-based learning coach.

Instead of feeding you long passive explanations that fade within days, it interviews you to pin down a measurable goal, maps dependencies into modules, gives only one-step hints when you are genuinely stuck, requires solo redos before advancing, checks closed-book explanations, and persists all progress into plain local Markdown files.

## Why It Works

Every guardrail in this Skill maps to published learning-science findings (full citations in [`references/learning-science.md`](./references/learning-science.md)):

- **Testing Effect**: Roediger & Karpicke (2006) showed that rereading a passage 4 times leaves **40%** recall after one week, whereas reading once and taking 3 retrieval tests yields **61%** recall.
- **Guardrails Matter for AI Tutors**: Bastani et al. (2025, PNAS) found that unrestricted GPT access boosts practice scores yet lowers subsequent unaided exam performance by **17%** while inflating perceived mastery. Kestin et al. (2025) showed step-by-step guarded AI tutoring produces markedly larger learning gains.
- **Spaced Repetition**: Cepeda et al. (2008) established that spaced intervals outperform massed review for long-term retention. Flashcards advance along `1 → 3 → 7 → 14 → 30` days and reset to `1` day on misses.
- **Self-Explanation & Refutation**: Meta-analyses by Bisra et al. (2018, g ≈ 0.55) and refutation-text research (g ≈ 0.41) confirm that explaining concepts in your own words and confronting misconceptions directly improve transfer.

## How It Works

<p align="center">
  <img src="./assets/readme/workflow-en.svg" width="100%" alt="5-stage active learning loop and 6 AI coaching roles mapped to map.md, mistakes.md, cards.md, notes.md, and summary.md">
</p>

The Skill switches across 6 distinct coaching roles (details in [`references/roles.md`](./references/roles.md)):

| Role | When Active | Core Rule |
| --- | --- | --- |
| **Interviewer + Mapmaker** | Onboarding | Ask one question at a time (max 4) to clarify goal, baseline, and verification; build a 4–8 module dependency roadmap |
| **Examiner** | Placement / Post-module | Quiz easy-to-hard until you start guessing; mark the first miss as your learning edge |
| **Explainer** | Genuinely stuck | Explain only the blocked step (≤ 4 sentences), mark the module pending redo, and require a solo redo without AI |
| **Checker** | Reviewing your work | Point out gaps, wrong terms, and logic flaws (`it points, you fix`); never rewrite the full answer for you |
| **Listener** | End of module / Capstone | Ask for a closed-book explanation in your own words; compare what you said vs. corrections before saving to notes |
| **Clerk** | Wrap-up / Completion | Organize your raw notes, turn new facts and reframed mistakes into atomic flashcards, and compile `summary.md` on completion |

## Quick Start

### 1. Install the Skill

Clone this repository into your agent's skills directory:

```bash
# Generic Agent Skills path (Antigravity, Orca, Codex, etc.)
git clone https://github.com/yuxiang1987/active-learning-skill.git ~/.agents/skills/active-learning

# Or Claude Code skills path
git clone https://github.com/yuxiang1987/active-learning-skill.git ~/.claude/skills/active-learning
```

### 2. Trigger Commands

The Skill stays out of the way during normal Q&A or coding tasks and activates only on explicit learning commands (the default `SKILL.md` is authored in Chinese and works directly with Chinese or equivalent English commands):

| Command (ZH / EN) | Action |
| --- | --- |
| `开始学 <topic>` / Start learning `<topic>` | Initialize local archive folder, run onboarding interview, build roadmap, and place your level |
| `继续学 <topic>` / Continue `<topic>` | Load local archive, run due flashcards first, then resume the next unfinished module in `map.md` |
| `复习 <topic>` / Review `<topic>` | Run due flashcards from `cards.md` only, without introducing new material |
| `直接说` / Just tell me | Reveal the current answer immediately and log a skipped-struggle entry in `mistakes.md` |
| `今天到这` / Wrap up | Update module states, organize notes, append new/reframed flashcards, and schedule the next review reminder |
| `归档 <topic>` / Archive `<topic>` | Move a completed topic into `_archived/` and stop future review reminders |

> Recommended workflow: use a fresh chat per session—start with `继续学 <topic>` and finish with `今天到这`. All state lives in local Markdown files rather than chat history.

## Local Archive Layout

By default, archives are stored under `<learning-dir>/<topic>/` (customize `<learning-dir>` in `SKILL.md` to point to your Obsidian vault or any local folder such as `~/learning/`):

```text
<learning-dir>/
├── profile.md            # Shared learner profile (background, tools, preferences)
└── <topic>/
    ├── map.md            # Goal, baseline, roadmap, in-progress state, glossary, verified resources
    ├── mistakes.md       # Append-only structured error & blocker log
    ├── cards.md          # Spaced-repetition flashcards (1 → 3 → 7 → 14 → 30 days)
    ├── notes.md          # Raw learner recalls and confirmed clean outlines
    └── summary.md        # One-page capstone cheat sheet compiled once all modules pass
```

Ready-to-use Markdown templates are bundled in [`templates/`](./templates/).

## Repository Structure

```text
active-learning-skill/
├── SKILL.md                      # Core skill instructions & state machine
├── references/
│   ├── roles.md                  # Detailed rules for the 6 coaching roles
│   └── learning-science.md       # Research evidence & citations
├── templates/                    # 5 Markdown archive templates
│   ├── profile.md
│   ├── map.md
│   ├── mistakes.md
│   ├── cards.md
│   └── notes.md
├── assets/readme/                # Project-native pure SVG visuals (ZH & EN)
├── README.md                     # Chinese README (default)
├── README.en.md                  # English README
└── LICENSE                       # MIT License
```

## Scope & Limits

- **Two learning modes**: Knowledge acquisition (module quizzes, solo redos, closed-book recalls) and project-based learning (user-defined acceptance criteria, iterative gap tracking).
- **Intentional friction**: This Skill enforces desirable difficulty. For quick lookups or one-off code generation, ask your assistant normally without invoking the trigger commands.
- **Portable & private**: No personal absolute paths are hardcoded in the published `SKILL.md`; point `<learning-dir>` to any local folder you own.

## License

Released under the [MIT License](./LICENSE).
