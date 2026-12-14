# D15 Specification — Paper Lab Scorecard

Status is planned. Include this slice in the D15 requirements catalog, traceability, OpenSpec change, and acceptance plan before implementation.

## User outcome

A researcher can open a forward evaluation in Paper Lab and see how one frozen strategy version performed over time, how much execution assumptions cost, and how closely forward simulated fills matched a comparable replay. The same evidence is available in a governed report for later review.

## Authority and dependencies

- [D15 intent](intent.md) and [desktop traceability](../../product/desktop-traceability.md) govern reporting and export.
- [D9 specification](../d9/specification.md) and [D9 requirements](../../governance/requirements-catalog-d9.md), especially REQ-0402, REQ-0408, and REQ-0409 through REQ-0413, govern forward run identity, accounting, fills, valuation, and comparison evidence.
- [ADR-0034](../../decisions/ADR-0034-f3-paper-evaluation-boundary.md) governs paper evaluation. [ADR-0046](../../decisions/ADR-0046-desktop-application-architecture.md) assigns authoritative calculations to Python.

## Requirements

1. **Freeze the evaluation identity.** Each scorecard references a forward run, its immutable strategy version, the execution-assumption revision, and the evidence cutoff and source revisions used for the reported window. Opening a scorecard after a strategy edit still resolves the original version. Evaluating the edited version uses a distinct, explicitly started forward run and preserves the earlier scorecard and evidence. Existing runs with incomplete strategy lineage remain inspectable and show why a strategy-version scorecard is unavailable.
2. **Report results and sample size.** Show weekly and cumulative closed-trade counts, gross and net realized results, recorded execution costs, and maximum drawdown with the valuation basis, currency, time window, and data freshness disclosed. Source realized results from D8 accounting and fill details from D9 evidence. Explain which costs are incorporated into fill prices so they are counted once. Keep open-position valuation and closed-trade results distinguishable. Show unavailable metrics with reasons when their inputs are missing.
3. **Compare expected and forward simulated fills.** Use a retained, comparable replay to align expected fills with forward simulated fills by order identity or retained decision lineage, including the instrument and side. Expose matched and unmatched counts, quantity and price differences, and fee differences where supported. Report differences on comparable quantities and show unmatched quantities, including from partial fills. Disclose the replay source, window, assumptions, and matching method. When the replay or comparable inputs are unavailable, show the gap and its reason.
4. **Preserve reproducibility and policy.** The Paper Lab view and D15 report must render the same authoritative values for the same retained evidence snapshot. Reports include scope, assumptions, provenance, and limitations visible under the existing export policy. Inspecting and exporting the scorecard uses retained local evidence and grants no order or portfolio mutation authority. The output is descriptive simulation evidence with no automatic strategy promotion or order action.

## Acceptance criteria

- Run a deterministic offline fixture with completed simulated fills, fees, an open position, and at least one partial fill. Verify weekly and cumulative results, sample counts, and drawdown against the retained evidence, including that embedded execution costs are counted once.
- Link a replay containing matched and unmatched fills. Verify comparable fill differences, unmatched quantities, and provenance. Remove the comparable replay and verify the scorecard shows an unavailable comparison with a reason.
- Edit the source strategy, explicitly start a new evaluation, and restart the app. Verify both evaluations retain their own version and evidence, the original result is reproducible at the same cutoff, and legacy runs lacking version lineage remain inspectable.
- Export the same scorecard and verify that allowed metrics reconcile with the displayed snapshot, restricted evidence follows export policy, and the report identifies the results as simulated.

Research reference: [Algonik's forward demo scorecard](https://github.com/AlgonikHQ/algonik-bot-race/blob/main/scorecard.md).
