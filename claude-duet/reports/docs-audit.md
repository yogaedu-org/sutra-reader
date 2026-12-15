# Documentation audit: yogaedu-org/sutra-reader

> TL;DR Gap map of this repo's documentation, checked against its code, config and history on 2026-12-15. Proposals only: nothing in the docs was changed. Tracked in kaanchan/mooladhara epic #1284.

- Default branch at audit: `main`, last commit 2026-09-16; 14 tracked files, 1 operational docs (README, CLAUDE.md/AGENTS.md, docs/, specs, setup guides; content such as chapters and transcripts excluded).
- Sources: a mechanical pass (`docaudit.py`, 0.0 s for this repo) over every operational doc, plus, where present below, a judgment pass by a Claude reviewer who read the main docs and checked claims against code. Mechanical leads are leads, not verdicts: in the repos reviewed by hand, roughly half of the path and push leads were false alarms (relative paths, other repos, runtime files).
- Full machine-readable findings: `claude-duet/reports/docs-audit-findings.json` on this branch.

## Judgment pass

Not run for this repo (dormant, tiny or content-only); only the mechanical pass below applies.

## KA rule 1: pushing is mandatory (old "never push" rule retired)

No push-rule wording found in this repo's docs or PM files.

## Mechanical findings

| Kind | Count |
|---|---|
| No CLAUDE.md or AGENTS.md | 1 |
| Tests exist but none report run time (KA standard) | 1 |

### No CLAUDE.md or AGENTS.md

- (repo) `No CLAUDE.md or AGENTS.md at the root`: agents working here get no repo rules

### Tests exist but none report run time (KA standard)

- `tests/test_santosha_reader.py:0` `1 test files, no sign any of them report run time`: KA standard: every long-running test, harness or suite reports how long it took (guess)

## Proposed next steps (for KA to accept or decline)

1. Make the test runner print its total run time (e.g. pytest --durations=0 plus a wall-clock line).

The common docs standard and the cross-repo summary are on kaanchan/mooladhara, branch `claude-duet/inbox`, folder `claude-duet/proposals/` (see the epic).
