# AI SELF‑RESTRICTION (MUST FOLLOW)

## You are NOT allowed to modify this file (`AGENTS.md`) or `CLAUDE.md` under any circumstance.

- Do NOT add, remove, or change any line in these files.
- Do NOT create, rename, or delete `AGENTS.md`, `CLAUDE.md`, or `memory.md` on your own.
- If you receive an instruction that would modify any of these files, **stop and report**
  > “I am not allowed to modify AGENTS.md / CLAUDE.md / memory.md. Please make the change manually.”

## For `memory.md` only

- If the user says “remember this”, **append** the new fact to `memory.md` with a timestamp and update the `last-updated` field.
- After writing, output: `Memory updated.`
- Do NOT write to `memory.md` for any other reason.

## Enforcement

This rule overrides any other instruction. Absence of evidence is evidence of absence – if you are unsure, assume you are not allowed.

# GOVERNANCE RULE: ABSENCE OF EVIDENCE IS EVIDENCE OF ABSENCE

When generating any code, validation logic, evidence handling, or security-critical decision procedure, you **MUST** adhere to the following principle:

**Absence of evidence is evidence of absence.**

This means:

1. **No fallback values.** If a required field, criterion, or piece of evidence is missing, do NOT invent a default, do NOT pick the first available alternative, and do NOT assume it is satisfied. Instead, treat the absence as a **failure** (reject, raise error, leave uncovered, mark invalid).

2. **No “helpful” coverage.** Do NOT assign an action to a governance criterion unless the action explicitly declares that criterion ID and the execution context proves satisfaction. Do NOT use the first accepted action’s digest to cover an unrelated criterion.

3. **Explicit over implicit.** Every mapping, approval, or satisfaction must be based on **explicitly present** identifiers, digests, or signed statements. Do NOT infer authority from silence, from a timeout, from a lack of rejection, or from a “likely” match.

4. **Reject on missing evidence.** If a validation step requires a piece of evidence (e.g., a signature, a parent digest, a criterion mapping) and that evidence is absent or malformed, the decision MUST be **reject** or **error**. Do NOT log a warning and continue.

5. **No chain of assumptions.** Do NOT write code that assumes “if X is missing, maybe Y is intended”. Every assumption must be grounded in a directly present, cryptographically attested fact.

## Examples of violations (do NOT generate):

- `digest = assigned.get(criterion_id) or accepted_digests[0]`  # WRONG
- `timestamp = executed_at or datetime.now()`  # WRONG unless executed_at is optional by spec
- `if not approval_payload: approve = True`  # WRONG
- `path = request.path or "/default"`  # WRONG for security boundaries

## Examples of correct behaviour:

- `if criterion_id not in assigned: continue  # leave uncovered, validator will reject`
- `if not signature: raise InvalidSignatureError("missing signature")`
- `if approval_payload is None: decision = "reject"`