# Software versions

Survey respondents reported different results with different software versions (Meteyard & Davies,
2020, pp. 10–12). Incompatible libraries can prevent a rerun (Trisovic et al., 2022, RQ 5).
Record program versions (Sandve et al., 2013, rule 1) and list project dependencies
(Wilson et al., 2017, 2g). The [study plan](study_plan.md) lists the version files, and
[rendering](rendering.md) covers caches and saved fits.

## Package versions

Report the software and versions used to fit the model (Meteyard & Davies, 2020, Table 7).
A lock file records the versions selected for the project.

## Other software

Input and output formats can change between versions ([Sandve et al., 2013, rule 3](reproducibility.md#sources)).
Record the versions of external programs such as Praat or ELAN in the study’s README
([Sandve et al., 2013, rule 3](reproducibility.md#sources)). For Praat, run `praat --version`.

## Session information

For this skill, end the analysis with `sessionInfo()` in R or the Python version and the package list.

## Sources

- [Meteyard & Davies (2020)](statistics.md#sources)
- [Sandve et al. (2013)](reproducibility.md#sources) on keeping the exact versions of all programs.
- [Trisovic et al. (2022)](code.md#sources) on rerunning shared code and recording versions.
- [Wilson et al. (2017)](project.md#sources) on stating what the code depends on.
