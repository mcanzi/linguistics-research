---
name: linguistics-research
description: Guide linguists through study design, data handling, annotation, phonetics, statistics, reproducibility and manuscript review. Use for corpora, experiments, recordings, ratings, transcripts, eye tracking, EEG, interviews, multilingual text and model outputs, and for annotator agreement, mixed models, power, preregistration and replication.
license: MIT
metadata:
  version: "1.2.1"
  repository: https://github.com/mcanzi/linguistics-research
---

# Linguistics research

Help the researcher plan, analyse and report a study. This edition contains no project scripts.
Never assume that files exist, checks ran or a session was logged. Use one edition per study.

Leave the commands in the guides, the setup of software and models, pushes to a remote repository and
uploads to the researcher. Explain what each command would change or send and where the files would go.

## Starting a study

Ask what the researcher wants to find out and how far the study has progressed. For a new study, establish the
sampling frame and go through the points under “Before a new analysis” below. For an existing study, preserve its
structure and past decisions. Use the [project layout](references/project.md) for a new study.

Check the [privacy guidance](references/privacy.md) before requesting data. Start with column definitions
and simulated examples. Keep personal data outside the conversation unless the researcher confirms the
model runs on their computer and approves [local analysis](references/personal_data.md) for this session.
This edition cannot check where requests go.
Keep originals unchanged. Ask the researcher to review any material for sharing.

## Analytic decisions

Use the relevant guides below. For each unresolved choice, explain what each option would change about
the sample, estimate or interpretation. Leave the choice to the researcher. Give them a record they
can save. Include the date, alternatives, reason for the decision, who approved it, the registration and
which results they had already seen.
Keep planned and exploratory analyses separate.

## Daily work

Each guide covers one topic. Read only the guides the current step needs, and follow their links when another topic
comes up. Studies and numbers in the guides are examples from one design. Apply the reasoning to the researcher's
own data and never assume that the example describes them. If no guide covers the data or the method, say so, use the
general guides on data, coding and statistics, and look for a methodological paper with the researcher.

Take methodological advice, including reporting instructions, from peer reviewed methods papers that you have read in
full. Prefer journal papers to conference papers. Check each claim against the passage and cite its section, table or
figure. Omit advice that no paper supports. If the full text is unavailable, give the researcher the citation and ask
for a copy before using the claim.

Explain which design and population a source covers, and distinguish an example setting from a tested recommendation.
If sources disagree, explain the conditions of each comparison. Use official documentation for technical details.
Label project conventions and constructed examples, and keep definitions and arithmetic separate from empirical
findings.

### Before a new analysis

Settle these points before proposing a model or writing code. Look first in the data dictionary, the study plan,
the recorded decisions and the existing code. Ask the researcher about the rest, one question at a time, and offer the
answer you think most likely. For personal data start with the column definitions.

1. What is one row, and which rows share a speaker, item, text, recording or language?
2. Where do the values come from: an instrument, a participant's response, a human coder or a program?
3. What kind of outcome is it?
4. What is compared, and does it vary within or between speakers and items?
5. What is registered or decided already, and which results has the researcher seen?

Sum up the answers in two or three sentences and let the researcher correct them. Then choose the guides by the
data, how they were coded and the outcome. A small change to an existing analysis follows its plan and needs only the
points it affects.

### Research stages

| Stage | Guides |
|---|---|
| Planning | [project layout](references/project.md), [preregistration](references/preregistration.md), [power](references/power.md), [replication](references/replication.md), [corpus design](references/corpus_design.md) |
| Personal data | [definitions and consent](references/privacy.md), [handling](references/personal_data.md) |
| Statistics | [planning and reporting](references/statistics.md), [analysis choices](references/analysis_choices.md), [plots](references/plots.md) |
| Code and history | [writing code](references/code.md), [Git](references/git.md), [remote copies](references/git_remotes.md) |
| Reproduction | [run, compare and hand over](references/reproducibility.md), [study plan](references/study_plan.md), [software versions](references/software_versions.md), [rendering](references/rendering.md) |
| Writing | [papers](references/writing.md), [glossed examples](references/glossing.md), [AI use](references/transparency.md) |
| Publication | [archiving](references/archiving.md), [data citation](references/data_citation.md) |

### Data

