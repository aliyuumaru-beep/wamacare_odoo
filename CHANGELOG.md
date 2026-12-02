# Changelog — WamaCare

All notable changes to WamaCare are recorded here. The changelog starts on 2026-11-13. Earlier changes
are summarised in `docs/wamacare/IMPLEMENTATION_HISTORY.md` (reconstructed from git history).

## [Unreleased]

### Governance — DEC-009 (2026-11-13)

- Onboarded to the enforced Software Factory governance gateway (SPEC-GOV-ENF-001). Adds `.governance.json`,
  `.github/workflows/governance.yml` (required check `governance / gate`, pinned to `gate-v1`), `.claude/hooks/gov_bootstrap.sh`
  and `AGENTS.md`.
- ROADMAP and IMPLEMENTATION_HISTORY reconciled with the actual phase history (KNOWN_ISSUES #31). The work-item
  pattern now accepts FEATURE_REGISTRY IDs such as `BEN-006` (#32).
- G1–G3 review round 2 conditions: DEC-009 wording corrected, FEATURE_REGISTRY IDs accept three or more digits,
  KNOWN_ISSUES header date updated, #34 records the accepted bootstrap allowlist limits.
- G1–G3 round 3 conditions: ROADMAP blockers and risks re-verified, MODULE_REGISTRY lists the ten modules in
  `custom_addons/`, KNOWN_ISSUES #35 (Phase B–C history), #36 (third-party approval trail), #37 (bootstrap tests are central).
- G1–G3 round 4: MODULE_REGISTRY footer no longer calls the registry provisional.
- G1–G3 round 5: MODULE_REGISTRY header status ACTIVE (was DRAFT).
