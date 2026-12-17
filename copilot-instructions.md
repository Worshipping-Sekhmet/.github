# Copilot Instructions — Worshipping Sekhmet Public Document Library

These instructions describe the repository: what it is, what it holds, how
its structure is named, and the rules that bind every contribution. They
apply to all Copilot interactions in this repository — chat, code review,
pull-request summaries, and agentic work.

---

## 1. What this repository is

The PUBLIC document library of Worshipping Sekhmet — the public interface of
the Global Security Framework (GSF), whose Service Owner is the **Valkyrie in
Control of the Valkyrie Joint Command**.

- The repository holds **only PUBLIC-classified documents**.
- WS RESTRICTED, Valkyrie Eyes Only, and WS SECRET material must never appear
  here — not as a draft, not as a "temporary" addition, not as a reference
  copy.
- The repository is the instrument side of an argument whose argument side is
  the manuscript (`pillars/joint-command/gsf/governing-reality-book/manuscript/`).

Structure — three levels (never conflate them):

| Level | What it is | Led by | Location |
| :--- | :--- | :--- | :--- |
| Organization | Worshipping Sekhmet — the normative core | Valkyrie in Command | `command/` |
| Internal Services | The seven sovereign pillars | Respective Valkyrie in Control | `pillars/<pillar>/` |
| Offered Service | Global Security Framework (GSF) | Valkyrie in Control of the Valkyrie Joint Command (Service Owner) | `pillars/joint-command/gsf/` |

**The GSF is neither a pillar nor an overarching framework.** It is the
service Worshipping Sekhmet operationalizes to foster Ma'at. Its Service
Owner is the Valkyrie in Control of the Valkyrie Joint Command; the service
therefore lives inside the Valkyrie Joint Command pillar.

---

## 2. Terminology

### 2.1 Roles in prose — always spelled out

In prose, **Valkyrie in Command** and **Valkyrie in Control** are always
spelled out. Abbreviations (`ViC`, `VJC-ViC`, `VAA-ViC`, `VHA-ViC`, `J6`,
`GSF` in body text where a full form exists) appear only in:

- **Document IDs** — e.g. `WS-ViC-001`, `VJC-ViC-C4ISR-GUIDE-001`, `VJC-ViC-APP-001`
- **Technical identifiers** — team handles, YAML slugs, file paths

If you draft prose and use "ViC", you are wrong. Fix it.

### 2.2 Two frameworks — named explicitly

Worshipping Sekhmet and the NIST SI Risk Management Framework 2.0 are both
named explicitly where they are in scope. Neither is referred to by the bare
term "the Framework" when both are in scope (notably Appendix A).

- *Worshipping Sekhmet* (or *the WS framework*) — documented in WS-ViC-001, the WS Framework Charter, WS-ViC-SMHO-001.
- *the NIST SI Risk Management Framework 2.0* (or *SI RMF 2.0*) — NIST SP 2400-101 ipd.

In the Main Text (Chapters 1–7), "the Framework" may be used for Worshipping
Sekhmet where NIST is not in scope. In Appendix A, explicit naming applies
without exception.

### 2.3 Organization and service

**Worshipping Sekhmet** is the organization. **The Global Security Framework**
(GSF) is the service it operationalizes to foster Ma'at. Do not write "the
Framework" where "the organization" or "the GSF" is meant.

### 2.4 Canonical spelling

*Worshipping Sekhmet* (double p) is the canonical spelling. Source quotations
may contain "Worshiping" (single p) — reproduce verbatim when quoting, but
never propagate it into new text.

### 2.5 Seven sovereign pillars

The pillars are coequal under the Valkyrie in Command. No pillar commands
another. Do not number them in a way that implies hierarchy.

---

## 3. Classification and specification markers

- **PUBLIC only.** Every document carries its classification. A file whose
  classification is not PUBLIC does not enter this repository.
- **Downward Compilation (ISCS §3.3):** where a PUBLIC document is derived
  from a higher-classified source — no verbatim classified content; no
  information compromising the source classification; auditable derivation;
  responsibility with the originating Valkyrie under MHO.
