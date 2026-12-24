# Reproducing an analysis

A reproduction checks reported numbers with the original data and analysis (Laurinavichyute et al.,
2022, p. 4). For new observations, see [replication](replication.md). This skill gives a
[reanalysis](analysis_choices.md#sensitivity-to-analysis-choices) with different choices its own result IDs.

Laurinavichyute et al. (2022, Results) reproduced the statistics in 20 of 59 papers (34%) published under
one journal’s open data policy. Among papers with accessible data, 19 of 32 with code and 1 of 19
without code met the strict criterion (Laurinavichyute et al., 2022, Table 1). The authors did not assess
whether each paper’s main claim held (Laurinavichyute et al., 2022, pp. 10–11).

- Record the steps from raw inputs to each result (Sandve et al., 2013, rule 1).
- Script data processing and document any manual actions (Wilson et al., 2017, 1e).
- Save intermediate results so that a mismatch can be traced to a step (Sandve et al., 2013, rule 5).
- Record random seeds (Sandve et al., 2013, rule 6).
- Save the data behind each figure (Sandve et al., 2013, rule 7).
- Link each claim to the result that supports it (Sandve et al., 2013, rule 9).

If someone sent you the study, [review it before running any code](#run-and-compare). See also the
[study plan](study_plan.md) and [software versions](software_versions.md).

## Run and compare

Inspect the commands, package sources and [error handling](code.md#error-handling) before running anything. Work on a
copy. Code in a temporary folder still runs with your permissions. For unfamiliar code use a separate environment
without signed-in accounts or access to personal files.

Even a successful run can produce different numbers ([Trisovic et al., 2022, RQ 10](code.md#sources)).
Compare intermediate outputs to locate differences (Sandve et al., 2013, rule 5). In this skill, report any mismatch.

In this skill, name only the estimate columns that allow a [tolerance](study_plan.md).
A single tolerance for the whole table can make numeric identifiers such as `001` and `1` match.
Record the unit and reason for each tolerance. For example, if only the estimate allows a difference of
0.01, 1.005 matches 1.000 and counts must still agree exactly.

## Review and handover

Test the shared copy in a fresh directory, preferably on another computer (Laurinavichyute et al., 2022,
step 6). After fixing any problems, ask a colleague to run it (Laurinavichyute et al., 2022, step 6).

This skill uses the following handover checklist.

- Record the version, last successful command, result IDs, mismatches and results still unchecked.
- Identify who can grant access and who decides any outstanding questions.
- [Check the archive](archiving.md) with the researcher. For anonymous review,
  [check a separate copy](archiving.md#anonymous-review).
- For revisions, link each reviewer request to the agreed change, affected result IDs and previous values.

## Sources

- Laurinavichyute, A., Yadav, H., & Vasishth, S. (2022). Share the code, not just the data: A case study of the
  reproducibility of articles published in the Journal of Memory and Language under the open data policy. Journal of
  Memory and Language, 125, 104332. [doi:10.1016/j.jml.2022.104332](https://doi.org/10.1016/j.jml.2022.104332). Read as
  the [author manuscript](https://osf.io/preprints/psyarxiv/hf297).
- Sandve, G. K., Nekrutenko, A., Taylor, J., & Hovig, E. (2013). Ten simple rules for reproducible computational
  research. PLOS Computational Biology, 9(10), e1003285.
  [doi:10.1371/journal.pcbi.1003285](https://doi.org/10.1371/journal.pcbi.1003285).
- [Trisovic et al. (2022)](code.md#sources) on comparing outputs.
- [Wilson et al. (2017)](project.md#sources) on organising data, code and results.
