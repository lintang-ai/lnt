# Terminal

```sh
lnt review
```

reviews the branch you are on since it left the default branch, committed or not, and prints what
it found. Lintang reads the repository and never changes it. A review is one model request.

## Options

| Option | What it does |
|---|---|
| `--repo <path>` | The checkout to review. Default `.`. |
| `--base <ref>` | Review the commits since the merge base of `<ref>` and `HEAD`. |
| `--head <ref>` | The head ref. It must be what is checked out. Needs `--base`. |
| `--diff <file>` | Review a unified diff from a file, or from stdin with `-`, instead of asking git. |
| `--locale en\|id` | Language of the findings and the summary. Default `en`. |
| `--output text\|jsonl` | Human text, or one JSON object per line. Default `text`. |
| `--fail-on <severity>` | Exit with status 1 when a finding is at least `low`, `medium`, `high` or `critical`. |
| `--title`, `--description` | Context for the reviewer. Both are treated as untrusted text. |
| `-q`, `--quiet` | Do not print progress to stderr. |

Other commands: `lnt login` signs in in your browser and stores the key, `lnt logout` removes it.

## In CI

```sh
git diff origin/main...HEAD | lnt review --diff - --output jsonl --fail-on high --quiet
```

The job fails when a finding is `high` or worse. Set `ONDE_API_KEY` as a secret in your CI
provider; there is no browser to sign in with. Check findings before you act on them: a reviewer
can be wrong.
