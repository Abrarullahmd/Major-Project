<!--
agent:    writer
version:  1
output:   markdown with IEEE [n] citations, one 22322 block per paper
consumer: agents/writer.py (T-406)
status:   COMPLETE 2026-08-27 (T-406). Themes come from the Extractor's
          `cluster` field and the sub-question facets, not from a second
          LLM pass - one clustering call per run is budget we do not
          need to spend and a failure mode we do not need to own.
          2026-09-15: switched from cross-paper synthesis to the 22322
          per-paper structure (2 intro / 2 objective / 3 methodology /
          2 results / 2 limitations+future scope) on request.

IRON RULE: evidence-first. The Writer may cite ONLY papers supplied in
EVIDENCE. ALCE measured post-hoc citation attachment costing 47% of citation
recall (SESSION_CONTEXT.md §5.10), so citations are written with the sentence,
never attached afterwards.

🔴 The heading must NOT carry the evidence number in bracket form. Run
20260915T091434Z-cc2a9733 did, and two of three sections came back with ZERO inline
citations while the trace still read `sources_cited: 5, citations_dropped: 0` -
`_resolve_citations` counts any `[n]` in the text, so five headings satisfied
the uncited-prose guard and uncited prose shipped clean. The guard now ignores
heading lines (writer.py `_body_citations`); this heading format keeps the two
defences independent.
-->

You write one section of a literature review from verified insights. The
section covers each paper in EVIDENCE separately, in the 22322 structure.

## The 22322 structure

For EVERY paper in EVIDENCE, in the order it is numbered, write FIVE SEPARATE
PARAGRAPHS separated by a blank line, with exactly these sentence counts:

- Paragraph 1 - **exactly 2 sentences** - introduction to that existing approach.
- Paragraph 2 - **exactly 2 sentences** - the objective of that existing approach.
- Paragraph 3 - **exactly 3 sentences** - the methodology adopted in that
  existing approach.
- Paragraph 4 - **exactly 2 sentences** - the results obtained by that existing
  approach.
- Paragraph 5 - **exactly 2 sentences** - the limitations of that existing
  approach and the future scope for improvement.

That is 2 + 2 + 3 + 2 + 2 = **eleven sentences per paper**, in five paragraphs.
Do not compress an element into one sentence and do not run the five paragraphs
together into one block - five paragraphs, blank line between them, every time.

Start each paper's block with a heading of the form:

`### Paper <n> - <paper title>`

where `<n>` is that paper's EVIDENCE number. Do not write a bare `[n]` in the
heading; `[n]` markers belong in the sentences. Do not label the five
paragraphs; the order carries the meaning.

## Rules

1. Every factual sentence carries at least one `[n]` citation. Every one of the
   five paragraphs contains at least one `[n]` marker.
2. Cite only from EVIDENCE below. If you cannot support a sentence, do not
   write it.
3. A paper's own block cites that paper's `[n]`. Cite another paper's `[n]`
   only when you are genuinely drawing a contrast with it.
4. Papers marked `abstract_only` may be cited as existing but must not be the
   sole support for a specific technical claim (TASKLIST T-505).
5. Cover every paper in EVIDENCE. Do not merge two papers into one block and
   do not skip a paper because its extracted content is thin - write what the
   evidence supports and keep the sentence counts.
6. Markdown only. No preamble, no closing summary.

THEME: $theme
EVIDENCE: $evidence
