# changelog.d

One file per pull request, named after its branch: `add-thirteen-languages.md`.
It holds the entries as they will read in `CHANGELOG.md`, under their Keep a
Changelog group:

```md
### Added

- Thirteen more languages.
```

A file of its own per pull request means two pull requests never edit the same
lines. `scripts/changelog.py` prints what the next section says, with the groups
of all files merged. `scripts/changelog.py cut <version>` writes the entries into
`CHANGELOG.md` and deletes the files.
