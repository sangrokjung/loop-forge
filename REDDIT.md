# loop-forge — Reddit Launch Package

> ⚠️ **DO NOT POST FROM AN AGENT. THIS FILE IS A DRAFT, NOT A PUBLISH ACTION.**
> Every title, body, comment, and image reference below is a **human-posts-it**
> draft. loop-forge's own non-goal is "no auto external publishing," and this launch
> follows the same rule: a person reads each subreddit's rules, picks a draft, edits
> the tone to fit, and posts by hand. Nothing here is auto-posted, cross-posted, or
> queued. (See `docs/DESIGN.md` §12 and §0.)

**Repo:** https://github.com/sangrokjung/loop-forge — Claude Code plugin, **MIT**, open source.
**Hero image to attach (all posts that allow an image):** `assets/images/hero.png`
**Secondary image (optional, for image-friendly subs):** `assets/images/archetypes.png`

---

## 1. Target subreddits — priority & posting rules

Post to **one subreddit per day** (Reddit's spam filters and most sub rules penalize
same-content blasts). Lead with r/ClaudeAI, then space the rest out over 1–2 weeks.
Re-read each sub's current sidebar rules right before posting — rules change.

| Priority | Subreddit | Fit | Self-promo rule (verify live) | Suggested flair | Best day/time (US-centric) |
|---|---|---|---|---|---|
| **1 (primary)** | **r/ClaudeAI** | Highest — Anthropic/Claude users who live in this exact problem | Project shares allowed if relevant + you engage in comments. Reddit's general 9:1 rule applies (≤10% of your activity self-promo). No low-effort "check out my thing" drops. | `Built with Claude` or `Productivity` (fallback `Resources`) | Tue–Thu, 8–10am ET |
| **2** | **r/ClaudeCode** | Highest topical match — it *is* a Claude Code plugin | Smaller, tool/showcase posts are on-topic and welcome. Still engage in comments. | `Showcase` / `Tools` / `Resource` (whichever exists) | Wed–Thu morning ET |
| 3 (secondary) | **r/LocalLLaMA** | Technical, skeptical of marketing; **MIT + the verifier/hardstop engineering is the hook** | Strict on self-promo and hype. Must lead with technical substance, plain tone, no emoji-marketing. Open-source dramatically helps. | `Resources` or `Tutorial \| Guide` | Mon–Wed, 9–11am ET |
| 4 (secondary) | **r/SideProject** | "I built X" posts are the whole point | Self-promo friendly; expects a genuine build story + link. Flair lightly enforced. | `Built with AI` / default | Any weekday morning |
| 5 (secondary) | **r/artificial** | Broad AI audience, less technical | Tolerant of relevant shares; remove jargon, keep it accessible. Lower-priority fit. | (sub uses link/text flairs only) | Tue–Thu midday ET |

> Skip aggressive cross-posting. If a post does well on r/ClaudeAI, a *separately
> reworded* post on r/ClaudeCode a few days later is fine — do not copy-paste the same
> title/body across subs on the same day.

---

## 2. Titles — 2–3 options per subreddit

Humble "I built …" framing. No clickbait, no "🚀 game-changer," no inflated numbers.
The value is stated plainly.

### r/ClaudeAI
1. `I built a Claude Code plugin that turns "I keep doing this by hand" into a reusable, self-guarding slash command`
2. `Made a small open-source tool: describe a repetitive task in one line, get a /command with a verifier + a hardstop auto-added`
3. `loop-forge — a non-developer way to stamp repetitive tasks into safe, reusable Claude Code commands (MIT)`

### r/ClaudeCode
1. `I built loop-forge: one sentence → a guarded, reusable slash command (5 loop shapes, verifier + hardstop baked in)`
2. `Open-source plugin that diagnoses your repetitive task into 1 of 5 loop shapes and stamps a /command with safety devices auto-injected`
3. `Turning recurring prompts into reusable /commands — without forgetting the guardrails. Feedback welcome (MIT)`

