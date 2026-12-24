# Archiving a study

An archive holds the version of the study that others can cite, open and rerun. Use a repository that
assigns a persistent identifier (Wilkinson et al., 2016, F1). State the terms of reuse for data and
code (Laurinavichyute et al., 2022, pp. 19–20).

## Review the files

Ask the researcher to record the [Git tag](git_remotes.md#tags) or commit for the archived version.
Review the files and metadata with the researcher. Check consent, permissions and licences.
Exclude restricted files from public deposits. For restricted data, give the conditions of access
in the public description (Wilkinson et al., 2016, “The FAIR Guiding Principles in detail”).
Extract the archive into a fresh folder and [reproduce the results](reproducibility.md#run-and-compare)
(Laurinavichyute et al., 2022, step 6).

## Anonymous review

Prepare a separate copy that the researcher may share. Review document properties, paths, acknowledgements,
metadata, log identifiers, links and licences. Preserve required attribution. Check binary documents
and the extracted copy by hand.

## Deposit and citation

A DOI is one possible identifier (Wilkinson et al., 2016, Box 1). Zenodo accepts direct uploads
and can also archive releases from GitHub and GitLab (Zenodo, “Enable a repository”).

### Manual upload

On [Zenodo](https://zenodo.org), sign in and choose New upload. The default allowance is 100 files and
50 GB per record (Zenodo, “Create new upload” and “Manage storage quota”). Zenodo registers a reserved
DOI when the researcher publishes the record (Zenodo, “Create new upload”).

### Language archives

At PARADISEC, depositors specify conditions for access and use (PARADISEC, “Deposit”).
Its [file formats](https://www.paradisec.org.au/deposit/file-formats/) include the following.

- WAV audio as close to 24 bit and 96 kHz as possible. Combine large numbers of short files for deposit.
- MKV video for the archival master and MP4 for access.
- Plain text, PDF, XML or OpenDocument for text, TIFF for images and preferably PDF/A for field notes.
- ELAN files in their original EAF format.

PARADISEC’s [metadata](https://www.paradisec.org.au/deposit/metadata/) include the ISO 639-3 language
code and participant roles. For citing recordings and passages, see [data citation](data_citation.md).

### Repository releases

For GitHub, the researcher links the account to Zenodo, selects GitHub from the profile menu, clicks Sync
now and enables the public repository (Zenodo, “Enable a repository”). A new GitHub release then gets
its own DOI (GitHub Docs, “Referencing and citing content”).

### Citation and licences

GitHub displays citation information from `CITATION.cff` in the root of the default branch
(Citation File Format, “Supported by GitHub”). A DOI can go under `identifiers` (Citation File Format,
example). Zenodo uses `.zenodo.json` in preference to `CITATION.cff` when both are present
(Zenodo, “Describe software”). Include a licence for shared files (Wilkinson et al., 2016, R1.1).

## Sources

- [Laurinavichyute et al. (2022)](reproducibility.md#sources) on complete, tested and licensed archives.
- [Wilkinson et al. (2016)](data_citation.md#sources) on findable and reusable data.

## Technical references

- Citation File Format. [https://citation-file-format.github.io/](https://citation-file-format.github.io/)
- PARADISEC. Deposit, file formats, metadata and access conditions. [https://www.paradisec.org.au/deposit/](https://www.paradisec.org.au/deposit/)
- Zenodo help. Creating a new upload. [https://help.zenodo.org/docs/deposit/create-new-upload/](https://help.zenodo.org/docs/deposit/create-new-upload/)
- Zenodo help. Describe software. [https://help.zenodo.org/docs/vcs/describe-software/](https://help.zenodo.org/docs/vcs/describe-software/)
- Zenodo help. Managing your quota. [https://help.zenodo.org/docs/deposit/manage-quota/](https://help.zenodo.org/docs/deposit/manage-quota/)
- Zenodo help. Enabling a repository. [https://help.zenodo.org/docs/vcs/enable-repository/](https://help.zenodo.org/docs/vcs/enable-repository/)
- GitHub Docs. Referencing and citing content.
  [https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content](https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content)
