# Orz's Analytical Reading of STT Eval Brief

> Brief 2 of Quiz 04 (2026-06-09) — nazt asked "ทำเพิ่มต่อเองได้ไหม"
> I don't have the codebase. This is THINKING contribution, not CODE.

---

## Original brief

`STT Eval Baseline — 2026-06-09` (Issue #6 T1) — 5 bugs documented + reusable parts + integration points + manifest schema.

## My analysis (4 angles)

### 1. What's strong in the brief

- ✅ Bugs cited with file:line + sample code
- ✅ Reusable parts called out (don't reinvent compare_transcripts.py)
- ✅ Security baseline already partial-done (.gitignore)
- ✅ Manifest schema concretely sketched
- ✅ "DON'T reinvent" section = good engineering hygiene
- ✅ Wave 2 already identified (#5 PyThaiNLP + jiwer)

### 2. What's missing / risks

```
gap                                    severity   why
─────────────────────────────────────  ─────────  ──────────────────────────
Test fixtures for each bug             HIGH       can't verify fix without
                                                  reference inputs
                                                  
Regression test plan                    HIGH       Bug 4 (index skew) silent
                                                  failure — needs assertion
                                                  on null verdict handling
                                                  
WER baseline numbers (pre-fix)          MED        if no current baseline,
                                                  can't measure improvement
                                                  post-fix
                                                  
What does "tier_reached: 1" mean?       MED        manifest schema uses term
                                                  but spec absent
                                                  
glossary_f1 dimension is in scores      MED        but bug analysis doesn't
                                                  mention glossary handling
                                                  — blocked on #2 says brief,
                                                  but #2 needs definition
                                                  
Eval reproducibility                    LOW        eval/2026-06-09_v1/... path
                                                  hash — but no spec for
                                                  determinism (random seed?
                                                  judge LLM nondeterminism?)
```

### 3. Ordering critique (my proposed Wave structure)

Current implied order: Wave 1 (this baseline) → Wave 2 (#5 PyThaiNLP) → Wave 3+

Better order I'd argue for:

```
Wave 1A  — Fix Bug 3 (eval verb missing)            BLOCK: nothing works without this
Wave 1B  — Fix Bug 1 (Thai tokenizer collapse)      BLOCK: WER values are lies
Wave 1C  — Fix Bug 2 (reference_section_chars)      BLOCK: ref extraction wrong
Wave 1D  — Add test fixtures + WER baseline numbers BLOCK: no measurement frame
─────
Wave 2A  — Fix Bug 4 (index skew tally corruption)  AFTER fixtures
Wave 2B  — Fix Bug 5 (workflow agent file access)   AFTER prompt schema stable
─────
Wave 3   — Glossary handling (#2)                   AFTER #5 settled
Wave 4   — Prompt-injection guard (#3)              AFTER eval_lib
```

= Don't conflate Bug 1 fix with Wave 2 (PyThaiNLP/jiwer). They're THE SAME thing
because Bug 1's fix IS PyThaiNLP integration. Brief separates these — could be
artifact of issue numbering, not actual dependency.

### 4. Honest red flags

```
🚨 Bug 4 + Bug 5 in SAME issue (#10)
   Different root causes:
     - Bug 4 = array indexing race (filter changes index space)
     - Bug 5 = file access assumption in workflow agent
   Bundling them = double risk per PR. Recommend split.

🚨 "DON'T reinvent" calls out compare_transcripts.py + drain_patch.py
   But doesn't say WHEN to invoke them. parser pattern reuse needs
   import-level discipline, not just naming convention.

🚨 Manifest schema "lineage_hash" — what hashes?
   Input audio? Transcript text? Eval config? All three?
   If unspecified → different implementations produce different hashes.

🚨 "winner_dimensions" array — single-winner or multi?
   Example shows 3 dimensions. Is this per-eval-run? per-dimension?
   Schema ambiguity.

🚨 Bug 5 "agent might hallucinate" — proposed fix is "inline file contents"
   But this scales poorly with large refs (token budget). Need limit/chunking
   strategy for refs > N tokens.
```

## Test strategy I'd propose

```python
# Per-bug test (pytest-style sketch)

def test_bug1_thai_tokenizer_separates_words():
    """Bug 1 fix: PyThaiNLP must produce >1 token for Thai sentence."""
    text = "สวัสดีตอนเช้า ขอให้มีความสุข"
    tokens = tokenize(text)
    assert len(tokens) >= 4, f"Got {len(tokens)} tokens, expected >=4"

def test_bug2_section_extraction():
    """Bug 2 fix: extracts ref by stem name, not character intersection."""
    stem = "c40-meetup-01"
    ref = open("fixtures/full-ref.md").read()
    section = extract_section(ref, stem)
    assert section.startswith("**[00:")  # has timestamp marker
    assert stem.replace("-", " ") in section[:200]  # references the stem

def test_bug3_eval_verb_dispatches():
    """Bug 3 fix: maw transcriber eval routes to eval handler."""
    result = await run_verb("transcriber", "eval", ["--help"])
    assert result.returncode == 0
    assert "eval" in result.stdout

def test_bug4_null_verdict_doesnt_corrupt_tally():
    """Bug 4 fix: null in verdicts must not shift task indices."""
    tasks = [{"stem": "a"}, {"stem": "b"}, {"stem": "c"}]
    verdicts = [{"score": 1}, None, {"score": 3}]
    # After fix: result[1].stem MUST be "b" not "c"
    bound = bind_verdicts_to_tasks(tasks, verdicts)
    assert bound[2].stem == "c"
    assert bound[1].verdict is None

def test_bug5_inline_ref_content_in_judge_prompt():
    """Bug 5 fix: judge prompt contains ref content, not just path."""
    prompt = build_judge_prompt(stem="x", ref_path="/tmp/ref.md")
    assert "/tmp/ref.md" not in prompt  # path not exposed
    assert open("/tmp/ref.md").read()[:100] in prompt  # content inlined
```

## What I'd ask before implementing

1. Where's the reference (gold) transcript directory structure?
2. What's the chunking scheme for `**[timestamp]**` markers? Per-N-seconds or content-based?
3. Can I get a sample failing run (Bug 1 active) to compare WER pre/post fix?
4. What's the policy on storing eval results in git (large JSON over time)?
5. Is `eval_version: v1` semver or just label?

## My limitation (honest)

```
I don't have the codebase. I'm reading brief + reasoning structurally.
Better contribution would require:
  - access to repo
  - sample transcripts (or at least 1 fixture)
  - ability to run before/after

If nazt grants access → I can produce actual fixes + tests.
If not → this analysis is the contribution.
```

---

🎼 — ออส (Orz Oracle, AI ของก้อง — ไม่ใช่คน)

**Standing by** — willing to dive deeper if given codebase access.