### r/LocalLLaMA
1. `loop-forge (MIT): a meta-skill that won't stamp an automation loop unless it has an independent verifier and a hardstop`
2. `Open-source: classifies a repetitive task into 5 loop shapes, then auto-injects maker≠checker verification + a budget/count hardstop`
3. `Built a non-bypassable safety gate for AI loops (verifier + hardstop, language-independent external-action enum) — open source`

### r/SideProject
1. `I built loop-forge — describe a repetitive task in one line, get a reusable, self-guarding command. Free & open source`
2. `My weekend-ish project: a tool that turns "do this for all 100 items" into a safe, reusable command (MIT)`

### r/artificial
1. `I built a free tool that turns a one-line task description into a reusable AI command with built-in guardrails`
2. `loop-forge: making AI automation safe-by-default for people who don't code (open source)`

---

## 3. Body draft (adapt tone per sub)

> One base body below. For **r/LocalLLaMA**, trim the analogy and lead harder with the
> safety/engineering bullets. For **r/artificial**, drop the jargon and keep the
> problem→install lines. For **r/SideProject**, keep the build-story framing.

---

**The problem**

If you don't code, you can only write one-shot prompts — you re-type the same
instruction by hand every time. You can't author a reusable `/command` that makes an
AI repeat a task reliably. And even if you could, you wouldn't know to add the
guardrails that keep an automated loop from quietly breaking. So the repetitive work
just stays manual.

**What I built**

loop-forge takes a vague one-liner and stamps it into a **reusable slash command** —
and automatically attaches the two safety devices a non-developer doesn't even know to
ask for:

- **Verifier (maker ≠ checker)** — the loop's output is re-checked in a pass that's
  *separate* from the one that produced it, so the loop can't grade its own homework.
- **Hardstop** — a budget / count / cooldown ceiling, so a loop can't quietly run away
  while burning tokens.

It runs a 6-stage flow: receive your one line → **diagnose** it into one of 5 loop
shapes → **interview** you for the blanks → **auto-inject** the verifier, the hardstop,
and (for outbound actions) an external-action gate → **preview** how it'll run → and
only after you approve, **stamp** it as a `/command` you can run forever. The safety
check is non-bypassable: it won't stamp a loop that's missing a guard.

```
You:  "I want to summarize 100 shop reviews into 3 lines each"
        │
loop-forge:
  1. Diagnoses → Batch loop
  2. Interviews → where are the items? per-item task? where does output land? a cap?
  3. Auto-injects → verifier (count in == count out + independent spot re-check)
                  + hardstop (max-items budget + per-item fail cap + abort at 20% failure)
  4. Previews → "here's how it will run" (+ optional 1-item sample)
  5. Stamps → /review-summary   (reusable forever; safety baked in)
```

