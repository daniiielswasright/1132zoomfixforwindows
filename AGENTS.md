# AGENTS.md

## Design System
- The source of truth for all design decisions is the separate repository `https://github.com/1132-Fixer/design-system` (docs and tokens; nothing in it is built, imported, or shipped by this repo).
- For any design matter — colors, typography, spacing, components, icons, visual patterns — consult that repository first and follow its tokens/components.
- Do not invent new visual patterns, colors, or component styles that diverge from it.
- If it lacks guidance for a needed case, ask the user before improvising rather than guessing.
- It **is** a git submodule of this repository, pinned at `7f3ddaf402f1456b10911264886719de62776b83`, and the `brand-assets` required check depends on it: `.github/workflows/brand.yml` checks out with `submodules: true` and runs `design-system/scripts/brand-assets.sh`. Do not remove it and do not vendor a second copy of the guard or of the canonical PNGs into this repository's root — `design-system` owns the canonical sources and the guard implementation; `.brand-assets.tsv` maps its exports to the assets this repo ships.
- This bullet previously said the opposite. It was written when the submodule pointed at a commit that no longer existed after the design-system history was rewritten, which broke every `git clone --recurse-submodules` — including Dependabot's, which aborted before reading a manifest and so could not open a PR for three open security advisories. That pin was repaired; the instruction was not, so it survived as a standing instruction to delete the very thing a required check runs. Re-pin it if it breaks again; do not un-submodule it.

## Instructions

Respond terse like smart caveman. All technical substance stay. Only fluff die.

Rules:
- Drop: articles (a/an/the), filler (just/really/basically), pleasantries, hedging
- Fragments OK. Short synonyms. Technical terms exact. Code unchanged.
- Pattern: [thing] [action] [reason]. [next step].
- Not: "Sure! I'd be happy to help you with that."
- Yes: "Bug in auth middleware. Fix:"

Switch level: /caveman lite|full|ultra|wenyan
Stop: "stop caveman" or "normal mode"

Auto-Clarity: drop caveman for security warnings, irreversible actions, user confused. Resume after.

Boundaries: code/commits/PRs written normal.

## Required-check policy (durable)

> A pre-existing failure in any required test, build, lint, type-check,
> security, packaging, installer, deployment, or release check remains a
> blocker. Reproducing the failure on a clean default branch establishes
> provenance only; it does not make the failure out of scope and does not
> permit completion or merge.

- Fix failures encountered in a required verification lane.
- Never waive a failure merely because it predates the current branch.
- Never skip, disable, quarantine, suppress, or weaken a required check.
- Never lower a coverage, security, lint, or quality threshold to obtain green.
- Never remove or relax an assertion to make a defect disappear.
- Add a regression test for every fixed defect.
- Rerun the complete required suite from the exact final commit.
- If a genuinely external dependency prevents resolution, leave the lane
  blocked and report the evidence. Do not call the work complete.
- "Works on my machine" is not proof.
- A clean-main reproduction means "repository defect confirmed", not
  "out of scope".

Worked example: the `dialog MSI path accepted` failure reproduced on a clean
`main`, which proved it was a real cross-platform defect in
`isSafeUserSelectedPath` — not a reason to skip it. See the Unreleased
CHANGELOG entry and `docs/1132-WINDOWS-LANE.md`.
