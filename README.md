# azrtydxb Homebrew tap

```sh
brew install azrtydxb/tap/procoder
```

Upgrade with `brew upgrade procoder`.

## Formulae

| Formula    | What it is                                                                                         |
| ---------- | -------------------------------------------------------------------------------------------------- |
| `procoder` | [procoder](https://github.com/azrtydxb/procoder): senior-developer discipline for AI coding agents |

## How the formula stays current

`Formula/procoder.rb` is generated, not edited.
`scripts/update-procoder.sh` writes it from the latest procoder release tag and
that release's `SHA256SUMS`. procoder's release job starts the
`update-procoder` workflow once the release is published; the workflow runs the
script and commits when the formula changes. Every version and checksum in
the formula therefore comes from a published release.
