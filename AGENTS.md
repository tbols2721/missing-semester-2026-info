# Agent guide

Read README.md, Makefile and the source/editorial notes before changing this GNU Info edition.

- Preserve the published lecture notes, source attribution, license notices, code indentation, text diagrams and distinction between upstream material and added study guides. Keep node names, menus and cross-references stable where possible.
- Use the documented GNU Texinfo/Info tools: `make -B all`, then `make check selftest`. Test navigation with `info -f ./info/missing-semester-2026.info`. For install tests use an isolated temporary INFODIR, not the user's live manuals.
- Regenerate the checked-in manual artifacts only with the repository's scripts and check for unintended source/byte changes. Do not fetch unrelated material or update upstream content without recording source and provenance.
- Keep secret scanning and CodeQL enabled. Never commit credentials, private notes, personal paths or local install artifacts.
