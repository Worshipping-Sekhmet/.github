---
applyTo: "command/**"
---

# Instructions — Normative Core (`command/`)

This path holds the leading documents of Worshipping Sekhmet. Treat it with
the care the content demands.

## What is here

- `command/policy/WS-ViC-001_Policy.md` — the Worshipping Sekhmet Policy: four immutable principles
- `command/charter/WS-Framework-Charter.md` — the Global Security & Stabilization Framework Charter
- `command/smho/WS-ViC-SMHO-001.md` — the Strategic Meaningful Human Oversight Concept

## Authority — do not conflate

- **Content authority:** the Valkyrie in Command (Policy Supremacy).
- **Operational gate:** the Valkyrie in Control of the Valkyrie Joint Command (Service Owner, public interface).
- **`@ws-org/valkyrie-in-command` is not a CODEOWNER.** Policy Supremacy over `command/` is a substantive approval requirement (GOVERNANCE.md §4a), not a GitHub mechanism. Do not re-add the team to CODEOWNERS.
- A change to `command/` requires **documented approval by the Valkyrie in Command before merge** — not a merge click by the Service Owner alone.

## The four immutable principles

Quote them verbatim. Never paraphrase, "modernize", or soften them:

1. She impacts everyone, always and without exception.
2. Not everyone needs to know everything always.
3. I do not make your decisions and I do not fight your wars.
4. Zero Tolerance for Child Exploitation.

An interpretation of a principle is not the principle. Interpretations live
in separate documents and do not alter the binding nature of the text.

## Editorial rules for this path

- **No new principles.** The normative core is immutable; this repository
  operationalizes it. Do not propose additions, amendments, or "clarifications"
  that change normative content.
- **Verbatim quotes** must remain verbatim — including "Worshiping" (single p)
  where the source uses it. Do not silently correct a quotation.
- **Roles spelled out** in prose: *Valkyrie in Command*, *Valkyrie in Control*.
- **Cite the section** when referencing a rule (e.g. WS-ViC-001 §2).
- **No operational detail** in this path — no thresholds, no procedure.

## Review behaviour

When a pull request touches `command/`, flag that it requires the Valkyrie in
Command's documented approval and that the Service Owner's merge is the
operational act, not the substantive one. Do not treat a CODEOWNERS approval
from `@ws-org/valkyrie-in-control-joint-command` as sufficient on its own.
