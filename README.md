# campaign-sequencer-skill
Claude skill that turns one brief into a multi-channel campaign
markdown
# Multi-Channel Campaign & Email Sequencer (Claude Skill)

Turn a single product update or campaign brief into a complete, launch-ready marketing campaign — including landing page copy, an SEO blog post, a 5-part email nurture sequence, and a 2-week social distribution calendar.

## What you get
- **Landing page copy** — hero, problem/solution, proof, FAQ, and final CTA.
- **SEO blog post** — keyword-led outline with metadata and a pre-publish checklist.
- **5-part email sequence** — problem, how-it-works, proof, objection handling, close.
- **Social calendar** — a 2-week CSV schedule for LinkedIn and X with UTM tracking.
- **Consistent positioning** — pulls from your brand voice and ICP files so every channel tells the same story.
- **Structured outputs** — clean Markdown and CSV ready to paste into your CMS, ESP, or scheduler.
- **Zero-config testing** — includes an example brief so you can generate a full sample campaign immediately.

## Requirements
- Claude Code, Claude Cowork, or Claude.ai (web/desktop) with Skills enabled.
- No external API keys or dependencies.
- A filled-in brand voice file and ICP file (templates included).

## Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/[priyaanixon]/campaign-sequencer-skill.git
   cd campaign-sequencer-skill

   ## Easiest Setup (No Coding, ~2 Minutes)

1. Create a new **Project** in Claude called `Campaign Sequencer`.
2. Open [`SKILL.md`](.claude/skills/campaign-sequencer/SKILL.md), click **Copy raw file** (top-right), and paste it into **Project instructions**.
3. Download and upload these files into **Project knowledge**:
   - `context/brand-voice.md` (edit with your tone first)
   - `context/icp-personas.md` (edit with your audience first)
   - Everything inside `.claude/skills/campaign-sequencer/templates/`
4. Start a chat in that project and paste this:

   Product / update:
   Audience:
   Main problem it solves:
   Proof / result:
   Call to action + link:
