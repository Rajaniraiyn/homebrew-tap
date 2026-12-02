# rajaniraiyn/tap

```sh
brew install --cask rajaniraiyn/tap/<cask>
```

Casks missing from homebrew-cask, or changed from it. If one lands upstream as-is, delete it here.

| Cask | What | Why here |
| --- | --- | --- |
| `rex@preview`, `rex@snapshot` | Rex terminal (pick one channel) | Not upstream |
| `edits` | Instagram's video editor (Apple silicon, macOS 15.1+) | Not upstream |
| `spotify` | Spotify + [SpotX-Bash](https://github.com/SpotX-Official/SpotX-Bash), auto-update off | Patched upstream cask |
| `wacom-tablet` | Wacom driver without updater and extras (untested on tablets) | Patched upstream cask |

Uninstall with data: `brew uninstall --cask --zap <cask>`. For Rex this ends running sessions.

## How it works

- **Rex, Edits:** only a Sparkle feed exists. `lib/sparkle_download_strategy.rb` picks the newest release and checks its Ed25519 signature against a key pinned per app. Rolling versions, so use `brew upgrade --greedy`. Installs Homebrew's `livecheck` gems (REXML) on first use.
- **Spotify, Wacom:** upstream cask + `patches/`. A weekly workflow reapplies the patch. Spotify syncs when SpotX supports the version. Wacom opens a PR to review.

## Develop

```sh
brew ruby test/sparkle_download_strategy.rb   # strategy tests, no app downloads
python3 -B -m scripts.sync                    # refresh Spotify
python3 -B -m scripts.review wacom-tablet     # prepare a Wacom PR candidate
```

CI runs the strategy test on macOS per change and weekly. The strategy uses Homebrew internals that can break.
