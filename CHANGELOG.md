# Changelog

All notable changes to ClinIQ are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-11-04

First tagged release of ClinIQ, a clinical trial site performance intelligence platform for mid-market CROs and biotech sponsors.

### Added

- **Portfolio Heatmap:** risk against enrolment, coded by quadrant.
- **Watchlist:** sites ranked by composite risk score, with alert flags.
- **Site Drill-Down:** enrolment curves, lag trend, deviation timeline and risk breakdown.
- **Deviation Log:** a filterable log with NLP category tags and colour-coded severity.
- **AI Assistant:** plain-English questions answered by Claude, grounded in trial KPIs.
- **Analytics:** enrolment velocity, funnel, lag and KPI snapshots.
- **Machine learning:** site risk model, deviation NLP classifier and dropout probability.
- **API:** FastAPI with JWT authentication, role-based access control, an audit log and OpenAPI docs.
- **Data foundation:** SQLAlchemy 2.0 models, Alembic migrations and a 12-month synthetic dataset seeder.
- **Deployment:** Dockerfile and a Render blueprint, with a live demo.
- **Tests:** 496 tests across data, analytics, API, dashboard and end-to-end security, run in CI.
- Designed with ICH E6(R3), MHRA risk-based monitoring, UK GDPR and EU CTR 536/2014 in mind.
- README banner and architecture document.

### Changed

- Licence switched to a proprietary licence.
- Generated files are no longer tracked in git.

### Fixed

- Restored missing dashboard data functions.
- Browser tests fixed so the full CI suite passes.

### Security

- Replaced `python-jose` with `PyJWT` for token handling.

[Unreleased]: https://github.com/Moghaddam-Labs/cliniq/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/Moghaddam-Labs/cliniq/releases/tag/v1.0.0
