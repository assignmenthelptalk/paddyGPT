# PaddyGPT Skill — Setup Guide for VS Code

## What You're Installing
A Claude Code skill that turns Claude into PaddyGPT — a YouTube growth consultant
built on Paddy Galloway's data-driven frameworks.

---

## Prerequisites
- VS Code installed
- Claude Code extension installed (search "Claude Code" in VS Code extensions)
- Anthropic account with API access (console.anthropic.com)

---

## Step 1 — Get Your API Key
1. Go to https://console.anthropic.com
2. Click "API Keys" → "Create Key"
3. Copy the key (starts with sk-ant-...)
4. In VS Code, open Claude Code and paste the key when prompted
   (or set it as environment variable: ANTHROPIC_API_KEY)

---

## Step 2 — Install the Skill

Option A — Using the .skill file (easiest):
1. Open VS Code
2. Open the Command Palette: Cmd+Shift+P (Mac) / Ctrl+Shift+P (Windows)
3. Type: "Claude: Install Skill"
4. Select the paddygpt.skill file you downloaded

Option B — Manual install:
1. Unzip paddygpt.skill (it's a zip file — rename to .zip and extract)
2. Copy the paddygpt-skill/ folder to your Claude skills directory:
   - Mac/Linux: ~/.claude/skills/
   - Windows: C:\Users\YourName\.claude\skills\
3. Restart VS Code

---

## Step 3 — Use PaddyGPT

Open Claude Code in VS Code (Ctrl+Shift+C or click the Claude icon).

Just talk naturally — the skill triggers automatically:

  "Help me grow my YouTube channel"
  "Audit my channel — I have 500 subs and 200 avg views"
  "Give me 10 video ideas for my finance channel"
  "Write 5 title options for a video about budgeting"
  "Help me script a 10-minute tutorial video"
  "My CTR is 1.8% — what's wrong?"

---

## Skill Structure
paddygpt-skill/
├── SKILL.md              ← Main skill (always loaded)
└── references/
    ├── consult.md        ← General growth consulting
    ├── audit.md          ← Channel audit framework
    ├── ideas.md          ← Video idea generation
    ├── titles.md         ← Titles & hooks writing
    ├── scripts.md        ← Script structure blueprints
    └── analytics.md      ← Analytics interpretation

Claude loads the relevant reference file automatically based on your question.

---

## Tips
- Be specific with your stats — the more data you give, the sharper the advice
- You can switch modes mid-conversation ("now help me write titles for that idea")
- Ask for the 3-month roadmap at any point for a structured growth plan
- Works best in a dedicated VS Code workspace for your YouTube channel

---

## Troubleshooting
- Skill not triggering? Make sure it's in the correct skills directory and VS Code is restarted
- API errors? Check your key at console.anthropic.com and confirm you have credits
- Wrong advice? Add more context — niche, sub count, and your biggest bottleneck
