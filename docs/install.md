# Install

`lnt` is one static binary. Builds: macOS (Apple silicon, Intel), Linux (x64, arm64) and Windows
(x64, arm64). The command is `lnt` everywhere.

| Channel | Command |
|---|---|
| Homebrew | `brew install lintang-ai/tap/lnt` |
| npm | `npm install -g @lintang-ai/lnt` |
| PyPI | `pipx install lintang-cli` or `uv tool install lintang-cli` |
| .NET tool | `dotnet tool install -g Lintang.Cli` |
| Scoop | `scoop bucket add lintang https://github.com/lintang-ai/scoop-bucket` then `scoop install lnt` |
| winget | `winget install Lintang.Cli`, once Microsoft accepts the first submission |
| Archive | [releases](https://github.com/lintang-ai/lnt/releases), with `checksums.txt` |

The package is `lintang-cli` on PyPI because `lintang` there belongs to someone else. There is no
crates.io release.

## Archives

Download the archive for your platform and check it against `checksums.txt` from the same release.

| Platform | Archive |
|---|---|
| macOS, Apple silicon | `lnt-darwin-arm64.tar.gz` |
| macOS, Intel | `lnt-darwin-x64.tar.gz` |
| Linux, x64 | `lnt-linux-x64.tar.gz` |
| Linux, arm64 | `lnt-linux-arm64.tar.gz` |
| Windows, x64 | `lnt-windows-x64.zip` |
| Windows, arm64 | `lnt-windows-arm64.zip` |

```sh
shasum -a 256 -c checksums.txt --ignore-missing
tar -xzf lnt-darwin-arm64.tar.gz
./lnt --version
```

Each archive holds `lnt`, `LICENSE` and `THIRD_PARTY_LICENSES.txt`.

## Next

`lnt login`, or set `ONDE_API_KEY`. See [configuration](configuration.md).
