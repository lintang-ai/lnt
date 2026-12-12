# Configuration

## Sign in

```sh
lnt login      # opens your browser; the app's key is stored for you
lnt logout     # removes it
```

## API key

`lnt` runs on [Onde Inference](https://ondeinference.com). To skip the browser, set
`ONDE_API_KEY` to your app key in the form `app-id:app-secret`. It is read from the environment
and takes the place of a stored sign-in, which suits CI and editor settings.

## Model

Lintang runs on Onde cloud models only. Set `LINTANG_MODEL` to name another `onde-*` tier.

## Language

`lnt review --locale id` writes findings and the summary in Indonesian. The default is English.
