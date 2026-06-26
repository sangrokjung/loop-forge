# loop-forge — Implementation Plan

Phased plan to ship `qjc-office/loop-forge` as a public, world-usable Claude Code
plugin. Read alongside `DESIGN.md` (architecture/decisions). **Do not commit/push/
publish** — write to the working tree only; a human commits and posts.

Source of truth for the porting work: the internal Korean skill at
`~/qjc-office/dotclaude/skills/loop-forge` (SKILL.md + references/** + tools/**).

**Non-negotiable invariants (every phase must preserve):**
- 5 archetypes only (Batch/Pipeline/Refine/Watch/Explore) — no 6th.
- Verifier (maker ≠ checker) + hardstop auto-injected into every stamped loop.
- Watch external action → dry-run/human-approval gate; `check_safety.py` exit 2 if
  absent; non-bypassable Stage-4 static check + Stage-5 approval gate.
- Non-goals: no unattended scheduling (launchd/cron), no auto external publishing.

---

## Phase 0 — Repo prep & decisions lock (no code)
**Goal:** confirm the working tree and lock the decisions that ripple through all
phases.

- [ ] Verify tree: `.claude-plugin/plugin.json`, `commands/.gitkeep`,
      `skills/loop-forge/.gitkeep`, `assets/images/.gitkeep`, `LICENSE`,
      `.gitignore`, `docs/` exist.
- [ ] Lock schema changes (apply in Phase 3): `korean_label → label`; add
      `registry.external_gate` enum (`dry_run|human_approval|none`).
- [ ] Lock renderer decision: second output is the harness-agnostic **Portable
      Prompt** (Codex generalized); Claude Code command is primary.
- [ ] Lock names: command `/loop-forge` (alias `/loop`); skill `loop-forge`;
      repo `qjc-office/loop-forge`; branch `main`.

**Done when:** decisions above are reflected as TODO anchors in this plan; no
surprises remain for later phases.

---

## Phase 1 — Port assets to English (largest phase)
**Goal:** translate/rewrite every internal asset into English, preserving structure
1:1. No behavior change yet beyond language + the renames locked in Phase 0.

- [ ] `skills/loop-forge/SKILL.md` — English. Sections: what it is, triggers
      (English phrases), 5 archetypes (English names), the 6-stage orchestration,
      "never do" (CRITICAL list), lazy-load reference table, non-goals. Add the
      **language-detection rule** (interview + render in user's language) and the
      stamped-artifact language policy (DESIGN §7.2–7.3).
- [ ] `references/classifier.md` — English; keep the 2-layer design (scorer hint →
      LLM final), the 3 conflict pairs, branch questions. Emphasize that the LLM is
      the language-agnostic final classifier.
- [ ] `references/interviewer.md` — English; per-archetype slot questions as
      **templates** rendered in the user's language at runtime; missing-slot
      re-ask rules + conservative defaults; Watch external-action question mapped
      to the `external_gate` enum; generalize slug transliteration to any language.
- [ ] `references/assembler.md` — English; slot substitution, auto-injection of
      verifier/hardstop/registry, **inject `external_gate`** from the interview
      answer, dry-run depth table (Watch = description only), static-check gate.
- [ ] `references/archetypes/{batch,pipeline,refine,watch,explore}.md` — English;
      canonical English names; same 6-section standard + registry map + example.
      `batch.md` remains the structure template.
- [ ] `references/renderers/claude-code.md` — English; field→section mapping;
      `$ARGUMENTS` rules; "safety can't be weakened by args"; equivalence contract.
- [ ] `references/portable-prompt.md` — NEW (replaces `codex.md` +
      `codex-prompt-mechanism.md`). Harness-agnostic paste-block format; one-line
      "paste into your agent" header; equivalence contract; drop QJC-internal
      paths + Codex deprecation deep-dive (keep a 3-line "why a paste-block"
      rationale).
- [ ] `references/loop-spec-schema.md` — English; document `label` (was
      `korean_label`) and the new `registry.external_gate`.

**Done when:** every reference reads as native English, no Korean strings remain in
public assets (`grep -rP '[\x{AC00}-\x{D7A3}]' skills/ commands/ README* docs/`
returns nothing except intentionally quoted user examples), and structure mirrors
the original 1:1.

---

## Phase 2 — i18n runtime behavior wiring
**Goal:** make "English assets, multilingual behavior" concrete in the orchestration
prose (DESIGN §7).

- [ ] SKILL.md Stage 1: detect user language from the one-liner; conduct all
      stages in it; fall back to English if ambiguous (offer to switch).
- [ ] SKILL.md Stage 6 + renderers: artifact language policy — prose in user's
      language, structural tokens (frontmatter keys, archetype id, registry field
      names, slug) in English.
- [ ] interviewer.md: jargon gets a parenthetical plain-language gloss in the
      user's language on first use; defaults are shown explicitly (no silent
      defaults).
- [ ] classifier.md: explicit note that non-English input yields scorer
      `top:null` → LLM semantic classification (correctness never depends on
      language-specific keywords).

**Done when:** a reviewer can trace, from SKILL.md alone, how a Japanese/Spanish
user gets a Japanese/Spanish interview + command with English structure.

---

## Phase 3 — Tools, schema & the language-proof safety gate
**Goal:** apply the schema renames + the `external_gate` enum, make the safety gate
language-independent, and re-localize the deterministic scorer.

- [ ] `tools/loop_spec.schema.json`: `korean_label → label`; add
      `registry.external_gate` enum `["dry_run","human_approval","none"]`
      (required); English descriptions; keep `additionalProperties:false`.
- [ ] `tools/check_safety.py`: gate the Watch/external-action requirement on
      `registry.external_gate ∈ {dry_run, human_approval}` (the source of truth);
      keep the English-marker substring scan as an advisory secondary; English
      messages. Preserve exit codes (0 pass / 2 block).
- [ ] `tools/classify_signals.py`: replace `SIGNALS` with English keyword sets
      mirroring each archetype's ① section; English comments; keep `CONFLICT_PAIRS`
      (batch↔watch, pipeline↔refine, batch↔explore) + ambiguity logic.
- [ ] `tools/corpus.jsonl`: English corpus — ~10 unambiguous per archetype + the
      conflict-pair ambiguous cases.
- [ ] `tools/test_classify_signals.py`: top-1 on unambiguous; `ambiguous` flag on
      each conflict-pair case. English.
- [ ] `tools/test_check_safety.py`: cover (a) missing verifier → exit 2,
      (b) missing hardstop → exit 2, (c) Watch with `external_gate:none` → exit 2,
      (d) Watch with `external_gate:dry_run` → exit 0, (e) **non-English verifier
      prose + `external_gate:human_approval` → exit 0** (proves language-proofing).
- [ ] `tools/examples/batch/{spec.json,claude-command.md,portable-prompt.md}` +
      `tools/examples/{pipeline,refine,watch,explore}/spec.json`: English golden
      outputs; all specs pass `check_safety.py`.
- [ ] `tools/smoke_e2e.sh`: English; runs schema-validate + check_safety on all
      example specs.

**Done when:**
`cd skills/loop-forge/tools && uv run --with pytest --with jsonschema pytest -v`
is green; every example spec is `check_safety.py` exit 0; the Watch non-English
test (e) passes.

---

## Phase 4 — Plugin packaging & discovery
**Goal:** make the repo installable three ways (DESIGN §9–§10).

- [ ] `.claude-plugin/plugin.json`: rewrite `description` to the framing in
      DESIGN §9.3; confirm name/license/keywords/homepage/repository.
- [ ] `.claude-plugin/marketplace.json`: NEW self-marketplace listing the
      `loop-forge` plugin (source `.`), with name + description.
- [ ] `commands/loop-forge.md`: thin `/loop-forge` entry (alias `/loop`) that hands
      `$ARGUMENTS` to the skill flow; English; argument-hint.
- [ ] `skills/loop-forge/SKILL.md` frontmatter `description`: English trigger
      phrases for model auto-activation (DESIGN §9.2).
- [ ] Remove `.gitkeep` placeholders that now have real files.

**Done when:** in a scratch checkout, `/plugin marketplace add <local path>` then
`/plugin install loop-forge@loop-forge` registers the plugin; `/loop-forge` is
listed; the skill auto-activates on "automate this" / "make this repeatable".

---

## Phase 5 — README + diagrams
**Goal:** the public face (DESIGN §11).

- [ ] `README.md` (English): hero + before→after demo; what/why (the two safety
      devices); 5-archetype table; install (marketplace + manual); worked example
      (`/review-summary`); safety model; multilingual note; non-goals; MIT.
- [ ] `assets/images/hero.svg`: forge metaphor (one-liner → diagnose→interview→
      inject→preview → reusable `/command` with two stamped guards). No external
      font dependency.
- [ ] `assets/images/archetypes.svg`: 5 glyphs in a row (Batch fan-out / Pipeline
      gated A→B→C / Refine loop+stop / Watch eye→gated outbound / Explore
      diverge→converge), each annotated with English name + one-liner.
- [ ] Wire the two images into the README hero + archetypes sections.

**Done when:** README renders correctly on GitHub (images load, tables valid),
non-goals are explicit, and a newcomer understands the value + safety in <60s.

---

## Phase 6 — Reddit launch package (human posts)
**Goal:** ready-to-post drafts; no auto-posting (DESIGN §12).

- [ ] `docs/launch/reddit.md`: target subreddits + rationale + each sub's self-promo
      rules; per-sub title/body/first-comment drafts (hook = the safety angle +
      before→after + non-developer friendly); honest tone incl. the non-goals;
      a posting checklist for the human.

**Done when:** a human can copy a draft, read the target sub's rules, and post
without further writing. Nothing in the repo posts automatically.

---

## Phase 7 — Verification & release readiness (no commit)
**Goal:** prove the acceptance criteria (DESIGN §15) before handing off.

- [ ] Tests green (Phase 3) + every example spec `check_safety.py` exit 0.
- [ ] Manual: full English Batch run → command with verifier + hardstop.
- [ ] Manual: Watch + outbound action **blocked** without `external_gate`; allowed
      with `dry_run`/`human_approval`.
- [ ] Manual: non-English run → prose in that language, English structural tokens,
      safety gate still passes.
- [ ] Lint: no Korean in public assets; no `launchd`/`cron`/auto-publish code; no
      QJC-internal absolute paths; no 6th archetype.
- [ ] Install smoke: marketplace add + install in a scratch checkout; `/loop-forge`
      present; skill auto-activates.
- [ ] Hand off: list the working-tree files changed/created; **do not commit**.

**Done when:** all acceptance criteria in DESIGN §15 pass and a hand-off summary of
working-tree paths is produced (no git commit/push).

---

## Dependency order & parallelism

```
Phase 0
  └─ Phase 1 (port assets) ──┬─ Phase 2 (i18n runtime)      ┐
                             └─ Phase 3 (tools/schema/gate) ┘─ Phase 4 (packaging)
                                                                    └─ Phase 5 (README/diagrams) ─ Phase 6 (Reddit) ─ Phase 7 (verify)
```
- Phase 1 gates everything (assets must exist in English first).
- Phases 2 and 3 are independent and can run in parallel after Phase 1.
- Phase 4 needs 1–3; Phase 5 needs 4; Phase 6 needs 5; Phase 7 last.

## Risk register

| Risk | Mitigation |
|---|---|
| Translation drifts the safety semantics | Port section-by-section against the original; Phase 7 lint + tests; verifier/hardstop/accepted prose kept verbatim across the two renderers |
| Language-fragile safety gate ships | Phase 3 makes the gate enum-based; test (e) proves a non-English Watch loop still gates |
| `plugin.json`/`marketplace.json` format errors block install | Phase 4 scratch-checkout install smoke before hand-off |
| Codex generalization confuses users | Public README leads with Claude Code; Portable Prompt is a clearly-labeled opt-in bonus |
| Accidental scope creep into scheduling/publishing | Phase 7 lint greps for `launchd`/`cron`/auto-publish; non-goals restated in SKILL.md, README, Reddit package |
