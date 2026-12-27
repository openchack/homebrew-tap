# openchack Homebrew tap

Homebrew casks for openchack's command-line tools, for macOS and Linux.

```sh
brew install openchack/tap/xscan
brew install openchack/tap/cred-share
```

| Cask | What it is |
|---|---|
| [xscan](https://xscan.openchack.com/) | Security scanner for Crossplane |
| [cred-share](https://openchack.com/projects/cred-share/) | Share a secret over chat or email, encrypted to the receiver |

Each project's release pipeline (GoReleaser) rewrites its cask in `Casks/` on every stable release, so don't edit them by hand.

This tap used to be `openchack/homebrew-xscan`, and cred-share had its own tap, `openchack/homebrew-cred-share`. Both old names keep working: GitHub redirects the old repository, and `brew update` moves cred-share installs from the old tap to this one.
