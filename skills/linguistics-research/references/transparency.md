# Transparency about AI use

This skill records coding assistance in `ai_usage.csv`, one row per session, and analytic
decisions in [`decisions.md`](project.md#decisionsmd).

When the model supplies [annotations](llms.md), record its version
([Törnberg, 2024, §2](llms.md#sources)), the exact prompts
([Törnberg, 2024, §4](llms.md#sources)) and the settings
([Törnberg, 2024, §7](llms.md#sources)).
The provider may withdraw that version
([Çelebi & Penczynski, 2026, §7.3](llm_evaluation.md#sources)).

## The log

The session log has fields for date, tool, tool version, model, skill version, session ID and purpose.
Leave unknown optional fields empty. Name the task precisely, for example “plotting code for figure 2”.
Check the record with the researcher.

## Disclosure statements

Check the venue’s current policy before drafting a statement.

- The [ACL publication ethics policy](#sources) makes authors responsible for the submission
  and excludes AI tools from authorship. Under “Guidelines for Generative Assistance in
  Authorship”, disclose generated content in the Acknowledgements. Proofreading alone
  is exempt (point a).
- The [ACL 2023 policy](#sources) asked authors to describe what coding assistants
  contributed, for example in the README accompanying the code.
- Springer Nature’s [manuscript policy](#sources) excludes AI authorship and requires
  verifiable source material for generated visuals. For published visuals made with AI,
  identify the system, purpose and extent of its use in the declaration and specify the
  assistance in the caption or legend (“Transparency and disclosure for visual content”).

Draft from the actual log and ask the researcher to check the statement.
This constructed example assumes the authors verified the code.

> We used Claude Code 2.1 with Claude Opus 5.5 to draft the R script that combines participant and trial
> tables. We checked the resulting rows against the original files and take responsibility
> for the code.

## Transcripts

A local transcript can include command output
([Claude Code documentation](https://code.claude.com/docs/en/how-claude-code-works)).
This skill treats transcripts as private. See [personal data](personal_data.md).

## What the agent says about its own work

In the final report, identify any skipped steps, checks that could not run and answers
based on memory alone.

## Sources

- Association for Computational Linguistics. ACL policy on publication ethics.
  [https://www.aclweb.org/adminwiki/index.php/ACL_Policy_on_Publication_Ethics](https://www.aclweb.org/adminwiki/index.php/ACL_Policy_on_Publication_Ethics)
- Association for Computational Linguistics (2023). ACL 2023 policy on AI writing assistance.
  [https://2023.aclweb.org/blog/ACL-2023-policy/](https://2023.aclweb.org/blog/ACL-2023-policy/)
- Springer Nature. AI use in manuscript preparation.
  [https://www.springernature.com/gp/policies/editorial-policies/ai-manuscript-preparation](https://www.springernature.com/gp/policies/editorial-policies/ai-manuscript-preparation)
- [Çelebi & Penczynski (2026)](llm_evaluation.md#sources)
- [Törnberg (2024)](llms.md#sources) on reporting models, versions and settings.
