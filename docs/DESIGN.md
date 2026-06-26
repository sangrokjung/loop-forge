# loop-forge — Design

> A guided forge that turns a one-line description of a repetitive task into a
> **reusable, self-guarding Claude Code slash command**. The user describes what
> they keep doing by hand; loop-forge diagnoses it into one of **5 loop shapes**,
> interviews for the blanks, **auto-injects two safety devices they didn't know
> they needed** (an independent verifier and a hardstop), previews the result, and
> stamps it as a `/command` they can reuse forever.

This document is the architecture/decision record for making loop-forge a public,
world-usable Claude Code plugin. It is the English-language successor to the
internal Korean skill at `~/qjc-office/dotclaude/skills/loop-forge`.

---

## 0. Fixed decisions (inputs to this design)

These were decided before design and are treated as constraints, not options:

- **Public repo** `qjc-office/loop-forge`, **MIT** license.
- **English-primary assets + runtime multilingual**: every file in the repo is
  English; at runtime the LLM interviews the user and writes the stamped command's
  prose in the **user's own language**.
- **`.claude-plugin` packaging** (Claude Code plugin format).
- **README + hero diagram + 5-archetype diagram**.
- **Reddit launch package** prepared in-repo; **a human does the actual posting**
  (never auto-posted — consistent with the non-goals below).
- Preserve the **5 archetypes**, the **safety model** (verifier = maker ≠ checker,
  hardstop), and the **non-goals** (no unattended scheduling, no auto external
  publishing).

---

## 1. What it is (product framing)

Non-developers cannot author a reusable `/command` that makes an AI repeat a task
reliably. loop-forge closes that gap. It takes a **vague one-liner** and stamps it
into a **reusable slash command**, while automatically attaching the two safety
devices a non-developer doesn't even know to ask for:

1. **Verifier (maker ≠ checker)** — the loop's output is re-checked in a pass that
   is *separate from the pass that produced it*, so the loop can't grade its own
   homework.
2. **Hardstop** — a budget/count/cooldown ceiling, so a loop can't "quietly break
   while burning money/tokens."

That auto-injection is the decisive difference from a plain prompt generator or
from developer-facing skill builders.

**Before → After (the elevator demo):**

```
User: "I want to summarize 100 shop reviews into 3 lines each"
        │
loop-forge:
  1. Diagnoses → Batch loop
  2. Interviews → where are the items? per-item task? where does output land? cap?
  3. Auto-injects → verifier (count in == count out + independent spot re-check)
                    + hardstop (max_items budget + per-item failure cap + abort at 20% failure rate)
  4. Previews → "here's how it will run" (+ optional 1-item sample)
  5. Stamps → /review-summary  (reusable forever; safety baked in)
```

The same machinery covers four more shapes (Pipeline, Refine, Watch, Explore).

---

## 2. Goals and non-goals

### Goals
- One plain-language sentence → a **guarded, reusable** `/command`.
- Works for **non-developers** (no jargon; plain-language interview).
- **Safety by construction**: every stamped loop is born with a verifier and a
  hardstop; the most dangerous shape (Watch) is born with an external-action gate.
- **Anyone in the world** can install and use it (English assets, multilingual
  runtime, marketplace + manual install paths).

### Non-goals (preserved verbatim from the original — CRITICAL)
- ❌ **No unattended scheduling.** loop-forge does not write `launchd`/`cron`
  triggers. A stamped `/command` is launched by a person; inside it, a Watch loop
  may *trigger on a condition/period*, but loop-forge never schedules it to run
  by itself.
- ❌ **No auto external publishing.** The tool stamps a reusable `/command` and
  stops there. It does not send mail, post to social, or hit webhooks on the
  user's behalf. (Watch loops whose *action* is external must carry a dry-run /
  human-approval gate — see §5.)
- ❌ **No 6th archetype.** Everything reduces to Batch/Pipeline/Refine/Watch/
  Explore. If a request doesn't fit, diagnose the nearest shape or ask one
  branch question — never invent a new shape (YAGNI).
- ❌ **Not a reinvention of skill-creator / writing-skills.** Those are
  developer-facing authoring engines. loop-forge is the non-developer layer on
  top: interview + archetype diagnosis + safety injection.

---

## 3. The 5 archetypes (canonical English names)

Non-developer work reduces to five loop shapes. Korean → canonical English:

