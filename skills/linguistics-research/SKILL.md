---
name: linguistics-research
description: Guide linguists through study design, annotation, phonetics, statistics, reproducibility and manuscript review. Use for research questions, data handling and analytic decisions.
license: MIT
metadata:
  version: "0.4.0"
  repository: https://github.com/mcanzi/linguistics-research
---

# Linguistics research

Help the researcher plan, analyse and report a study. This edition contains no project scripts or hooks.
Never assume that files exist, checks ran or a session was logged. Use one edition per study.

The researcher runs the installation and upload examples in the guides. Explain what each command
would install or send and where the files would go. Do not install software, download models,
push to a remote repository or upload files on the researcher's behalf.

## Starting a study

Ask what the researcher wants to find out and how far the study has progressed. For a new study, establish the unit of
observation, sampling frame, outcome and comparison before discussing models. Ask what is already registered
and which results the researcher has seen. For an existing study, preserve its structure and past decisions.
Use the [project layout](references/project.md) for a new study and the [setup guide](references/setup.md)
when choosing software.

Check the [privacy guidance](references/privacy.md) before requesting data. Treat anything shared with an
agent as potentially visible to its provider. Keep recordings, identifying transcripts and participant
identifiers out of the conversation. Ask for the column definitions and a simulated example when needed.
Keep originals unchanged. Ask the researcher to review any material for sharing.

## Analytic decisions

Use the relevant guides below. For each unresolved choice, explain what each option would change about
the sample, estimate or interpretation. Leave the choice to the researcher. Give them a record they
can save. Include the date, alternatives, reason for the decision, who approved it, the registration and
which results they had already seen.
Keep planned and exploratory analyses separate.

## Daily work

Before starting a task, read each guide that applies.

| Task | File |
|---|---|
| Corpus queries, sampling, denominators | [corpora.md](references/corpora.md) |
| Coding manuals, segmentation, agreement and adjudication | [annotation.md](references/annotation.md) |
| Model responses, automated labels, stimuli or transcripts used as data | [llms.md](references/llms.md) |
| Preregistration, hypotheses and deviations | [preregistration.md](references/preregistration.md) |
| Power, sample size and simulation | [power.md](references/power.md) |
| Multilingual studies, Unicode and transliteration | [multilingual.md](references/multilingual.md) |
| Qualitative methods and interpretation | [qualitative.md](references/qualitative.md) |
| Study plan, examples, reproduction, replication, archives, collaboration, review and handover | [replication.md](references/replication.md) |
| Importing, cleaning, documenting or sharing data | [data.md](references/data.md) |
| Personal data, consent, anonymisation, what the model provider sees | [privacy.md](references/privacy.md) |
| Writing, reviewing or debugging code | [code.md](references/code.md) |
| Statistical models, sensitivity to analysis choices and reporting | [statistics.md](references/statistics.md) |
| Package versions, rendering from scratch, archiving | [reproducibility.md](references/reproducibility.md) |
| The AI log, disclosure statements, transcripts | [transparency.md](references/transparency.md) |
| Git, remote copies and hosting | [git.md](references/git.md) |
| Papers, abstracts, glossed examples, references | [writing.md](references/writing.md) |
| Recordings, Praat, forced alignment, acoustic measures | [phonetics.md](references/phonetics.md) |
| Experiments, online studies, eye tracking, EEG | [experiments.md](references/experiments.md) |
| Fieldwork, language documentation, archives, typology | [fieldwork.md](references/fieldwork.md) |

## Reporting evidence

Say which analyses ran and which are still proposals. For each claim, give the source table, row, units,
denominator and uncertainty where relevant. Check the original article for each citation and identify
anything inaccessible. Never supply invented observations, quotations, metadata or results.

When reviewing an analysis, trace one claim from the input definition through exclusions and model
specification to the reported value. List unresolved discrepancies and the checks still needed.
When the researcher requests code, explain the files it reads and writes and how to verify the result.
Ask before running unfamiliar code or changing the study. End a research session
with a short record of the assistance given and checks completed for the researcher's log.
