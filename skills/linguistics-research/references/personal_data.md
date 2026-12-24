# Handling personal data

Check first [what counts as personal data](privacy.md#what-counts-as-personal-data).

## How projects handle personal data

- Keep personal data outside the agent session. The researcher runs the analysis locally and checks
  the output for identifying information before sharing it. If the agent must have no access, work in a
  separate environment without the real files. A folder name, read-only permissions and Git ignore rules
  cannot enforce that separation.
- Give the agent invented rows with the same column types. For example, ask it to count decimal commas by
  lab. Check the script for file writes and network requests before running it. Review warnings, error messages
  and small groups as well as the requested counts. Share only what the study permits.
- Plan how to protect identities before collecting data (Hart et al., 2016, rule 8).
- Replace direct identifiers with project codes and keep the key separately (Hart et al., 2016, rule 8).
  Treat the coded data as [personal data](privacy.md#what-counts-as-personal-data).
- Send a language model only the data the task requires (Törnberg, 2024, §8, point 5).
  Examples of fields to omit when unnecessary include names,
  contact details, platform IDs, exact dates and free text that is not analysed.

## Sources

- [Hart et al. (2016)](data.md#sources) on keeping the key apart and testing whether people can be identified.
- [Törnberg (2024)](llms.md#sources) on sending only the data that are needed to a language model.