| ID | English name | One line | Default verifier (auto) | Default hardstop (auto) |
|---|---|---|---|---|
| `batch` | **Batch** (배치 반복) | Same task across N items, none skipped | input N == output N count-match + random K independent re-check (maker≠checker) | `max_items` budget cap · per-item 3-fail skip+log · abort at >20% failure rate |
| `pipeline` | **Pipeline** (파이프라인) | Pass through ordered stages A→B→C | per-stage exit gate (next-stage input fitness) + independent review of final artifact | per-stage retry ≤2 · overall time/cost cap · stop+report if a stage fails twice |
| `refine` | **Refine** (점진 개선) | Make → evaluate → fix, repeated | evaluator separate from maker + explicit scored criteria (no subjective "looks good") | `max_iterations` cap · early-stop on 2× score stagnation (no infinite polishing) |
| `watch` | **Watch** (모니터·트리거) ⚠ most dangerous | Watch a target, act when a condition fires | pre-action gate (independent re-confirm) **+ external action only after dry-run preview or human approval** | daily action cap · cooldown · idempotency key (dedupe triggers) |
| `explore` | **Explore** (탐색·수렴) | Diverge into N candidates → converge to best K | scorer separate from generator (maker≠picker) + diversity check (penalize near-dupes) | candidate-count cap · single round (no infinite re-diverging) |

Each archetype catalog (`references/archetypes/<id>.md`) follows the same
6-section standard: ① diagnostic signals ② slots ③ prompt skeleton ④ default
verifier ⑤ default hardstop ⑥ accepted signal — plus a loop-registry 5-cell map
and one worked example. `batch.md` is the structure template the other four mirror.

---

## 4. Core architecture — 6-stage orchestration

The meta-skill (`skills/loop-forge/SKILL.md`) drives a deterministic 6-stage flow.
Each stage calls a specific asset (lazy-loaded).

```
1 ENTRY        receive the one-line situation ($ARGUMENTS). If empty, ask:
               "What task do you keep doing by hand? Describe it in one line."

2 DIAGNOSE     tools/classify_signals.py → first-pass HINT (ranked + ambiguous).
               LLM makes the FINAL call using references/classifier.md (semantic
               table). Ambiguous / known conflict pair → ONE branch question.
               → archetype ∈ {batch|pipeline|refine|watch|explore}

3 INTERVIEW    references/interviewer.md → archetype-specific slot questions
               (AskUserQuestion, plain language). Re-ask the slots non-developers
               always drop (output location + hardstop inputs + eval criteria);
               offer conservative defaults explicitly. Watch + external action →
               confirm dry-run vs human-approval. Common: scope, name (slug).

4 ASSEMBLE     references/assembler.md → substitute slots into the archetype
 + INJECT        skeleton; AUTO-INJECT verifier/hardstop/registry from the
 + STATIC        archetype catalog → neutral loop spec JSON
   CHECK         (references/loop-spec-schema.md). Then tools/check_safety.py:
               exit 2 (missing verifier/hardstop, or Watch external-gate absent)
               → bounce back to interview. exit 0 → proceed. NON-BYPASSABLE.

5 DRY-RUN      references/assembler.md dry-run depth per archetype: default =
 + APPROVE       text description of skeleton + slots + injected safety; Batch/
               Explore may offer a 1-item sample (cost stated); Watch = description
               ONLY (running a real poll could fire a real send). User must
               EXPLICITLY APPROVE. No approval → no stamping.

6 STAMP        Primary: renderers/claude-code.md → .claude/commands/<name>.md
               (scope: project=<cwd>/.claude/commands, global=~/.claude/commands).
               Optional: renderers/portable-prompt.md → a paste-able prompt block
               (harness-agnostic). Body (skeleton/verifier/hardstop/accepted) is
               IDENTICAL across outputs; only invocation syntax differs.
```

**Hard invariants (must survive into the public version):**
- Stage 4 static check is non-bypassable; a loop without a verifier and a hardstop
  is never stamped.
- Stage 5 approval gate is mandatory; stamping is an irreversible artifact.
- Watch never runs a real trigger during dry-run.

---

## 5. Safety model (preserved + made language-proof)

The safety model is the reason loop-forge exists. Three layers:

1. **Verifier = maker ≠ checker.** Verification runs in a pass separated from
   generation, so the loop can't self-approve its own mistakes. Injected
   automatically from the archetype catalog's ④ section.
2. **Hardstop.** Budget/count/cooldown ceilings so a loop can't run away. Injected
   from the archetype's ⑤ section.
