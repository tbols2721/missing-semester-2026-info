# Missing Semester 2026 GNU Info: pipeline and maintenance runbook

This document records the repository-specific build, test, security, release and deployment contract. It complements [README.md](README.md) and [AGENTS.md](AGENTS.md).

**Configuration reviewed:** January 1, 2027; default branch main; source commit [f14d2311a5f9](https://github.com/tbols2721/missing-semester-2026-info/tree/f14d2311a5f9ff569e1eb1693d94d1911ec3e804). The checked workflow/scripts and effective branch rules are the source of truth. This is configuration evidence, not a claim of successful execution on all platforms or external services by this documentation change.

## Architecture and content provenance

This project is a local, navigable GNU Info adaptation of the nine 2026 MIT Missing Semester lectures, not a web service. The original source snapshot in sources/2026/ is retained; added editorial study material is distinct from original notes. manual/missing-semester-2026.texi is the checked-in conversion output; info/missing-semester-2026.info plus info/dir form the usable included artifact. The [Makefile](Makefile) is the maintainer entry point, with scripts/missing_semester_info.py and scripts/missing_semester_links.py for conversion, verification, self-tests and optional external links. Preserve original relative indentation (including literal code), text order, diagrams, exact source hash, offline menu names/links and original attribution. Do not execute the lecture code examples or send them to a remote service.

The manual/material is an adaptation under CC BY-NC-SA 4.0; the original maintenance scripts have a separate MIT code license. Read LICENSE, LICENSE-CODE, [README.md](README.md) and [PRIVACY.md](PRIVACY.md). Do not imply that the script license relicenses course content or that current upstream material not in the snapshot is included. Technical source and review evidence lives under the repository's reports/ documentation; new source refreshes require explicit rights and source review.

## CI and build flow

[Check GNU Info manual](.github/workflows/check.yml) runs on push (all branches), pull requests and workflow_dispatch. Default read-only contents; no release publisher, external deploy or scheduled job.

| Job | Runner/time | Gates |
| --- | --- | --- |
| check | Ubuntu 24.04 / 10 min | Read-only checkout, redacted Gitleaks source scan and SARIF self-test; apt install texinfo and info; make -B all rebuilds committed Texinfo to Info + directory; make check selftest verifies content/navigation and deliberate corruption negative tests; staged make install INFODIR under runner temp and actual Info Git-node read, output discarded. |
| CodeQL source analysis | Ubuntu 24.04 / 30 min | Python non-build security-extended on scripts maintenance tools, full configured scope; strictly gated SARIF with no report upload/database. |

CI does not fetch new course notes, regenerate the upstream snapshot with Pandoc, execute lecture examples, test external website availability, publish a release, install in a real user's directory, or send content to AI.

## Developer/maintainer commands

The checked-in manual can be read without building, using GNU info. Build requires GNU Texinfo/Info, Make, Git and a Python interpreter for verification. Regeneration also requires Python 3.10+ and Pandoc (README records historical build tool versions rather than asserting byte-for-byte stability across every converter version). Use an isolated checkout and test the exact input source.

~~~sh
make -B all
make check selftest
info -f ./info/missing-semester-2026.info
~~~

make -B all rebuilds the committed Texinfo with makeinfo --no-split --fill-column=79 and registers info/dir with install-info; it uses no network. make check validates nodes, menus, internal targets, source text/order/hashes, relative code indentation and attribution. make selftest introduces intentionally damaged content/node/indentation/attribution scenarios to confirm they fail. A valid rebuild is not necessarily authority to replace checked-in source content.

For explicit maintenance source regeneration (not needed for normal build):
~~~sh
make regenerate
make check selftest
make check-links
~~~
The last command is optional, network-dependent and separate from the offline CI gates. It records external link health with its own limitations (website policies, blocks, redirects). Do not treat inaccessible external URLs as proof of a broken offline manual. Review exact output differences and reasons, source/provenance reports and attribution before committing. SCRIPT_DIR override is only for deliberately maintained alternate copies; default refers to current checkout scripts.

## Installation and deployment

There is no automated GitHub release upload, package registry or hosted deployment. The checked-in Texinfo and Info artifact are deliverables. The user can read the bundled file immediately (Info installed) or rebuild; normal local installation uses make install into user's Info directory, not system installation. The CI equivalent uses an isolated destination:

~~~sh
stage="$(mktemp -d)"
make install INFODIR="$stage"
info -d "$stage" missing-semester-2026 Git -o /dev/null
~~~

The Makefile installs only the actual manual and registers its entry. Inspect staged directory. Keep unrelated manuals and the user's real directory untouched during development. Users who want installation in their own Info directory can follow README and adjust INFOPATH if necessary. Do not modify shell configuration/timers or globally install as part of CI. Update from a reviewed exact Git checkout and verify the manual opens at known nodes.

Changing source content requires preserving existing adaptation license, source hash/provenance, native cross-links and original/editorial separation. Regenerate and validate only as needed; PIPELINE.md has no role in built manual contents. Do not create an unrelated version/tag or alter the committed Info bytes for a docs-only runbook.

## Security scans and secret management

- Workflow Actions use SHA pins and read-only checkout without credential retention; [secret-scan.sh](.github/ci/secret-scan.sh) checks pinned Gitleaks 8.30.1 archive checksum, scans tracked Git archive with builtin rules and empty ignore, ignores inline allow comments, redacts findings (not repository history, personal shell environment or untracked files).
- Script-level Python CodeQL uses security-extended and full scripts scope, SARIF local output/no CodeQL database upload, rejects high-security/error-level findings and invalid analysis, policy parser tested. Committed course text and generated manual are not Python code; they are covered by tracked secret/content checks rather than a claim that CodeQL scans all document semantics.
- No runtime Python dependency graph is declared. No dependency advisory workflow or full OS-package audit exists for this project. Apt tool updates remain separate; the absence of dependencies does not imply coverage of Python stdlib/OS vulnerabilities. No custom repository secrets or publication credentials referenced. External checks use public URLs, no account/token. Do not log private source paths, live credentials, shell recordings, personal author metadata or user's install directory details.

## Change control and effective protection

On January 1, 2027, the effective main rules required the GitHub Actions checks **check**, **CodeQL source analysis** with strict up-to-date status policy, branch deletion and non-fast-forward protections. Pull requests and resolved review threads are required; the reported required approval count was zero. Maintainer review remains project policy, not a claim that a human approval is technically enforced.

Review the actual changed files, exact head SHA and current base. Require all applicable checks success on that exact candidate; if base/HEAD changes, rerun. Do not use an older passing run as approval. No missing or skipped required checks, no force-push, no administrative overrides, no scanner suppression. A release-only job expected to skip on PR is not itself a missing gate. Check the resulting main run separately. Rules may evolve; inspect current effective rules before publication.
## Evidence and recovery

Record exact base/head/merged SHA, Actions URL and failing step, redacted diagnostic output, tool version, what environment and fixture was used, and whether a release/install was actually performed. A passing source test does not imply live account/platform behavior or a successful deployment. Keep user data and credential values out of issues, logs, committed examples and artifacts. Do not weaken checks, rewrite tags or overwrite previously published assets to make a run pass. Preserve prior installed files until the new artifact is verified. Escalate a material operational or rights change for its own review.
