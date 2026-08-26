# 1132 Fixer for Windows — consolidated lane manifest

**Scheduling position: SECONDARY.** VIP Hostbot is the highest-priority active
lane and this lane never outranks it. Global order: VIP Hostbot → **1132 Fixer
for Windows** → Hostbot → Hostbot Core → Request to Play Music → Request to
Play Music Core.

**Naming: the product remains `1132 Fixer`.** No rebrand has been performed or
proposed. The repository, organization, executable, installer, updater, release
feed, app ID, package identity, `UpgradeCode`, install path and signing identity
are unchanged. Functionality may broaden into general Windows profile isolation,
but it ships as 1132 Fixer.

Repository: <https://github.com/1132-Fixer/windows> ·
Audit date: 2026-08-26 · Audited base: `main` @ `725d027`

> Every new discovery is entered here **before** implementation. Duplicates are
> marked, never silently dropped, and the survivor is named.

---

## Required-check policy

Recorded durably in [`AGENTS.md`](../AGENTS.md) (and therefore `CLAUDE.md`,
which is a symlink to it). A pre-existing failure in any required check is
still a blocker; a clean-`main` reproduction proves a repository defect, it does
not grant an exemption.

---

## Lane inventory

| ID | Source | Work item | Area | Priority | Dependencies | Acceptance criteria | Proof required | Status | Issue/PR |
|---|---|---|---|---|---|---|---|---|---|
| L-01 | #185 | Explore redesign: hero, 4 categories, 8 destinations, one-screen fit | Explore UI | P0 | — | 828×630 with no scroll/clipping; all 8 visible; last row ≥14px above border | Layout assertions + captures at 5 viewports | **In review** | [#186](https://github.com/1132-Fixer/windows/pull/186) |
| L-02 | #185 | Ship the three supplied logos + managed hero export | Packaging/release | P0 | L-01 | All Explore icons inside `app.asar`, byte-identical, case-exact | `explore-package-smoke` exit 0 | **In review** | #186 |
| L-03 | audit | `isSafeUserSelectedPath` rejected every Windows path off-Windows | MSI/security | P0 | — | win32 parsing; absolute required; ADS/ext/control-char protections intact; original assertion not relaxed | `npm test` exit 0 from final commit | **In review** | #186 |
| L-04 | audit | Explore hero must use the managed brand export, not a derived copy | Packaging/release | P1 | L-01 | Featured icon is in `.brand-assets.tsv`; guard pins it | `brand-assets` check green | **In review** | #186 |
| L-05 | #180 | `data-explore` may only be interpolated from a catalog id | Explore UI | P1 | L-01 | Guard asserts every interpolation site | smoke assertion | **In review** | #186 (ported from #180) |
| L-06 | #179 | Reconcile CHANGELOG/docs against the UI that actually ships | Website/documentation | P1 | L-01, L-09 | No text describing an intermediate or abandoned design | diff review after survivors merge | **Blocked** on L-01/L-09 | [#179](https://github.com/1132-Fixer/windows/pull/179) |
| L-07 | #180 | Earlier Explore featured-card + Make It GIF work | Explore UI | — | — | unique value ported or explicitly superseded | closure comment with file-by-file mapping | **Done — closed as superseded** | [#180](https://github.com/1132-Fixer/windows/pull/180) |
| L-08 | #181 | `tools/repair-panel-capture.js` + `.audit/repair-panel/` 7-state harness | Accessibility/testing | P2 | L-09 | harness lands somewhere, or is proven redundant with `ui-state-capture.js` | branch readback (`.audit/` is 404 on #182) | **Blocked — decision needed** | [#181](https://github.com/1132-Fixer/windows/pull/181) |
| L-09 | #182 | Compact four-state Repair Panel + real cooperative cancellation | Repair Panel | P1 | — | idle/running/success/failure states; cancellation cancels the work, not just the UI; a11y verified | full suite + state captures | **Ready — approved, unmerged** | [#182](https://github.com/1132-Fixer/windows/pull/182) |
| L-10 | #183 | SignPath readiness: eligibility audit, security/privacy/provenance docs | SignPath readiness | P1 | L-11..L-16 | five docs exist and are honest; no application submitted | doc review + source inspection | **Backlog** | [#183](https://github.com/1132-Fixer/windows/issues/183) |
| L-11 | #183 | `docs/SECURITY-MODEL.md` — threat model, privilege boundary, failure behavior | Privilege separation | P1 | — | documents boundary, protected data, attacker capabilities | doc + source cross-check | **Backlog** | #183 |
| L-12 | #183 | `docs/PRIVACY-DATA-FLOW.md` — every outbound request inventoried | Privacy/networking | P1 | — | trigger, destination, fields, consent, retention, deletion, failure per request | source inventory | **Backlog** | #183 |
| L-13 | #183 | `docs/THIRD-PARTY-NOTICES.md` + release SBOM (SPDX or CycloneDX) | Licensing/SBOM | P1 | — | dependency licenses documented; SBOM generated per release | CI artifact | **Backlog** | #183 |
| L-14 | #183 | `docs/UNINSTALL-AND-REVERSAL.md` + visible Remove-setup flow | Setup/removal | P1 | L-15 | separately selectable removals; destructive deletion named and confirmed | post-removal residue proof | **Backlog** | #183 |
| L-15 | #154, audit | Eliminate hardcoded `user1/user1`; standard (non-Admin) profile; DPAPI/Credential Manager | Windows account security | **P0** | — | no predictable credential; profile not in Administrators; normal launch needs no UAC; no plaintext secret anywhere | tests + source inspection | **Backlog** | [#154](https://github.com/1132-Fixer/windows/issues/154) |
| L-16 | #154, audit | Safe legacy migration: detect, explain, preserve profile, re-credential, drop Admin | Migration | **P0** | L-15 | idempotent, recoverable, never silently resets; state survives | migration tests incl. interrupted run | **Backlog** | #154 |
| L-17 | #159 | Release trust chain: merge ladder + blocked signing/canary items | Packaging/release | P1 | L-10 | ladder documented; blocked items have named blockers | release readback | **Backlog** | [#159](https://github.com/1132-Fixer/windows/issues/159) |
| L-18 | #154 | Repository as an open-source product repo: product page, trust surface | Website/documentation | P2 | L-10 | README/site agree on version, requirements, independence, checksums, signing status | surface-by-surface diff | **Backlog** | #154 |
| L-19 | #142 | UI simplification + running-state redesign (7-state, Cancel, progress) | Repair Panel | P1 | L-09 | superseded-by check against #182's four-state model | written comparison | **Backlog — likely overlaps L-09** | [#142](https://github.com/1132-Fixer/windows/issues/142) |
| L-20 | directive | Generic application-profile capability (picker, discovery, templates) | Generic application profiles | P2 | L-15, L-16 | P0 capability list met; no Zoom-specific path outside an optional template | feature tests | **Backlog** | *needs issue* |
| L-21 | directive | Harden workflows: SHA-pinned actions, minimal permissions, signing separation | GitHub Actions/provenance | P1 | — | third-party actions pinned to full SHAs; no secrets to untrusted PR code | workflow diff + run readback | **Backlog** | *needs issue* |
| L-22 | audit | `TEMP`/suffixed profile contract in `profile-safety.js` and `ui-state.js` | Setup/removal | P2 | — | contract documented; `C:\Users\TEMP*` never deleted | existing smoke tests | **Carried — reconciled from closed #160** | see `profile-safety.js` |
| L-23 | directive | Website/release alignment across site, README, Releases, installer, About, updater | Website/documentation | P2 | L-10, L-17 | all surfaces agree; unsigned status stated honestly until signing is real | surface audit | **Backlog** | *needs issue* |
| L-25 | audit | `AGENTS.md` claimed design-system is **not** a submodule and told agents not to re-add it — while it IS one, pinned at `7f3ddaf`, and the `brand-assets` required check runs `design-system/scripts/brand-assets.sh` | Website/documentation | P1 | — | the instruction matches reality; canonical PNGs and the guard are NOT vendored into this repo's root | preflight exit codes from the repo root | **Fixed** in this branch | — |
| L-24 | directive | Test matrix: Win10/11 x64, ARM64, clean/upgrade/uninstall, Zoom present/absent, offline, non-admin | Accessibility/testing | P2 | L-15, L-16 | matrix executed on Windows | CI matrix run | **Blocked — needs a Windows host** | *needs issue* |

