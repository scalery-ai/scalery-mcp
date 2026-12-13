---
name: scalery-media-api
description: Research competitors' Meta ads, brands and funnels, and generate videos, images and audio, with Scalery's API (https://api.scalery.ai/v1). Use when asked to study a brand's or a market's ads, or to make a video, image, voice-over or music with Scalery, or to call its REST API or MCP server.
---

# Scalery API

One key for competitors' Meta ads, brands, market and funnels, the live Facebook Ad Library, and every video, image and audio model. Research reads spend the workspace's monthly credits; jobs are priced in dollars, and a failed job is never charged.

- REST: https://api.scalery.ai/v1, with `Authorization: Bearer $SCALERY_KEY`. Every endpoint: https://api.scalery.ai/v1/openapi.json
- MCP: https://api.scalery.ai/v1/mcp (sign in with OAuth, or send the key as a Bearer token)
- Keys: https://scalery.ai/api/keys · credits: https://scalery.ai/api/billing · every call, refused ones too: https://scalery.ai/api/requests

## Set up

When your user asks you to set up Scalery, add its MCP server to the agent you run in. It signs in with OAuth in the browser, so no key is needed:

- Claude Code: `claude mcp add --transport http scalery https://api.scalery.ai/v1/mcp`, then `/mcp` to sign in
- Codex: `codex mcp add scalery --url https://api.scalery.ai/v1/mcp`, which signs in; `codex mcp login scalery` only if it says login may be needed
- Hermes Agent: `hermes mcp add scalery --url https://api.scalery.ai/v1/mcp --auth oauth`, which signs in
- OpenClaw: `openclaw mcp set scalery '{"url":"https://api.scalery.ai/v1/mcp","transport":"streamable-http","auth":"oauth"}'`, then `openclaw mcp login scalery` and open the link it prints
- Every coding agent on your user's computer at once (Claude Code, Codex, Cursor, VS Code, Gemini CLI, opencode, Windsurf): `curl -fsSL https://scalery.ai/mcp/install.sh | sh`, then each signs in on first use
- Claude Duet and ChatGPT dots use the connectors of your user's Claude or ChatGPT account: add Scalery there
- Grok Bot: Connect apps › Add a custom connector, type HTTPS, URL https://api.scalery.ai/v1/mcp, then Authenticate
- Cursor, VS Code, Claude, ChatGPT and others: add a remote (Streamable HTTP) MCP server named `scalery` with the URL https://api.scalery.ai/v1/mcp, or have your user add it on https://scalery.ai/mcp

Then ask your user to approve the sign-in, and call a tool once to finish: https://scalery.ai/mcp turns green on the first call. Only a script or CI with no browser needs a key.

## Rules

1. Read the key from the environment (SCALERY_KEY). Never print it, log it or put it in code.
2. Quote before a job you have not run before (POST /v1/quote): it answers the price and the credits left.
3. Give settings as the model names them in GET /v1/models (seconds, aspect, voice, options.params). A job that gives a param runs only on a seller that sends it; leave out what your recipe does not set.
4. A model in GET /v1/models with retires_at stops taking jobs then: move to its replacement before that date. A retired model answers 410 model_retired with the model to use instead.
5. Send an Idempotency-Key with every POST /v1/jobs, so a retry after a timeout never starts and pays for a second job.
6. Poll GET /v1/jobs/{id}?wait=45 until status is succeeded, failed, rejected or expired. A failed job is never charged.
7. Start a failed job again only when its error.retryable is true, with a new Idempotency-Key (the same one answers the failed job); otherwise change the request or tell your user.
8. On 402 insufficient_credits, stop and give your user error.top_up_url: only a person can pay. Do not retry until they say they added credits.
9. On 403 api_key_expired, stop and tell your user: a teammate creates a new key on the API page. Do not retry with the same key.
10. On 429, the team hit a spend limit it set; tell your user, do not retry in a loop.
11. Quote error.request_id when you report a problem.

## Make a video

```sh
curl -s https://api.scalery.ai/v1/models                                                   # pick a model id and tier; no key needed
curl -s https://api.scalery.ai/v1/quote -H "Authorization: Bearer $SCALERY_KEY" \
  -H 'Content-Type: application/json' -d '{"model":"<id>","prompt":"A cat surfing at sunset"}'
curl -s https://api.scalery.ai/v1/jobs -H "Authorization: Bearer $SCALERY_KEY" -H "Idempotency-Key: $(uuidgen)" \
  -H 'Content-Type: application/json' -d '{"model":"<id>","prompt":"A cat surfing at sunset"}'
curl -s "https://api.scalery.ai/v1/jobs/<job id>?wait=45" -H "Authorization: Bearer $SCALERY_KEY"   # until status is final; output.url is the file
```

## Research ads

Each research call is a POST with a JSON body, except GET https://api.scalery.ai/v1/usage (the credits left). It takes the same fields as its MCP tool; https://api.scalery.ai/v1/openapi.json has each body:

- POST /v1/brands/search (MCP tool search_brands): search brands
- POST /v1/filters (MCP tool filters): list filters
- POST /v1/filters/values (MCP tool filter_values): filter values
- POST /v1/ads (MCP tool ads_library): ads library
- POST /v1/creatives/get (MCP tool creative): creative
- POST /v1/creatives/list (MCP tool creative_list): creative ads, texts or landings
- POST /v1/brands/get (MCP tool brand): brand
- POST /v1/brands/events (MCP tool brand_events): brand events
- POST /v1/overview (MCP tool overview): market overview
- POST /v1/funnels (MCP tool funnels): funnels library
- POST /v1/funnels/get (MCP tool funnel): funnel
- POST /v1/ad-library/advertisers (MCP tool find_advertiser): find an advertiser, live from Meta
- POST /v1/ad-library/advertiser-ads (MCP tool advertiser_ads): advertiser ads, live from Meta
- POST /v1/ad-library/ads (MCP tool search_ads): search ads, live from Meta
- POST /v1/ad-library/ad (MCP tool ad_details): ad details, live from Meta
- GET /v1/usage (MCP tool usage): usage

```bash
curl -s https://api.scalery.ai/v1/brands/search -H "Authorization: Bearer $SCALERY_KEY" -H 'Content-Type: application/json' -d '{"search":"calm"}'
```

A 202 with `"status":"collecting"` means Scalery is still collecting that brand's ads: call again after the `retry-after` seconds.

## Check videos

Bugbot checks a video for problems a viewer would see:

- GET /v1/bugbot (the checks), POST /v1/bugbot (run every check) and POST /v1/bugbot/{check} (run one): check a video for problems a viewer would see; GET /v1/bugbot/{check}/samples lists the samples of a check and POST /v1/bugbot/{check}/samples adds one (Bugbot must be on for the team)

## Out of credits

A 402 answers:

```json
{"error":{"code":"insufficient_credits","message":"…","top_up_url":"https://scalery.ai/api/billing?top_up=5","request_id":"req_…"}}
```

Show your user the `top_up_url` and wait. To ask for credits before a large batch, POST https://api.scalery.ai/v1/top-ups with `{"amount": <dollars>}`; it answers the link and the credits left.