3. **Watch external-action gate.** The only archetype that performs outbound
   actions. Its verifier *must* include "dry-run preview OR human approval first."
   This mirrors the principle "outbound publishing = independent gate" (email is
   drafted, then a human sends).

### 5.1 The deterministic gate (`tools/check_safety.py`)
Before stamping, the assembled spec passes a deterministic check:
1. jsonschema valid (all fields, enums, patterns, registry cells non-empty),
2. `registry.verifier` non-empty,
3. `registry.hardstop` non-empty,
4. if `archetype == "watch"` **or** `external_action == true` → the external gate
   is present.

### 5.2 i18n fix — language-independent external-action gate (KEY DESIGN CHANGE)
**Problem in the original:** the external-gate check is a substring match on
**Korean** markers (`"dry-run"`, `"사람 승인"`, `"승인"`, `"미리보기"`). A Watch
loop whose verifier prose is written in Spanish/Japanese/English ("human approval")
would **silently fail** the gate (only the literal `"dry-run"` token survives
across languages). A safety gate that depends on natural-language substrings is not
multilingual-safe.

**Fix:** add a **structured, language-independent** field to the spec and gate on
*that*, not on prose:

```jsonc
// registry gains one enum field:
"external_gate": "dry_run" | "human_approval" | "none"
```

`check_safety.py` rule becomes: if `archetype == "watch"` or
`external_action == true`, then `registry.external_gate` MUST be `"dry_run"` or
`"human_approval"` (never `"none"`/absent). The human-readable verifier prose can
be in *any* language; enforcement is on the enum. The Stage-3 interview question
("dry-run preview vs human approval?") maps directly onto this enum.

**Backward/robustness:** the verifier prose still describes the gate in the user's
language; the legacy English-marker substring check is retained as a secondary,
advisory signal but is no longer the source of truth.

This single change is what makes "stamp a Watch loop in any language" safe.

---

## 6. The neutral loop spec (the contract)

A platform-neutral JSON object passed between the four internal parts (classifier →
interviewer → assembler → renderers). 9 fields, machine-validated by
`tools/loop_spec.schema.json`. The five loop-registry cells are first-class under
`registry`, so every stamped loop is born registry-shaped.

| Field | Type | Filled by | i18n note |
|---|---|---|---|
| `name` | `^[a-z][a-z0-9-]{1,30}$` | interviewer | ASCII slug; non-Latin input is transliterated/semantically slugged and confirmed |
| `archetype` | enum (5) | classifier | canonical, language-neutral |
| `label` | string | classifier | **renamed from `korean_label`** → stores the canonical English label; rendered in the user's language at stamp time |
| `situation` | string | entry | the user's original one-liner, verbatim (any language) |
| `scope` | enum `project｜global` | interviewer | — |
| `slots` | object | interviewer | keys are English/canonical (defined by the archetype); values are the user's answers (any language) |
| `skeleton` | string | assembler | slot-substituted procedure |
| `external_action` | boolean | interviewer/assembler | Watch defaults `true` |
| `registry` | object (6 cells) | assembler | `trigger/gate/verifier/hardstop/accepted_signal` **+ new `external_gate` enum** |

Schema enforces: all fields `required`, `additionalProperties:false` (typo
guard), enum/pattern checks, every registry cell `minLength≥1`, `external_gate`
enum.

---

## 7. i18n strategy — "English assets, multilingual behavior"

The single most important cross-cutting concern. Stated as crisp rules:

### 7.1 Asset language = English (single source of truth)
Every file in the repo is English: `SKILL.md`, all `references/**`, `tools/**`
code + comments, the JSON schema descriptions, README, command/skill names, slot
keys, archetype IDs. There is **no** per-language copy of any asset. (This is what
keeps the project maintainable for a global audience.)

### 7.2 Runtime language = the user's
The orchestrator infers the user's language from the situation one-liner and
conducts the **entire interaction** in it:
- every AskUserQuestion prompt, the analogy, slot questions, missing-slot re-asks,
  and the explicit default-value confirmations are in the user's language;
- jargon gets a parenthetical plain-language gloss on first use, in that language;
- if the language is genuinely ambiguous, fall back to English and offer to switch.

This is **LLM-driven, not translation-table-driven** — no localized string files.

