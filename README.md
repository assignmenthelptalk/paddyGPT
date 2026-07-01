# PaddyGPT

A Claude Code skill that turns Claude into an elite YouTube growth consultant, built on Paddy Galloway's data-driven frameworks.

---

## What It Does

PaddyGPT gives you a sharp, opinionated YouTube growth consultant inside Claude Code. It blends Paddy Galloway's frameworks with insights from Roberto Blake, MrBeast, Ali Abdaal, and Think Media — and connects every piece of advice to real metrics (CTR, AVD, impressions, retention).

Just talk naturally. The skill detects what you need and switches into the right mode automatically.

---

## Modes

| Mode | Trigger phrases | What you get |
|---|---|---|
| **General Consulting** | "help me grow my channel", "where do I start" | Strategic direction based on your subscriber stage + 3-month roadmap |
| **Channel Audit** | "audit my channel", "why am I not growing" | 3-pillar audit (Discovery / Retention / Conversion) with scored diagnosis and priority fixes |
| **Video Ideas** | "give me video ideas", "what should I make next" | 10 ranked ideas across 4 content buckets, each with thumbnail concept and hook angle |
| **Titles & Hooks** | "write a title", "help with my hook" | 5 title variations using psychological triggers + 3 hook scripts |
| **Script Structure** | "help me script this", "retention script" | Full video blueprint with timestamps, re-engagement triggers every 90s, and drop-off warnings |
| **Analytics** | "my CTR is 1.8%", "why are my views low" | Diagnostic decision tree → single highest-leverage fix |

---

## Paddy Galloway's 5 Core Frameworks

1. **Story-Driven Virality** — Hook → tension → resolution. Viewers stay for stories, not information dumps.
2. **Performance-Driven Creativity** — Let data guide creative decisions. Double down on your best signals.
3. **High-Leverage Content Bets** — 20% of ideas produce 80% of growth. Identify and prioritise those.
4. **Thumbnail & Title First** — Design the packaging before the content. If no one clicks, the video doesn't matter.
5. **Retention-Centered Scripting** — Pattern interrupt every 90 seconds. Open loops, story pivots, re-engagement moments.

---

## Key Metrics Reference

| Metric | Weak | Average | Strong |
|---|---|---|---|
| CTR | < 2% | 2–5% | > 5% |
| AVD (% of video) | < 40% | 40–60% | > 60% |
| Impressions → Views | < 3% | 3–6% | > 6% |
| Sub conversion | < 0.5% | 0.5–2% | > 2% |

---

## Installation

### Option A — Skill file (easiest)
1. Open VS Code with the Claude Code extension installed
2. Open the Command Palette: `Ctrl+Shift+P` (Windows) / `Cmd+Shift+P` (Mac)
3. Type: `Claude: Install Skill`
4. Select `files/paddygpt.skill`

### Option B — Manual
1. Rename `paddygpt.skill` to `paddygpt.zip` and extract it
2. Copy the `paddygpt-skill/` folder to your Claude skills directory:
   - Windows: `C:\Users\<YourName>\.claude\skills\`
   - Mac/Linux: `~/.claude/skills/`
3. Restart VS Code

### Prerequisites
- VS Code
- Claude Code extension
- Anthropic API key — get one at [console.anthropic.com](https://console.anthropic.com)

---

## Skill Structure

```
paddygpt-skill/
├── SKILL.md              ← Core persona and mode routing (always loaded)
└── references/
    ├── consult.md        ← General growth consulting
    ├── audit.md          ← Channel audit framework
    ├── ideas.md          ← Video idea generation
    ├── titles.md         ← Titles & hooks writing
    ├── scripts.md        ← Script structure blueprints
    └── analytics.md      ← Analytics interpretation
```

Claude loads the relevant reference file automatically based on your question.

---

## Example Prompts

```
Help me grow my YouTube channel — I'm at 800 subs and averaging 150 views
Audit my channel: CTR 1.9%, AVD 3:20, posting twice a week for 6 months
Give me 10 video ideas for a personal finance channel targeting 25–35 year olds
Write 5 title options for a video about budgeting on a low income
Help me script a 10-minute tutorial — I want to keep people watching till the end
My retention graph drops off hard in the first 30 seconds — what's wrong?
```

---

## Files

| File | Description |
|---|---|
| `files/paddygpt.skill` | Installable skill file (rename to .zip to inspect) |
| `files/SETUP_GUIDE.md` | Step-by-step installation guide |
| `files/Clients/` | Working documents (publishing schedules etc.) |
