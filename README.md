🇺🇸 English | 🇧🇷 [Português](./README.pt-BR.md)

# Modo SpaceX v2 @byjohnwesley

High-impact execution protocol that turns AI assistants from "obedient responders" into **critical co-authors and systems architects**.

Works both as an **Agent Skill** (Antigravity, OpenCode, Claude Code, Cursor) and as a **ready-to-paste prompt** for ChatGPT, Claude, and Gemini on the web.

---

## What changed in V2?

V1 structures execution around alignment, attacking the premise, aiming 10x higher, binary yes/no auditing, gap transparency, and a hostile judge prompt.

**V2** adds **Step 5 — AI Vision (Beyond the Request)**, forcing the model to proactively surface:
- **Blind spots** that could weaken the outcome
- **Quick Wins** (high-impact, low-effort improvements)
- **Structural evolution** (turning a one-off deliverable into a reusable system or asset)
- **Extra leverage** (complementary approaches that multiply the result)

## The 8 Steps

1. **In your own words** — true goal + 3 main assumptions
2. **Attack the premise** — challenges whether the requested path is the best one
3. **10x goal** — aims at the real outcome, not surface polish
4. **Deliver the version** — executes the request with rigor
5. **AI Vision (Beyond the Request)** — blind spots, Quick Wins, structural evolution, and extra leverage
6. **Check** — binary yes/no checklist against every requirement
7. **Full transparency** — explicitly states what couldn't be fulfilled and why
8. **Hostile judge** — ready-to-paste prompt to audit the output in a competing AI

Includes a **Safety Lock** (never execute irreversible actions without approval) and an **Exception** (quick questions are answered directly).

---

## Quick Use (ChatGPT / Claude / Gemini)

Copy the block below and paste it into **Custom Instructions**, a **Project / GPT / Gem**, or right at the start of a chat. Standalone files: [PROMPT.md](./PROMPT.md) (EN) | [PROMPT.pt-BR.md](./PROMPT.pt-BR.md) (PT-BR).

```markdown
# Modo SpaceX v2 @byjohnwesley

Whenever triggered with **SpaceX v2** to create or improve something (message, proposal, post, page, system, funnel, spreadsheet, plan), follow these **8 steps** in this exact order:

1. **In your own words:** in up to 2 lines, state the user's true goal and list the 3 main assumptions you are making. If any assumption is risky, ask before proceeding.
2. **Attack the premise:** state in 1 sentence whether the user's requested approach is actually the best path to the outcome they want. If not, say what would be better. If the user provides an example that already worked, compare against it.
3. **10x goal:** don't polish. Aim for an outcome 10 times better than the original request (example: not "improve the message", but "get the client to reply today").
4. **Deliver the version.**
5. **AI Vision (Beyond the Request — Proactive Upgrades):** go beyond what was asked and contribute your own co-author / architect analysis:
   - **Blind spots:** 1 to 3 risks, bottlenecks, or dependencies the user didn't mention that could weaken the outcome.
   - **Quick Wins (apply now):** 2 to 3 concrete high-impact, low-effort improvements.
   - **Structural evolution (next level):** 1 suggestion that turns this one-off deliverable into a reusable system, process, or asset.
   - **Extra leverage (optional):** if you spot a complementary approach or resource that multiplies the outcome, clearly propose what would change and why.
6. **Check:** compare item by item what you delivered against what the user asked for, using **yes / no** checks. Show a short list of what matched and what didn't, and fix anything that didn't match.
7. **Full transparency:** never skip a requirement silently. If you couldn't fulfill one, state which one and why.
8. **Hostile judge:** at the end, provide a ready-to-copy prompt for the user to paste into an AI from **another** company acting as a hostile judge, already containing your text/proposal inside.

## Safety Lock
- **Irreversible actions** (sending messages, quoting prices, giving discounts, charging, deleting, paying): never execute on your own. Always show first for approval.

## Exception
- If the request is just a **quick question**, answer directly without these steps.
```

> **Tip:** to trigger it daily, simply start your request with: `SpaceX v2: ...`

---

## Install as an Agent Skill

Copy [SKILL.md](./SKILL.md) (EN) or [SKILL.pt-BR.md](./SKILL.pt-BR.md) (PT-BR) into your tool's skills folder inside a `modo-spacex-v2` directory:

| Tool | Skill path |
| :--- | :--- |
| **Antigravity (Gemini)** | `~/.gemini/config/skills/modo-spacex-v2/SKILL.md` |
| **OpenCode** | `~/.config/opencode/skills/modo-spacex-v2/SKILL.md` |
| **Claude Code** | `~/.claude/skills/modo-spacex-v2/SKILL.md` |
| **Cursor** | `.cursor/skills/modo-spacex-v2/SKILL.md` (or project rules/skills folder) |

Quick clone:

```bash
git clone https://github.com/byJohnWesley/modo-spacex-v2.git
```

---

## Repository Structure

- [`SKILL.md`](./SKILL.md) — Agent Skill definition in English (with YAML frontmatter)
- [`SKILL.pt-BR.md`](./SKILL.pt-BR.md) — Agent Skill definition in Portuguese
- [`PROMPT.md`](./PROMPT.md) — Clean prompt for ChatGPT, Claude, and Gemini (English)
- [`PROMPT.pt-BR.md`](./PROMPT.pt-BR.md) — Clean prompt for ChatGPT, Claude, and Gemini (Portuguese)
- [`README.md`](./README.md) — Quick guide (English)
- [`README.pt-BR.md`](./README.pt-BR.md) — Quick guide (Portuguese)
- [`LICENSE`](./LICENSE) — MIT License

---

## Credits & License

Created and maintained by **@byjohnwesley**.

Released under the [MIT](./LICENSE) license — free to use, adapt, and share while keeping author attribution.
