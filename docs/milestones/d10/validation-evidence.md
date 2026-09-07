# D10 Validation Evidence — ML Data Platform, Feature Catalog, and Experiment UX

## Validation state

Implementation validation and supported-platform human acceptance are complete.

- PR: #91
- Exact implementation head: `8ef4bbc656afc7da4b45340309c7d3552747261f`
- Quality #1282: PASS
- Desktop Foundation #374: PASS
- Documentation evidence head: `327db578a62df614f8476d19daa6a6a3dc6ceed7`
- Quality #1283: PASS
- Desktop Foundation #375: PASS
- Supported-platform human acceptance: macOS ARM64 and Linux x86-64 — PASS

## Local automated evidence

- Ruff: PASS
- strict mypy: PASS across 289 source files
- Python suite: PASS — 588 passed, 1 environment-dependent `age` interoperability skip
- D10 and deterministic desktop acceptance tests: PASS
- frontend type check: PASS
- frontend tests: PASS — 52 passed
- frontend production build: PASS
- trusted-local extension conformance: PASS
- strict OpenSpec validation: PASS before final implementation-only source changes; the current CLI later attempted an unapproved external validation request and was not allowed to transmit repository specifications
- changed-file format and whitespace checks: PASS

The workspace did not provide Cargo or the pinned `age` interoperability fixture. Hosted validation supplied both: Rust formatting, unit tests, Clippy, and the complete Quality suite passed on the exact implementation head.

## Retained acceptance fixture

The deterministic acceptance builder now retains:

- paired 220-row AAPL and MSFT local datasets;
- the D5 comparison, D7 backtest/evaluation, and D6 project evidence from the existing acceptance foundation;
- a governed D10 ridge experiment with immutable dataset/feature/label lineage;
- chronological split, purge, embargo, training-only transform, mandatory baseline, model metrics, and output digest evidence;
- an ML experiment project pin and explicit no-promotion/no-recommendation/no-execution flags.

## Required human acceptance outcome

The changed-surface ML Lab path passed on macOS ARM64 and Linux x86-64:

- research-only, no-promotion, no-recommendation, and no-execution boundaries were understandable;
- feature transformations, lookbacks, point-in-time safety, and missing-data behavior were readable;
- experiment planning exposed governed dataset lineage, policies, split, purge/embargo, and resource bounds;
- completed chronological partitions and model-versus-baseline evidence were understandable without implying model approval or a recommendation;
- retained experiment identity, status, and digest remained visible after the required restart probe;
- keyboard, focus, increased text/zoom, narrow-width, contrast, and non-color status meaning were usable;
- the typed D6 ML experiment pin remained metadata-only and did not embed provider data.

No exploratory trigger or related finding was reported. Documentation-only closeout changes require fresh exact-head hosted checks but do not require repeating this accepted human path.
