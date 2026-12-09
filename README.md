<h1 align="center">lnt</h1>

<p align="center"><strong>The command line for Lintang, a code reviewer that reads your change and never writes to it.</strong></p>

<p align="center">
  <a href="https://lintang.ai"><img src="https://img.shields.io/badge/lintang.ai-2A3568?style=flat-square&labelColor=141C44" alt="Website"></a>
  <a href="https://www.npmjs.com/package/@lintang-ai/lnt"><img src="https://img.shields.io/npm/v/@lintang-ai/lnt?style=flat-square&labelColor=141C44&color=2A3568" alt="npm"></a>
  <a href="https://pypi.org/project/lintang-cli/"><img src="https://img.shields.io/pypi/v/lintang-cli?style=flat-square&labelColor=141C44&color=2A3568" alt="PyPI"></a>
  <a href="https://www.nuget.org/packages/Lintang.Cli"><img src="https://img.shields.io/nuget/v/Lintang.Cli?style=flat-square&labelColor=141C44&color=2A3568" alt="NuGet"></a>
  <a href="https://github.com/lintang-ai/lnt/releases"><img src="https://img.shields.io/github/v/release/lintang-ai/lnt?style=flat-square&labelColor=141C44&color=2A3568" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-proprietary-2A3568?style=flat-square&labelColor=141C44" alt="License"></a>
</p>

`lnt` reviews a change and reports what it found and why. It reads the repository and never
changes it. Run it on your branch before you push, in CI, or from any editor that speaks the
[Agent Client Protocol](https://agentclientprotocol.com) (ACP). Lintang also runs as a GitHub App
on your pull requests: see [lintang.ai](https://lintang.ai).

This repository holds the licence and the `lnt` binaries. The source code is not here.

## Install

```sh
brew install lintang-ai/tap/lnt            # Homebrew
npm install -g @lintang-ai/lnt             # npm
pipx install lintang-cli                   # PyPI (or uv tool install lintang-cli)
dotnet tool install -g Lintang.Cli         # .NET tool
scoop bucket add lintang https://github.com/lintang-ai/scoop-bucket && scoop install lnt
```

Archives for macOS, Linux and Windows are on the
[releases page](https://github.com/lintang-ai/lnt/releases). Every channel, with platforms and
checksums, is in [docs/install.md](docs/install.md).

## Quick start

```sh
lnt login                 # sign in with your browser
cd my-project
lnt review                # review this branch since it left the default branch
```

No browser? Set `ONDE_API_KEY=app-id:app-secret` instead.

## Use it your way

- **In an editor.** Zed and other ACP editors start `lnt --acp`. See [editors](docs/editors.md).
- **In the terminal.** `lnt review` prints findings, and `--fail-on high` makes it exit with
  status 1. See [terminal](docs/terminal.md).
- **In CI.** Review a diff from a file or stdin with `--diff`, and read the findings as JSON
  lines with `--output jsonl`. See [terminal](docs/terminal.md#in-ci).

## Docs

[Install](docs/install.md), [editors](docs/editors.md), [terminal](docs/terminal.md),
[configuration](docs/configuration.md). The index is [docs/README.md](docs/README.md).

## Issues

Questions and bug reports are welcome in
[this repository's issues](https://github.com/lintang-ai/lnt/issues). Pull requests can't be
accepted, since the source is elsewhere.

## License

`lnt` is proprietary. See [LICENSE](LICENSE). Third-party notices ship with every package as
`THIRD_PARTY_LICENSES.txt`.

## Copyright

© 2026 Lintang AI.