### 7.3 Stamped-artifact language policy
The output `/command` is **bilingual by layer**:
- **User's language**: the human-readable prose — `description`, the analogy, the
  procedure narration, and the verifier/hardstop/accepted explanations, the call
  instructions.
- **English/canonical**: structural tokens — frontmatter keys
  (`description`/`argument-hint`), the archetype id, registry field names, and the
  ASCII slug `name`.

Rationale: a Spanish user gets a command they can read and a teammate's Claude Code
can still parse the structure.

### 7.4 Deterministic scorer degrades gracefully (no language lock-in)
`tools/classify_signals.py` ships an **English** keyword set (`SIGNALS`) as the
first-pass hint. For non-English input the scorer simply returns `top: null`
(no signal) → the LLM classifies directly from `references/classifier.md`'s
**semantic** table (language-agnostic meaning, not surface keywords).

**Invariant:** classification correctness *never depends* on language-specific
keywords. The scorer is always a hint; the LLM is the final, language-agnostic
classifier. (A pluggable per-language keyword overlay is possible later but is
explicitly out of scope for v1.)

### 7.5 Safety gate is language-independent
Per §5.2, the external-action gate is enforced on the `registry.external_gate`
enum, not on natural-language markers. So a Watch loop stamped in any language
still passes the deterministic safety check.

### 7.6 Slug transliteration
`name` must match `^[a-z][a-z0-9-]{1,30}$`. Non-Latin answers are transliterated /
semantically slugged to ASCII by the LLM and **confirmed** with the user (the
original Korean-specific rule in `interviewer.md §4.2` is generalized to any
language).

---

## 8. Outputs & the equivalence contract

### 8.1 Primary output — Claude Code slash command
`renderers/claude-code.md` renders the spec to `.claude/commands/<name>.md`:
- frontmatter `description` (situation + label) + `argument-hint`;
- `# /<name>` title + analogy; `## Input: $ARGUMENTS` (empty-input fallback);
- `## Procedure` (skeleton, with the gate baked in); `## Verifier (auto)`
  (`registry.verifier`, verbatim); `## Hardstop` (`registry.hardstop`, verbatim);
  `## Done signal` (`registry.accepted_signal`, verbatim); `## How to run`
  (`registry.trigger`).
- Safety can't be weakened by call args: `$ARGUMENTS` cannot raise the hardstop.

### 8.2 Optional output — Portable Prompt (generalized from the Codex render)
The original second renderer targeted Codex but, per the internal mechanism
research, Codex's native custom-prompts are **deprecated** and unverified, so the
render was already a durable **paste-able prompt block** (FALLBACK). For the world
version we **generalize this to a harness-agnostic "Portable Prompt"** export:
the same body (skeleton/verifier/hardstop/accepted, byte-identical) wrapped with a
one-line "paste this into your agent" header. It works in Codex, Cursor, ChatGPT,
etc. This is an **opt-in bonus**, not a launch dependency — the public README
leads with the Claude Code command.

> Decision: drop Codex-specific deprecation discussion and QJC-internal paths from
> the public face; keep the rationale as a short note in
> `references/portable-prompt.md`. (Assumption — see §13.)

### 8.3 Equivalence contract
Both outputs derive from **one** loop spec. The four body sections are **identical**
across outputs; the only allowed difference is invocation/variable syntax
(`/name` + `$ARGUMENTS` vs paste-block). A diff of the two outputs must be confined
to the invocation lines.

---

## 9. Plugin structure & discovery

### 9.1 Repository layout (target)
```
loop-forge/
├── .claude-plugin/
│   ├── plugin.json          # plugin manifest (rewritten to match framing)
│   └── marketplace.json     # self-marketplace listing this one plugin (NEW)
├── commands/
│   └── loop-forge.md        # /loop-forge entry (alias /loop) → invokes the skill
├── skills/
│   └── loop-forge/
│       ├── SKILL.md         # the meta-skill (English), model-invoked by description
│       ├── references/      # classifier, interviewer, assembler, schema,
│       │   ├── archetypes/   #   5 archetype catalogs
│       │   ├── renderers/    #   claude-code.md, portable-prompt.md
│       │   └── ...
│       └── tools/           # classify_signals.py, check_safety.py, schema,
│                            #   corpus.jsonl, tests, examples, smoke_e2e.sh
├── assets/images/           # hero.svg, archetypes.svg
├── docs/
│   ├── DESIGN.md            # this file
│   ├── PLAN.md
│   └── launch/reddit.md     # launch package (human posts)
├── README.md                # hero + 5 archetypes + install + safety + non-goals
├── LICENSE                  # MIT (present)
└── .gitignore               # present
```

