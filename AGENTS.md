# homebrew-tap

Public Homebrew tap (`brandonbews/tap`) hosting casks for Brandon Bews's macOS releases (currently `Casks/easyvox.rb`).

## Rules

- **Public repo:** keep private notes, internal paths, and credentials out of commits and PRs.
- Keep cask stanzas minimal and aligned with Homebrew's current cask DSL (version, sha256, GitHub release URL, `depends_on macos:`, `zap`).

## Checks

Run from the repo root after editing a cask (requires Homebrew on macOS):

```sh
brew style Casks/easyvox.rb
brew audit --cask Casks/easyvox.rb
```

No hosted CI workflows.

## Work and landing

- Cask version bumps are triggered by releases in the upstream repo (for example, `brandonbews/easyvox`).
- Open a branch and a PR into `main` for each update; the maintainer reviews and merges.
- A merge sets nothing off automatically — users pick up new versions on `brew update && brew upgrade`.
