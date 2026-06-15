# Lovable Competitive Battlecard Hub — Universal Template

---

## Read Me First: How This Works

This template is a two-tool workflow. Claude does the research; Lovable does the build. They run **separately and in sequence** — and that's intentional.

```
Step 1 → Run /battlecard-research in Claude Code (or paste the research prompt into Claude)
         Claude outputs a completed Build Prompt, pre-filled with your competitors,
         dimensions, positioning, win/loss themes, and color tokens.

Step 2 → Review Claude's output
         This is the only human step that matters. Check win themes against what
         your sales team actually hears in deals. Adjust anything that feels off.

Step 3 → Run /battlecard-build in Claude Code, or paste the filled Build Prompt into Lovable
         Lovable generates the full app. Connect Firecrawl when prompted.
```

### Why not use the Lovable MCP to send the prompt automatically?

The Lovable MCP exists and works — but skipping the review step is a mistake for the initial build. Win themes and competitive dimensions are the core of a useful battlecard, and they need a human sanity-check before you build. Getting them wrong means rebuilding. The MCP handoff is better suited to *updates* once the app exists: refreshing a competitor's data, adding a new competitor, or adjusting a dimension. Use it there, not here.

### What you need before starting

- Your company name and website
- A link to your brand guidelines (public URL, Notion page, or screenshot of your color palette — Figma files and login-gated docs won't work)
- The names of 4–8 competitors you actually lose deals to

---

## Step 1: Research Prompt

> **Claude Code**: run `/battlecard-research` and follow the prompts.
> **Claude.ai**: paste the contents of `.claude/commands/battlecard-research.md` directly.

---

## Step 2: Review Checklist

Before pasting into Lovable, check:

- [ ] **Win themes are deal-specific** — do they match what your reps actually say when they win?
- [ ] **Loss themes are honest** — sandbag this and your reps won't trust the cards.
- [ ] **Matrix dimensions reflect buyer language** — would your champion use these words in an internal memo?
- [ ] **Colors look right** — paste hex values into a color preview tool if unsure.
- [ ] **News signals are high-signal** — would any of these actually change how you talk to a prospect?

---

## Step 3: Build Prompt

> **Claude Code**: run `/battlecard-build` and paste Claude's filled-in research output when prompted.
> **Lovable**: paste the contents of `.claude/commands/battlecard-build.md` with all placeholders filled in.

---

## What to Customize Each Time

| File | What to change |
|---|---|
| `src/lib/competitors.ts` | Competitors array — all values from the data model |
| `src/styles.css` | `--brand-primary`, `--brand-accent`, `--bg-light` hex values |
| `src/routes/index.tsx` | Matrix dimensions, scores, notes, and front-runner callouts |
| `src/lib/intel.functions.ts` | `newsAngles` search queries — replace entirely for your signal types |

## What Stays the Same

- The battlecard page layout (`src/routes/battlecard.$competitor.tsx`)
- The live intel fetching and verification logic (`src/lib/intel.functions.ts`)
- The social feed dashboard (`/dashboard`) if you keep it
- The overall card → detail navigation pattern

---

## One Required Setup Step

After generating the app, connect the **Firecrawl connector** in Lovable so live news scraping works. Without it, battlecards will show "Live summary unavailable."

---

## Tips

- **On dimensions**: Use language your sales team uses in deals, not analyst-report language.
- **On win themes**: Be specific to the competitor. "We win on price vs. Acme" is useful. "We win on value" is not.
- **On news signals**: Funding rounds, pricing page changes, new integrations, exec hires/departures, and customer case studies in your segment are almost always high-signal.
- **On updating later**: Once the app is live, use the Lovable MCP for targeted updates — add a competitor, refresh dimensions, adjust a win theme — without rebuilding from scratch.
