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