### Duplicates and supersession

| Item | Duplicate of / superseded by | Disposition |
|---|---|---|
| #180 | #186 (L-01) | Closed. Unique guard ported (L-05); layout and assets superseded by #185's spec. |
| #181 `index.html` half | #182 (L-09) | Superseded — same 560px, same centering, same no-window-scroll rule. |
| #181 capture harness | **not** covered by #182 | Open decision (L-08). |
| #142 | probably #182 (L-09) | Needs a written comparison before closing. |

---

## Verification status at this checkpoint

Run from `docs/explore-popup-redesign` @ `50584b4`:

| Command | Exit | Result |
|---|---|---|
| `npm test` | 0 | 883 assertions, 0 failures (was exit 1 on clean `main`) |
| `npx electron-builder --win dir --x64 --publish never` | 0 | `dist/win-unpacked` produced |
| `node tools/explore-package-smoke.js` | 0 | 8 icons byte-identical inside `app.asar`, case-exact |
| `node tools/explore-capture.js` | 0 | 5 viewports, all layout assertions |
| `node tools/explore-capture.js --root <extracted app.asar>` | 0 | packaged files render identically |
| CI on #186 | — | `Build & Test` · `Code Quality` · `Support Service` · `brand-assets` all green |

Dependabot open alerts: **0**. Code scanning: **no analysis configured** (gap —
folded into L-21).

## Known open gaps

- **L-08** — the #181 capture harness has no home yet. Decision needed.
- **L-15 / L-16** are the highest-severity items in this lane (predictable
  credential, Administrator membership) and are **not** started.
- **L-24** needs a real Windows host; the packaged `.exe` cannot be launched on
  the Linux build host, so running the shipped executable stays Windows-only
  verification.
- Code scanning is not configured for this repository.

## Next exact task when this lane resumes

Merge #186 once it has its required code-owner approval, then reconcile #179
(L-06) against the shipped UI. After that, L-15 (account security) is the
highest-value remaining item.
