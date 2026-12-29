# Normalize-expression-data

Simulated gene expression Task 02 deliverable: library-size normalization, zero-count inspection, and validation for `practice-data.csv` (160 records, synthetic/fictional practice data).

## Workflow (Original -> Output)
1. Input: `data/practice-data.csv` (160 rows x 5 columns).
2. QC & Constraint Checks: 0 missing values, 0 duplicates, 0 zero counts, 0 negative counts, 0 non-positive library sizes, 0 rows with `raw_count > library_size`.
3. Normalization:
   - `count_fraction = raw_count / library_size`
   - `cpm = (raw_count / library_size) * 1e6`
   - `log2_cpm_plus1 = log2(cpm + 1)`
   - `is_zero_count = (raw_count == 0)`
4. Output: `outputs/normalized-counts.csv`.

## Assumptions & Limitations
- Synthetic/fictional practice data only; not for clinical or experimental decisions.
- Missing values are not imputed; `sample_id` and `gene_id` are preserved as text.
- Library-size CPM does not replace TMM or DESeq2 size-factor normalization.

## Validation Summary
- **T01 (Normal input):** PASS
- **T02 (Missing or empty input):** PASS
- **T03 (Constraint violation):** PASS
