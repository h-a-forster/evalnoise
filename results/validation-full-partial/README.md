# Full-profile validation checks (partial)

Six checks of `evalnoise validate --profile full`, run on their own before a complete
full-profile run exists. Each file is the check's unit as the validation writes it (same
seeds, keys and format as `results/validation/units/`), with 4000 simulations for the
`runs`, `pairs` and `borrowed` checks and 20,000 for `power`. REPORT.md cites the
`pairs-t120-mm`, `runs-t60-r3` and `borrowed-t120-r1` rates; the quick-profile table in
`results/validation/summary.md` is unchanged.
