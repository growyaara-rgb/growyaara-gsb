# GrowYaara AI bridge

This is gemini-stealth-bridge with every GrowYaara fix already inside. Push this folder to your own
GitHub repo and deploy it anywhere: there is nothing to patch afterwards.

## What is changed (all already in the code)
- One shop = one Google login: the bot pins each request to the shop's own account (header `X-GSB-Account`),
  and only falls back to the pool when that account fails.
- An account that doesn't have the exact model asked for uses its own lightest model (no "cannot serve model").
- Finished pictures are always downloadable (no 502 when the account is cooling down), with one retry.
- `inline_media: true` on chat requests puts the picture INSIDE the answer (no second download through Cloudflare).
- `GET /v1/admin/accounts/<id>/cookies` gives an account's current Google cookies (the bot's Google listing work
  uses the same, always fresh, login).
- `docker-compose.yml` always BUILDS from this folder (never pulls the public image, which has none of the fixes).

## Deploy on Coolify
1. New resource > your GitHub repo with this folder > build pack **Docker Compose**.
2. Environment variables: copy `.env.example` and fill in the two keys.
3. Persistent storage: keep the `gsb-data` volume (all Google logins live there). Never delete it.
4. Domain: e.g. https://ai.growyaara.com > port 20133.

## Pictures and Cloudflare (504 / bad gateway)
Cloudflare cuts any request that takes longer than 100 seconds; a poster can take longer. Let the bot reach the
bridge directly, not through Cloudflare: in Coolify put the bot and the bridge on the same network
(Bridge > Settings > "Connect to predefined network") and set the bot's `GSB_URL` to `http://gemini-stealth-bridge:20133`.

Generated pictures are kept by the bridge in memory for a short time only (not on the volume). The bot saves every
finished picture to Cloudflare R2 when the R2_* settings are filled in, so nothing piles up on your server.
