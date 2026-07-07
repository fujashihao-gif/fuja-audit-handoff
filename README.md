# FUJA Batch 1 Rework Audit Handoff

This temporary repository contains split evidence packages for Claude/auditor review.

## How to review

1. Start with `fuja-batch1-rework-20260707/split-manifest.json`.
2. Verify `coveragePass: true`.
3. Use `fuja-batch1-rework-20260707/upload-order.txt` for upload/read order.
4. Use `fuja-batch1-rework-20260707/split-sha256.txt` to verify each zip.

## Package note

These packages are the 5MB-strict split version. PNG screenshots were losslessly optimized before splitting so that each zip stays below 5MB. Visual pixels are unchanged; the original full package remains on the local workstation.

Core logical contents:
- index reports and Git evidence
- static v5.2
- hardened regression data/screenshots/diffs
- diagnostics
- selected-state evidence
- H5 series evidence

## Security note

The package scan reports BOM=0, sensitive=0, mojibake=0 in the included evidence package.