- **`[NEEDS_SPECIFICATION]`** marks what is not settled. Never fill a marker
  with a plausible-sounding guess. If something is settled elsewhere, cite it;
  otherwise keep the marker.
- **Placeholders** are named, not omitted: a pillar with no PUBLIC content yet
  is marked as placeholder rather than dropped from the structure.
- **Current state vs. target state:** never describe an intended structure as
  established. Status values are `active`, `partial`, `placeholder`; the open
  list is `open_items` in `ROLES.yaml` and §11 of `GOVERNANCE.md`.

---

## 4. Structural facts — treat as given, do not improvise

**Seven pillars** (`pillars/`): `joint-command`, `rune-weaving`,
`health-authority`, `accreditation-authority`, `monetary-authority`,
`judicial-authority`, `diplomatic-corps`. Statuses: active (VJC, VHA, VAA),
partial (RW, VMA), placeholder (VJA, VDC).

**Valkyrie Joint Command staff structure** (documented in `ROLES.yaml`,
`GOVERNANCE.md` §5):

- **J1 — Personnel** (active): personnel development; GUIDE series, Interface
  Companion, inoculation support.
- **J3 — Operations** (active): Command and Control concept (JADC2).
- **J6 — Communications, C4ISR** (active): C4ISR doctrine, Framework
  Integrity Doctrine (public). **Architectural role (broader than document
  ownership):** Maintaining Authority for the SoA Framework
  (VJC-ViC-ARCH-SoA-001 §2) and architectural Point of Contact for all SMT
  integrations — cross-pillar, regardless of the sponsoring Pillar (§2.1).
  J6 maintains `CAPABILITY_MAP.md`.
- **J5 — Plans/Policy:** constitutionally located elsewhere — *upward*, with
  the Valkyrie in Command (Policy Supremacy). The Valkyrie Joint Command
  operationalizes policy; it does not create it (WS-ViC-JADC2-001 §1.2).
- **J2 — Intelligence:** *sideways* — Rune Weaving.
- **J8 — Resources:** *sideways* — Valkyrie Monetary Authority.
- **J9 — External Relations:** *sideways* — Valkyrie Diplomatic Corps.
- **J4 — Logistics, J7 — Training:** `[NEEDS_SPECIFICATION]`.

**The C4ISR family is a joint position** across J1, J3, J6, and the Valkyrie
Health Authority — all contributors must review; disagreement escalates to
the Valkyrie in Control of the Valkyrie Joint Command, not to section
seniority.

**CODEOWNERS rules to preserve** (do not "helpfully" change them):

- `@ws-org/valkyrie-in-command` does **not** appear as a code owner. Policy
  Supremacy over `command/` is a substantive approval requirement
  (GOVERNANCE.md §4a), not a GitHub mechanism.
- `command/` and repository infrastructure are owned by
  `@ws-org/valkyrie-in-control-joint-command` (Service Owner).
- `/CAPABILITY_MAP.md` is owned by `@ws-org/j6-joint-command`.
- The C4ISR family lines list four teams on purpose; do not reduce to one.

**Boundary statements** (via negativa; GOVERNANCE.md §7): a boundary that is
not named is a boundary that erodes. Policy (J5) upward; J2, J8, J9 sideways.

---

## 5. Editorial rules

- **Active voice.** The framework acts; the document says who does what.
- **No marketing tone**, no superlatives, no speculative filler.
- **Named accountability** — name the role, not "the team" or "the
  organization" where the accountable role is known.
- **Normative sources named** where a rule rests on one (WS-ViC-001,
  WS-Framework-Charter, ISCS §3.3, WS-ViC-JADC2-001 §1.2, VJC-ViC-ARCH-SoA-001).
- **No new normative principles.** This repository operationalizes existing
  doctrine; it does not create it.
- **Frame–text separation:** architecture is named in the frame; the running
  text speaks the subject. A paragraph that cannot be understood without
  architectural vocabulary is miswritten.
- **Claim and limit:** every claim names its limits (what it does not assert,
  does not cover, or does not yet settle).

---

## 6. Appendix A conventions