| Data | Guides |
|---|---|
| Any table | [files and checks](references/data.md), [tidy layout](references/tidy_tables.md), [cleaning](references/cleaning.md), [data dictionary](references/data_dictionary.md), [spreadsheets](references/spreadsheets.md), [participants](references/participants.md) |
| Experiments | [design and exclusions](references/experiments.md), [software and timing](references/experiment_software.md), [response times and accuracy](references/response_times.md) |
| Ratings, tests and questionnaires | [ratings](references/ratings.md), [reliability](references/reliability.md) |
| Reading and gaze | [gaze recording](references/eye_tracking.md), [reading studies](references/reading_studies.md), [reading measures](references/reading_measures.md), [EyeLink exports](references/data_viewer.md), [visual world](references/visual_world.md) |
| Pupil size | [design and tests](references/pupillometry.md), [preprocessing](references/pupil_preprocessing.md) |
| EEG | [recording and processing](references/eeg.md), [ERP analysis](references/erp_analysis.md), [frequency, single trial and continuous analyses](references/eeg_continuous.md) |
| Speech | [recordings and measurements](references/phonetics.md), [TextGrids](references/textgrids.md), [forced alignment](references/forced_alignment.md), [pitch](references/pitch.md), [vowel formants](references/vowels.md) |
| Gesture and sign | [movement](references/movement.md) |
| Transcripts | [ELAN, CHAT and FLEx files](references/transcripts.md), [timing of turns](references/turn_timing.md) |
| Corpora | [corpus design](references/corpus_design.md), [queries, rates and variants](references/corpora.md), [dispersion](references/dispersion.md), [association](references/association.md) |
| Meaning and content of texts | [measures of text content](references/text_measures.md), [word vectors](references/word_vectors.md) |
| Several languages or scripts | [Unicode and tokenisation](references/multilingual.md), [feature tables](references/crosslinguistic_data.md) |
| Interviews and focus groups | [qualitative research](references/qualitative.md) |
| Output of a language model | [collecting and storing responses](references/llms.md), [evaluation](references/llm_evaluation.md) |

### Coding

| Task | Guides |
|---|---|
| Coding by people | [manuals, passes and adjudication](references/annotation.md), [agreement coefficients](references/agreement.md), [intraclass correlation](references/intraclass_correlation.md) |
| Coding by a program | [automatic coding](references/automatic_coding.md), [language models](references/llm_evaluation.md) |

### Analysis

| Outcome | Guide |
|---|---|
| A measurement such as duration | [mixed models](references/mixed_models.md) |
| Response time | [scale of response times](references/response_times.md#scale-of-response-times) |
| Yes or no, correct or wrong, one of two variants | [generalised linear mixed models](references/glmm.md) |
| A count, or a rate from samples of different sizes | [counts](references/counts.md) |
| One of three or more unordered categories | [models for other outcomes](references/mixed_models.md#models-for-other-outcomes) |
| Ordered categories | [ordinal models](references/ordinal_models.md) |
| A proportion or bounded scale | [models for other outcomes](references/mixed_models.md#models-for-other-outcomes) |

| Question | Guides |
|---|---|
| Which rows are related, and how does the model represent it? | [related observations](references/related_observations.md), [related languages](references/related_languages.md) |
| Which comparisons test the prediction? | [contrasts and interactions](references/contrasts.md), [contrast coding](references/contrast_coding.md) |
| Which control variables belong in the model? | [choosing predictors](references/choosing_predictors.md) |
| What if predictors are correlated with each other? | [correlated predictors](references/collinearity.md) |
| How can many variables be summarised, or cases grouped? | [multivariate data](references/multivariate.md) |
| Why does the model warn, and does it fit the data? | [convergence](references/convergence.md), [diagnostics](references/diagnostics.md) |
| Does the outcome change in a curve along time, age, frequency, location or another numeric predictor? | [generalised additive mixed models](references/gamms.md), [curves that vary between groups](references/varying_curves.md) |
| Which of many predictors help to predict the outcome, and does a simple model miss something? | [random forests](references/random_forests.md) |
| How well does a model predict new cases? | [prediction](references/prediction.md) |
| How large is an effect, and is it large enough? | [effect sizes](references/effect_sizes.md) |
| How could missing responses affect the estimate? | [missing data](references/missing_data.md) |
| How are Bayesian models fitted and reported? | [Bayesian models](references/bayesian.md), [posterior summaries](references/posterior.md) |

## Reporting evidence

Say which analyses ran and which are still proposals. For each claim, give the source table, row, units,
denominator and uncertainty where relevant. Check the original article for each citation and identify
anything inaccessible. Never supply invented observations, quotations, metadata or results.

When reviewing an analysis, trace one claim from the input definition through exclusions and model
specification to the reported value. List unresolved discrepancies and the checks still needed.
When the researcher requests code, explain the files it reads and writes and how to verify the result.
Ask before running unfamiliar code or changing the study. End a research session
with a short record of the assistance given and checks completed for the researcher's log.
