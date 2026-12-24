# Study plan

The plan lists what a [reproduction](reproducibility.md#run-and-compare) needs and what it should produce. In one
review, six papers lacked a data file the script called and five lacked some code (Laurinavichyute
et al., 2022, p. 18).

## Study inputs and outputs

Identify each dataset version (Hart et al., 2016, rule 6). Record a checksum for the raw data
(Hart et al., 2016, rule 3). List the [software versions](software_versions.md#package-versions),
inputs and commands in order (Sandve et al., 2013, rule 1). This skill uses SHA256 for input files and
allows optional tolerances for CSV results. Record units and reasons for tolerances in the decision log.
Check file names for personal information.

## Sources

- [Laurinavichyute et al. (2022)](reproducibility.md#sources) on what stops a reproduction.
- [Hart et al. (2016)](data.md#sources) on checksums and versions of data.
- [Sandve et al. (2013)](reproducibility.md#sources) on recording how every result was produced.
