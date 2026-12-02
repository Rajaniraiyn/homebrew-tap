# rajaniraiyn/tap

Casks that Homebrew's main cask repo doesn't have, or has in a form I don't want. When one lands upstream as-is, I delete it here.

```sh
brew install --cask rajaniraiyn/tap/<cask>
```

| Cask | Why it's here | Upstream |
| --- | --- | --- |
| `rex@preview`, `rex@snapshot` | Rex terminal. Two channels, can't be installed together. | Not in homebrew-cask |
| `edits` | Instagram's video editor. Apple silicon, macOS 15.1+. | Not in homebrew-cask |
| `spotify` | Spotify patched with [SpotX-Bash](https://github.com/SpotX-Official/SpotX-Bash), auto-update off. | Patched copy of `spotify` |
| `wacom-tablet` | Wacom driver without the updater, Wacom Center and other extras. Untested on tablets. | Patched copy of `wacom-tablet` |

`brew uninstall --cask --zap <cask>` also deletes app data. For Rex that ends running sessions.

## How it works

**Rex and Edits** publish only a Sparkle appcast, with no versioned download. `lib/sparkle_download_strategy.rb` picks the newest compatible release from the feed and checks its Ed25519 signature against a key pinned per app (`lib/rex_download_strategy.rb`, `lib/edits_download_strategy.rb`) before Homebrew installs it. They use `version :latest`, so `brew upgrade --greedy` is needed to include them; the apps also update themselves. The strategy needs Homebrew's `livecheck` gems (REXML) and installs them on first use.

**Spotify and Wacom** are upstream casks plus a checked-in patch (`patches/`). A weekly workflow (`scripts/`) re-applies the patch: Spotify syncs only when SpotX supports the new version, Wacom opens a pull request to review.

## Develop

```sh
brew ruby test/sparkle_download_strategy.rb   # strategy tests, no app downloads
python3 -B -m scripts.sync                    # refresh Spotify
python3 -B -m scripts.review wacom-tablet     # prepare a Wacom candidate
```

CI runs the strategy test on macOS for every change and weekly, since the strategy uses Homebrew internals that can change.
