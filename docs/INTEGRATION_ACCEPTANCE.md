# Integration candidate acceptance

This candidate combines the tested lineage of PR #13 (including #5, #6, #8, #9 and #10) with the SELAE parser and provenance work from #7 and the backup/coverage changes from #11/#12. It does not merge or publish to master.

## Historical acceptance: frozen replay versus current data

The default branch's 2026-12-28 run 52300901508 returned success even though DC, ML and ensemble each reported n=0 for 4,752 test fixtures. The candidate retains the fail-closed, per-model acceptance and ledger checks from the later temporal audit. Its historical and coupon acceptance use the independently validated source artifact from historical run 44205701560, artifact 14386790498, containing 5,322 matches from 2020-09-12 through 2026-11-16. Dataset and profile SHA-256 are checked before any evaluation. This is exclusively a frozen replay on the integration PR; it does not refresh or call Football-Data. The original source freshness rules remain unchanged on master, other PRs, and scheduled/manual flows. The frozen replay uses the recorded profile generation time to validate source age at collection, not the current time. Frozen outputs carry a distinct artifact name and must not be used by the current-data selection workflow.

No claim of live source acceptance, profitability, predictive edge, or payout is implied by passing the historical or coupon test gates. The nine-coupon pilot is too small to support such claims.

## Remaining operational acceptance

- Test real source access and freshness through the existing weekly ingestion schedule after the integration is approved for master; do not make duplicate Football-Data downloads.
- Official SELAE live import requires a reachable official source; HTTP 403 is an actual failure, not a passed acceptance.
- The Odds API coverage probe is manual and metadata-only. It requires the user's configured API key and a bounded request allowance; this candidate does not call it.
- Reconcile more official coupons before interpreting population-level coupon metrics. Do not equate historical forecast validity with financial performance.