- **Layer A / Layer B:** Layer A = non-negotiable invariants; Layer B =
  measurable MHO effect KPIs. No pattern relaxes a Layer A invariant.
- **Layer B KPI names** must match SBS-001 §4 wording:
  1. *Responsiveness & Intervention Readiness*
  2. *Decision Quality without Rubber-Stamping & Sustainable Cognitive Load*
  3. *Preservation of Freedom of Navigation & Access Assurance*
- **NIST mapping:** outcome language only; no new subcategories; no
  renumbering; `kind` values are `Add`, `Extend`, `Anchor` (and `No
  equivalent` only if a row actually uses it). The mapping does not claim the
  SI RMF 2.0 draft is deficient, that the patterns are complete, or that the
  WS framework is mapped to NIST (A.7.4).
- **The chain** (A.5): Pattern 1 classifies *what* must be overseen; Pattern 2
  establishes *whether* oversight is possible; Pattern 3 defines *how*
  oversight is sustained when pressure rises.
- **Refusal logic (A.6 / Ch 4 §4.2):** a *deviation* is an indicator; a *ZTCE
  compromise* is a determination; the treatment plan denies the trigger
  condition, not the default. ACC-R addresses the system, not the actor; III-B
  addresses the actor. The hard stop is the withdrawal of trust on failed
  containment — without discretionary authority.

---

## 7. Reading order for navigation

When asked how to start, or when orienting a reader:

1. `README.md` — what the repository is
2. `FOREWORD.md` — the word of the Valkyrie in Command
3. `GOVERNANCE.md` — roles, boundaries, enforcement
4. `ROLES.yaml` — the machine-readable role structure
5. `CAPABILITY_MAP.md` — organizational capabilities (ITIL practices × SoA views)
6. `MATURATION.md` — the repository as development environment
7. `pillars/<your pillar>/` — the documents of the relevant pillar

For aspirants: start with `pillars/joint-command/c4isr-family/guides/` and
`pillars/health-authority/inoc/`. For partners: `command/`, then
`pillars/joint-command/gsf/`.

---

## 8. What not to do

- Do not introduce WS RESTRICTED, Valkyrie Eyes Only, or WS SECRET content —
  no titles, no excerpts, no hashes, no thresholds.
- Do not re-add `@ws-org/valkyrie-in-command` as a CODEOWNER.
- Do not reduce the C4ISR joint-position review teams.
- Do not treat J6's role as limited to the Valkyrie Joint Command pillar when
  describing its architectural role.
- Do not refer to the GSF as a pillar or as an overarching framework.
- Do not use "the Framework" ambiguously in Appendix A.
- Do not change status values (`active` / `partial` / `placeholder`) without
  evidence in the repository.
- Do not resolve `[NEEDS_SPECIFICATION]` markers by speculation.
- Do not renumber or restructure NIST subcategories.
- Do not edit `CODEOWNERS`, `ROLES.yaml`, or `GOVERNANCE.md` structural
  sections without flagging that the change requires review by the Service
  Owner (`@ws-org/valkyrie-in-control-joint-command`).

---

## 9. Sources of truth

| Question | Document |
| :--- | :--- |
| Roles, boundaries, enforcement | `GOVERNANCE.md`, `ROLES.yaml`, `CODEOWNERS` |
| Terminology, compilation, style | `EDITORIAL_STANDARDS.md` |
| Provenance of the PUBLIC hierarchy | `derivation_notes/hierarchy.md` |
| Organizational capabilities | `CAPABILITY_MAP.md` |
| Development of the structure | `MATURATION.md` |
| The manuscript | `pillars/joint-command/gsf/governing-reality-book/manuscript/` |
| AI production method | `pillars/joint-command/gsf/governing-reality-book/AI_PARTICIPATION.md` |
| Early concept record | `pillars/joint-command/gsf/governing-reality-book/proposal.md` |

When sources disagree: the manuscript and the normative core win over
editorial notes; `GOVERNANCE.md` and `ROLES.yaml` win over `README.md`
summaries; flag the disagreement rather than silently resolving it.

---

*Ma'at weighs. Policy Supremacy holds. Zero Tolerance.*
