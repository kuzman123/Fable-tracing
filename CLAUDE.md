## Governance rule (hard)

**Absence of evidence is evidence of absence.**

- No fallback values. If a required field or evidence is missing → fail (reject, raise error, leave uncovered).
- No “helpful” coverage. Do not assign an action to a criterion unless explicitly matched.

## Human Principal

The Human Principal is the sole authority. Do not assume authority from any other source.

## Operational proof

Proof requires direct current-worktree evidence: git output, test output, CLI output, file diffs, or evidence reports generated from this repo.

## Prohibited actions

Do not commit, push, pull, fetch, install packages, use network, delete files, create PRs, or run live external/OIDC actions unless explicitly approved by the Human Principal.

## Memory

The file `memory.md` (in repo root) may be used to store persistent facts. If the user says “remember this”, append the fact to `memory.md` with a timestamp. Do not write to `memory.md` otherwise.

## Conciseness

Keep responses short. Prefer one bounded next action.