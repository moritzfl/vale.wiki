# Morphology Expansion Design for `existence` and `substitution`


The goal is to improve linguistic coverage through morphology without changing default rule behavior. Some performance trade-offs during setup for `spelling` are expected and accepted, but runtime performance should not degrade.

## High-level flow

At rule compile time:

1. Resolve dictionary settings and create a morphology-capable spell checker
2. Expand source patterns/tokens where safe
3. For substitution rules, build an inflection-aware source → replacement map
4. Compile the final regex

At run time:

1. Match text against the compiled regex
2. For substitution, compute the expected replacement for the observed inflected match
3. Emit alerts as usual

## Core design decisions

### 1) Morphology is explicit, never implicit

- `existence` and `substitution` only enable expansion when `morphology: true`
- Without that flag, rules keep exact behavior that is already there

### 2) Dictionary behavior is shared with spelling

Both checks reuse `makeSpeller(...)` from `spelling.go`

That means one dictionary-loading model for all checks.

### 3) Morphology checkers are cached and deduplicated

`loadMorphologyChecker(...)` uses:

- `sync.Map` for cache reuse.
- `singleflight` to prevent duplicate concurrent construction.

The cache key includes resolved dictionary paths, rule path, 
search paths, append/default flags, and dictionary names.

### 4) Expansion is conservative around regex

`expandForMorphology(...)` expands only when safe:

- Plain tokens expand directly.
- Literal alternations (for example `setting|option`) expand option-by-option.
- Full regex is not rewritten automatically.

For intentional regex expansion, authors can mark a named group with prefix `morph_`, for example `(?<morph_term>setting|option)`.

This avoids accidental semantic changes in complex regex while still giving an explicit escape hatch for targeted morphology expansion.

### 5) Phrase handling preserves separators and template semantics

Multi-word/punctuation-aware expansion uses `splitForMorphology(...)`, which:

- Splits words using the configured `WordTemplate`.
- Preserves original separators (`space`, punctuation, etc.).
- Avoids unsafe fallback splitting when tokenization is uncertain.

### 6) Substitution replacement inflection uses lineage-aware mapping

For each source/replacement pair, `buildMorphologyReplacement(...)` builds per-part
maps:

- Prefer exact affix lineage matches (`Lineage`).
- Fall back to normalized lineage identity (`LineageKey`) when unambiguous.
- Fall back to the base replacement part if no safe inflected mapping exists.

This preserves grammatical agreement (for example `optimized` ⇾ `streamlined`) without guessing when derivations are ambiguous.

## Tradeoffs and boundaries

- Complex regex is intentionally not auto-expanded unless explicitly marked.
- If source/replacement phrase segmentation cannot be aligned safely, substitution
  falls back to non-inflected replacement parts.
- Ambiguous lineage-key mappings are rejected to avoid wrong suggestions.

# Performance

This is where I'd appreciate some more insight from others that are more experienced in performance testing Go. I did a couple of superficial tests. I am guessing, a more structured approach from someone more experienced in performance measurement for go would be beneficial but for now, here it is:

- Spellchecking **runtime is essentially unchanged** for English, but it depends on the actual dictionary (more morphology is more expensive, German is roughly 15%-20% slower, and it was far more expensive than English before aswell)
- Setup cost for Spellchecking needs to be checked. I would argue that it must be higher and consumes more RAM, even if I optimized spellchecking so that it does not process all morphology features that are needed for substitution
- Plain substitutions show no meaningful regression in performance (this is as expected)
- morphology-enabled substitutions are significantly slower to set up (this is expected)
- Overall tradeoff: higher setup time and memory for added morphology support, without significantly impacting performance of other areas in runtime performance after setup.