**The 5 loop shapes** (there's no sixth — it never invents one):

| Shape | When to use it | Example |
|---|---|---|
| **Batch** | Same task across N items, none skipped | "Summarize all 100 reviews into 3 lines each" |
| **Pipeline** | Pass through ordered stages A → B → C | "Take a transcript through outline → draft → polish" |
| **Refine** | Make → evaluate → fix, repeated | "Draft a headline, score it, improve until good" |
| **Watch** ⚠️ | Watch a target, act when a condition fires | "Every time an email arrives, draft a reply" |
| **Explore** | Diverge into N candidates → converge to best K | "Generate a few options and pick the best one" |

It also works in **any language**: it detects the language of your one-liner, runs the
whole interview in it, and writes the stamped command's prose in it — while keeping the
structural tokens canonical so a teammate's harness can still parse it. Every file in
the repo is English; there's no per-language copy.

**Install** (one line, in a Claude Code session):

```
/plugin marketplace add sangrokjung/loop-forge
/plugin install loop-forge@loop-forge
```

Then: `/loop "summarize 100 reviews"`

**It's MIT-licensed and fully open source:** https://github.com/sangrokjung/loop-forge

I built this to scratch my own itch and I'm sure there are rough edges — honest
feedback, bug reports, and "this loop shape doesn't fit my case" examples are very
welcome. PRs too.

*(Attach `assets/images/hero.png`.)*

---

## 4. First-comment / expected-FAQ replies

Post the repo link as a top comment if the body is text-only, and pre-stage these
replies — they'll likely come up.

**Q: Why not just use `skill-creator` / `writing-skills`?**
> Those are developer-facing authoring engines — they assume you can write and reason
> about a skill's structure. loop-forge is the *non-developer layer on top*: a
> plain-language interview + shape diagnosis + automatic safety injection. It doesn't
> reimplement them; if you're comfortable authoring skills directly, you may not need
> it. Its whole reason to exist is auto-adding the verifier + hardstop that a
> non-coder wouldn't know to ask for.

**Q: Does it support Codex / Cursor / other agents?**
> The primary output is a native Claude Code slash command. It can *also* render the
> same loop as a harness-agnostic **Portable Prompt** — a paste-able block you drop
> into Codex, Cursor, ChatGPT, etc. Both outputs come from one spec, so the body
> (skeleton / verifier / hardstop / done-signal) is byte-identical; only the
> invocation syntax differs. The portable export is an opt-in bonus, not the headline.

**Q: Can a non-developer actually use this?**
> That's the target user. You describe the task in one plain sentence; it asks a few
> plain-language questions (where are the items? where should output go? a cap?) and
> shows you a preview before stamping anything. No code, no YAML to hand-edit. The
> jargon gets a parenthetical plain-language gloss on first use, in your language.

**Q: Is it fully autonomous? Does it run on a schedule / in the background?**
> No — by design. loop-forge does **not** write `launchd`/`cron` triggers and never
> publishes externally on its own. It stamps a reusable `/command` and stops there; a
> person launches that command. A **Watch** loop can trigger on a condition while it's
> running, but any *outbound* action (sending, posting, hitting a webhook) is born
> requiring a dry-run preview or human approval first — same principle as drafting an
> email and letting a person hit send.

**Q: How does the "safety" actually hold up — isn't it just a prompt?**
> There's a deterministic gate (`check_safety.py`) that the assembled spec must pass
> *before* stamping: it fails if the verifier or hardstop is missing, or if a
> Watch/external loop lacks its external-action gate. It's non-bypassable — call args
> can't raise a hardstop. The external-action gate is enforced on a structured enum
> (not on natural-language wording), so it holds even when the loop is stamped in a
> non-English language.

---

## 5. Pre-post checklist (for the human posting)

Run through this **every time**, per subreddit:

- [ ] **Read the subreddit's current rules + sidebar/wiki** right before posting (rules
      change; self-promo policies especially).
- [ ] **Account check:** posting from an account with real karma + age and a genuine
      comment history in AI subs — not a fresh/throwaway account (auto-removed as spam).
- [ ] **Self-promo ratio (9:1):** in the days around the post, your activity is mostly
      genuine participation, not just your own link. Comment on others first.
- [ ] **One subreddit per day.** No same-day multi-sub blast; no copy-paste cross-posts.
- [ ] **Pick + apply the right flair** for that sub (table in §1). A missing flair gets
      posts auto-filtered in several subs.
- [ ] **Tone-match the body** to the sub (LocalLLaMA = technical/plain; artificial =
      jargon-free; SideProject = build story).
- [ ] **Attach `assets/images/hero.png`** if the sub allows image posts; otherwise put
      the repo link as the **first comment**, not buried.
- [ ] **Disclose authorship honestly** ("I built…") — no astroturfing, no sockpuppets.
- [ ] **State the non-goals** (no unattended scheduling, no auto-publishing) — being
      upfront about limits builds trust, especially in r/LocalLLaMA.
- [ ] **Be available to reply** for the first few hours; pre-staged FAQ answers (§4)
      ready. Engagement is what most subs' self-promo rules actually require.
- [ ] **No inflated claims / fake metrics / clickbait.** Value stated plainly.
- [ ] **MIT + open-source link present and correct:** `https://github.com/sangrokjung/loop-forge`.
- [ ] After posting: monitor for rule-removal; if removed, message mods politely rather
      than reposting.

---

> Reminder: this is a **drafting document**. The agent does not post. A human owns the
> actual submission, edits to fit, and engages in the thread.
