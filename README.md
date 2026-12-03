# nmk-website

Source for [nmk.wtf](https://nmk.wtf). Plain static files, served by a Cloudflare Worker
(`nmk-website`) with static assets. Config is in `wrangler.jsonc`; `.assetsignore` keeps
repo-only files (README, CNAME, wrangler config) from being served.

Deploy after changing anything:

```sh
npx wrangler deploy
```

The bsky recap at [recap.nmk.wtf](https://recap.nmk.wtf) is a separate Worker (`bsky-recap`).