### 9.2 Discovery mechanism (three layers)
1. **Marketplace install** (primary). The repo is *its own marketplace*: it ships
   `.claude-plugin/marketplace.json` listing the `loop-forge` plugin (source `.`).
   Users run `/plugin marketplace add qjc-office/loop-forge` then
   `/plugin install loop-forge@loop-forge`.
2. **Skill auto-activation.** `skills/loop-forge/SKILL.md`'s English `description`
   carries the trigger phrases (e.g. "make this repeatable", "automate this",
   "turn this into a command", "loop over N items", "do X every time Y",
   "generate several and pick the best"), so the model invokes it on intent.
3. **Explicit command.** `/loop-forge` (alias `/loop`) for users who want a direct
   entry. The command is a thin wrapper that hands `$ARGUMENTS` to the skill flow.

### 9.3 `plugin.json` correction
The scaffolded description ("Forge resilient autonomous loops … self-pace and stop
cleanly") implies autonomous/self-pacing loops, which conflicts with the
"no unattended scheduling" non-goal. Recommended description:

> "Turn a one-line description of a repetitive task into a reusable, self-guarding
> Claude Code slash command — diagnosed into one of 5 loop shapes, with an
> independent verifier and a hardstop auto-injected."

---

## 10. Distribution paths

| Path | Steps | Audience |
|---|---|---|
| **Marketplace (recommended)** | `/plugin marketplace add qjc-office/loop-forge` → `/plugin install loop-forge@loop-forge` | most users |
| **Manual git (GitHub raw / clone)** | `git clone https://github.com/qjc-office/loop-forge` → `/plugin marketplace add ./loop-forge` (local path), or copy `skills/loop-forge` → `~/.claude/skills/` and `commands/loop-forge.md` → `~/.claude/commands/` | users avoiding the marketplace flow / air-gapped |

Both paths are documented in the README. The manual path makes the plugin usable
even without the marketplace UI (copy the skill + command into `~/.claude`).

---

## 11. README + diagrams (spec)

### 11.1 README (English) outline
1. **Hero**: one-line value prop + the before→after demo (§1).
2. **What it does / why it's different**: the two auto-injected safety devices.
3. **5 archetypes** table (English names, one-liners, the verifier+hardstop each).
4. **Install** (marketplace + manual).
5. **Worked example** (`/review-summary`, the Batch golden output).
6. **Safety model** (verifier = maker ≠ checker, hardstop, Watch external gate).
7. **Multilingual note** (English assets / your-language interview & command).
8. **Non-goals** (no unattended scheduling, no auto publishing, no 6th shape).
9. **License** (MIT).

### 11.2 Hero diagram (`assets/images/hero.svg`)
The forge metaphor: a vague one-liner enters →
`[diagnose → interview → inject safety → preview]` → a reusable `/command` exits,
with the verifier + hardstop drawn as two "stamped-on" guards.

### 11.3 5-archetype diagram (`assets/images/archetypes.svg`)
Five small glyphs in one row:
- **Batch**: one task fanning out to N items.
- **Pipeline**: A→B→C with gates between stages.
- **Refine**: a loop arrow generate→evaluate→fix with a stop sign.
- **Watch**: an eye → condition → a gated outbound action (lock icon).
- **Explore**: N candidates diverging → K selected.
Each glyph annotated with its English name + one-liner. Single source style;
dark background acceptable; no external font dependency (use system/SVG-safe).

---

## 12. Reddit launch package (`docs/launch/reddit.md`)

Prepared in-repo; **a human posts** (no auto-posting — non-goal alignment).
Contents:
- Target subreddits with rationale (e.g. r/ClaudeAI, r/ClaudeCode if it exists,
  r/Anthropic; optionally r/LLMDevs). Note each sub's self-promo rules.
- Per-sub **title + body + first-comment** drafts. Hook = the safety angle:
  "It auto-adds the guardrails you didn't know your automation needed" + the
  before→after demo + the "non-developer friendly" angle.
- An honest tone: what it is, what it deliberately does *not* do (the non-goals),
  install in two lines, link to the repo.
- A **posting checklist** for the human (read each sub's rules, post off-peak,
  reply to comments, don't cross-post spam).

---

## 13. Assumptions (stated, since no clarifying questions were asked)

1. **Codex → Portable Prompt.** The public version generalizes the Codex renderer
   into a harness-agnostic "Portable Prompt" export and removes Codex-specific
   deprecation discussion + QJC-internal paths from public assets. The Claude Code
   command is primary; the portable prompt is an opt-in bonus. (If Codex-specific
   branding is wanted, it can be reinstated as a labeled variant.)
2. **`korean_label` → `label`.** The spec field is renamed and stores the canonical
   English label; the user-language label is rendered into the artifact prose.
3. **`registry.external_gate` enum added** to make the Watch safety gate
   language-independent (§5.2). This is a schema + check_safety change.
4. **Self-marketplace.** The repo ships its own `marketplace.json` so
   `/plugin marketplace add qjc-office/loop-forge` works without a separate
   marketplace repo.
5. **Org/repo names.** GitHub org `qjc-office`, repo `loop-forge`, default branch
   `main`. README/links use `https://github.com/qjc-office/loop-forge`.
6. **No commits.** Deliverables are written to the working tree only; committing/
   pushing/publishing is left to a human (this also satisfies "no auto external
   publishing" for the launch itself).
7. **Tests/corpus localized to English.** The classifier corpus and tests are
   rewritten with English examples; the ambiguity (branch-question) cases are
   preserved in English.

---

## 14. Mapping — original Korean skill → public English plugin

| Original (`dotclaude/skills/loop-forge`) | Public (`qjc-office/loop-forge`) | Change |
|---|---|---|
| `SKILL.md` (Korean, `/루프`) | `skills/loop-forge/SKILL.md` (English) + `commands/loop-forge.md` | translate; add language-detection + render-in-user-language rules; `/loop-forge` (alias `/loop`) |
| `references/classifier.md` (Korean) | English | translate; emphasize LLM-final/language-agnostic |
| `references/interviewer.md` (Korean) | English | translate; generalize slug transliteration to any language; questions are templates rendered in user's language |
| `references/assembler.md` | English | translate; add `external_gate` injection |
| `references/archetypes/*.md` (5) | English | translate; canonical English names; same 6-section standard |
| `references/renderers/claude-code.md` | English | translate; keep equivalence contract |
| `references/renderers/codex.md` + `codex-prompt-mechanism.md` | `references/portable-prompt.md` | generalize to portable paste-block; drop QJC-internal paths/deprecation deep-dive |
| `references/loop-spec-schema.md` | English | translate; `korean_label`→`label`; add `external_gate` |
| `tools/loop_spec.schema.json` | same | `korean_label`→`label`; add `registry.external_gate` enum; English descriptions |
| `tools/classify_signals.py` | same | English `SIGNALS`; English comments; English conflict-pair docs |
| `tools/check_safety.py` | same | gate on `external_gate` enum (language-proof) + keep English-marker advisory; English messages |
| `tools/corpus.jsonl` + tests | same | English corpus + tests (top-1 on unambiguous, ambiguous-flag on conflict pairs) |
| `tools/examples/*` | same | English golden spec + claude-command + portable-prompt |
| (none) | `.claude-plugin/marketplace.json` | NEW (self-marketplace) |
| `.claude-plugin/plugin.json` | same | rewrite description to match framing (§9.3) |
| (none) | `README.md`, `assets/images/{hero,archetypes}.svg`, `docs/launch/reddit.md` | NEW |

---

## 15. Acceptance criteria (definition of done for the public plugin)

- `/plugin marketplace add <local clone>` + `/plugin install loop-forge@loop-forge`
  succeeds; `/loop-forge` appears; the skill auto-activates on an English intent
  phrase.
- A full English run (e.g. "summarize 100 reviews into 3 lines") produces a Batch
  command with verifier + hardstop; `check_safety.py` exit 0.
- A Watch run with an outbound action **cannot** be stamped without
  `external_gate ∈ {dry_run, human_approval}` (check_safety exit 2 otherwise).
- A non-English run (e.g. the same intent in another language) interviews + stamps
  the command's prose in that language, with English structural tokens, and still
  passes the deterministic safety gate.
- `classify_signals.py` tests pass: top-1 on the English unambiguous corpus,
  `ambiguous` flag on each conflict-pair case.
- README renders with hero + 5-archetype diagrams; non-goals stated; MIT.
- Reddit package present; nothing is auto-posted.
- No 6th archetype anywhere; no `launchd`/`cron`/auto-publish code paths.
