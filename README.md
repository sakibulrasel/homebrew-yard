# yard

Downloads of `yard`, the LaunchYard command line tool: build, sign and ship iOS apps.
This repository only holds releases and install manifests.

## Install

| Where                    | Command                                                                          |
| ------------------------ | -------------------------------------------------------------------------------- |
| macOS / Linux (Homebrew) | `brew install sakibulrasel/yard/yard`                                                        |
| macOS / Linux            | `curl -fsSL https://github.com/sakibulrasel/homebrew-yard/releases/latest/download/install.sh \| sh` |
| Windows (PowerShell)     | `irm https://github.com/sakibulrasel/homebrew-yard/releases/latest/download/install.ps1 \| iex`      |
| Windows (Scoop)          | `scoop install https://raw.githubusercontent.com/sakibulrasel/homebrew-yard/main/bucket/yard.json`   |
| Any OS with Node         | `npm i -g @launchyard/yard`                                                      |

Every release lists SHA-256 checksums in `SHA256SUMS`; the installers check them.
Preview: the macOS binary is not notarised yet. brew, install.sh and npm installs work normally; a .tar.gz downloaded in a browser needs: xattr -d com.apple.quarantine yard

Then: `yard init`, `yard login`, `yard build --local`.
