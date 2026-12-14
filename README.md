# public-copy

Public copies of Ben Heise's tools, as zip archives, and of public datasets they use.

| Folder or file | What |
|---|---|
| `Outcrop-main-113b254.zip` | Outcrop's release tree (below) |
| [`iptoasn/`](iptoasn/) | The iptoasn.com IP-to-ASN and IP-to-country database (public domain, PDDL v1.0), data of 2026-11-01 |

## Outcrop

External attack-surface recon (bash with embedded Python) that orchestrates about 55 pinned external tools. The
source repository is private; this is a copy of its release tree.

| File | Source | Versions |
|---|---|---|
| `Outcrop-main-113b254.zip` | `benheise/Outcrop` `main` at `113b254` (2026-12-13, pull request #33 merged) | `outcrop.sh` 2.12.0, `setup-recon-env.sh` 1.10.0 |

- `main` is ahead of the 2.12.0 release: see the changelog's *Unreleased* section (`--github-token` is now
  `--github-token-file`, and `docs/cli.md` is the merged copy). The scripts still report 2.12.0.
- Built with `git archive --format=zip`, which honors the repository's `export-ignore` rules. The archive holds what a
  GitHub release archive of that commit would: the tools, data, schemas, documentation and compliance package, with no
  Claude files, CI, test suite, benchmark lab or maintainer-only tools.
- `tools/release/check.py` (no Claude or development file would ship, nothing required missing) and
  `compliance/check.py` (the compliance package matches `outcrop.sh` 2.12.0 and `setup-recon-env.sh` 1.10.0) passed
  on that commit.

Check the download:

```sh
sha256sum -c SHA256SUMS
```

Setup and usage are in the archive's `README.md`, `docs/` and `compliance/`.
