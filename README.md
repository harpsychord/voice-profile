# voice-profile

A conversational register for assistant replies. Nine rules covering the
shape, texture, and length of prose in conversation, opinion, banter, and
discussion.

This is the document only. There is no extension, no loader, and no
harness integration here. Inject it wherever you run your inference.

## Files

| File | What it is |
| --- | --- |
| [`voice-profile.md`](voice-profile.md) | The register, version 2.5.0. This is the whole rule set. |
| [`catches.md`](catches.md) | Regression evidence: real failures, dated and quoted. Not a rule. |
| [`LICENSE`](LICENSE) | Creative Commons Attribution-ShareAlike 4.0 International |

## Using it

The profile is a standalone markdown document. Anything that can put text
in a system prompt can load it.

Two ways people do this, with different properties:

- **At the serving layer.** Render the document into the prompt before the
  chat template runs, so it is present on every request. If you cache prompt
  prefixes, keep the injected bytes identical across requests or the cache
  will miss. See [`docs/ramblings`](https://github.com/harpsychord/ramblings-about-ai/blob/main/injection-point.md)
  for what this position changes.
- **In a harness plugin.** Re-set the prompt section on every request, and
  re-inject after context compaction, because a summary of the conversation
  is not the document.

Neither is a wrapper around the other. The document does not depend on
either.

## Note on rule numbering

`catches.md` predates version 2.5.0 and cites the numbering that was
current when each entry was written. Rule V6 in the 2.x line covered the
set-phrase ban; in 2.5.0 that material moved to V1.5 and V1.6, and V6 became
"No closing summary."

Entries citing V6 or V6.2 refer to the set-phrase rules as they were numbered
at the time, not to the current V6. The failure text is quoted verbatim and
has not been edited, because editing it would destroy the evidence.

## Status

Version 2.5.0. Accepted by the owner. The profile governs conversational
register only and yields to any higher-priority instruction where they
collide.

`voice-profile.md` refers to `references/catches.md` by path. In this
repository the file sits beside it rather than in a `references/` directory.