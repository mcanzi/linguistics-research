# Reproduction and replication

Ask whether the researcher wants to reproduce the original analysis, reanalyse the same observations with
different choices, or repeat the study with new observations. Preserve the original specification in all three
cases. Give new analyses and replications their own result IDs. For new observations, start a separate project
and record changes to the population, instruments and procedure.

## Replicating a measurement

Identify which decisions must match for the new contrast to answer the original question.
For example, compare the [ERP task](eeg.md#a-word-pair-experiment), reference, exclusions,
retained trials and noise before interpreting a change in amplitude. Kappenman et al. (2021,
sections 3.4 and 4, [sources](eeg.md#sources)) provide comparisons for specific tasks in young
adults. Their noise estimates are informative only alongside the population and procedure.

If the original analysis selected a region or window after inspecting results, distinguish
a test of that fixed choice on new data from repeating the search. Specify which claim the
replication tests and how the [decision rule](preregistration.md#linking-a-prediction-to-a-decision)
accounts for the search.

## Study inputs and outputs

Record input paths, sources, versions and SHA256 checksums. List the software versions, source files,
commands in order and expected outputs with their units and tolerances. Use neutral file names.

## Run and compare

Inspect the commands, package sources and scripts before running anything. A temporary folder does
not isolate code from the computer. Work on a copy. For unfamiliar code use a separate environment
without signed-in accounts or access to personal files. Compare each new output with the original at the
step that produced it. Check row order, units, numerical tolerances and figures. Record any mismatch.

## Archive and review

Review the proposed files and their metadata with the researcher. Check permissions, licences and consent.
Exclude restricted data and explain how authorised researchers can obtain them. Extract the archive into
a fresh folder and check the results again. Use the [archiving guide](reproducibility.md#archiving).

## Collaboration

- When joining, note the commit or archive version. Follow the README in a fresh directory before changing
  anything. Ask who approves decisions. Record missing dependencies, inaccessible inputs and mismatches.
- For handover, give the next person the exact version, last successful command, result IDs, unresolved
  decisions and who can grant access. Keep research context in project files.
- For independent review, reproduce first. Check each published claim against the relevant output, exclusions,
  registration and code. Record discrepancies before trying alternative models.
- For anonymous review, prepare a separate permitted copy. Review document properties, paths, acknowledgements,
  metadata, log identifiers, links and licences. Preserve required attribution. Check binary documents and the extracted copy by hand.
- For revisions, link each reviewer request to the agreed change, affected result IDs and previous values.
  Preserve the submitted version and rerun affected analyses before comparing the two manuscripts.

## Independent usability trial

Ask a linguist unfamiliar with the project to complete a simulated study with the skill. Have a second
person reproduce the archive on a different computer. Record operating system, tool versions, steps requiring
help and any mismatch. Have each person change one reference value in a disposable copy and locate the failed
comparison. Record whether they can distinguish a successful execution from a matched result. Resolve failures
and repeat the trial before describing the workflow as independently validated.
