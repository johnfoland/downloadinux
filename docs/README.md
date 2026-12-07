# Downloadinux documents

Read in this order:

- [Project README](../README.md): the short guide to setting up and using
  downloadinux.
- [Reference](reference.md): its full behavior (DEC-66).
- [Target design](target-design.md): the contracts the code, stored data, and
  users rely on, and why they are what they are.
- [Decision log](decisions.md): settled questions, cited as `(DEC-n)`.
- [Browser adapter evidence](browser-adapter.md): what the pinned yt-dlp was
  checked for, to repeat when it changes.

The four-stage refactor that produced this design is finished; its plan and the
2026-09 review it started from are in git history. Ideas and open work are
[GitHub issues](https://github.com/johnfoland/downloadinux/issues).

## Process files

The [relay workflow](../AGENTS.md#relay-workflow) keeps its process files in
the git-ignored `.relay/` directory in the main working tree. They record how
work is done, not how the product behaves, and are not available in a clone.
Pull requests carry the remote record: executor reports and review comments.
