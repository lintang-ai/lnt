# Editors

Editors that speak the [Agent Client Protocol](https://agentclientprotocol.com) (ACP) launch `lnt`
with piped stdio, which switches it to ACP mode. `--acp` forces that mode when stdin is a
terminal. In an editor, Lintang explores your checkout with read-only tools and never edits it.

## Zed

Add the agent to `settings.json`:

```json
{
  "agent_servers": {
    "Lintang": {
      "type": "custom",
      "command": "/absolute/path/to/lnt",
      "args": ["--acp"],
      "env": {
        "ONDE_API_KEY": "APP_ID:APP_SECRET"
      }
    }
  }
}
```

Find the path with `which lnt` (`where lnt` on Windows). Without a global install, use
`"command": "npx"` and `"args": ["-y", "@lintang-ai/lnt", "--acp"]`. The `env` block is optional
if you have already signed in with `lnt login`.

## Other ACP editors

Any ACP client works the same way: the command is `lnt` and the argument is `--acp`. Lintang is
not in the ACP registry yet; when it is, editors that read the registry will offer it directly.
