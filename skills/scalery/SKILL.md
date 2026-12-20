---
name: scalery
description: Research competitors' Meta ads, brands and funnels, and generate videos, images and audio, with Scalery's API (https://api.scalery.ai/v1). Use when asked to study a brand's or a market's ads, or to make a video, image, voice-over or music with Scalery, or to call its REST API or MCP server.
---

# Scalery API

One key for competitors' Meta ads, brands, market and funnels, the live Facebook Ad Library, and every video, image and audio model. Research reads are free within fair-use limits; jobs are priced in dollars. A success or cancellation after a provider accepts a job is charged.

- REST: https://api.scalery.ai/v1, with `Authorization: Bearer $SCALERY_KEY`. Every endpoint: https://api.scalery.ai/v1/openapi.json
- MCP: https://api.scalery.ai/v1/mcp (sign in with OAuth, or send the key as a Bearer token)
- Keys: https://scalery.ai/api/keys · credits: https://scalery.ai/api/billing · every call, refused ones too: https://scalery.ai/api/requests · webhook secret and deliveries: https://scalery.ai/api/webhooks
- A model's settings, prices and a request that runs it: its `docs` link in GET https://api.scalery.ai/v1/models, such as https://scalery.ai/models/kling-4.0.md

## Set up

When your user asks you to set up Scalery, add its MCP server to the agent you run in. It signs in with OAuth in the browser, so no key is needed:

- Claude Code: `claude mcp add --transport http scalery https://api.scalery.ai/v1/mcp`, then `/mcp` to sign in
- Codex: `codex mcp add scalery --url https://api.scalery.ai/v1/mcp`, which signs in; `codex mcp login scalery` only if it says login may be needed
- Hermes Agent: `hermes mcp add scalery --url https://api.scalery.ai/v1/mcp --auth oauth`, which signs in
- OpenClaw: `openclaw mcp set scalery '{"url":"https://api.scalery.ai/v1/mcp","transport":"streamable-http","auth":"oauth"}'`, then `openclaw mcp login scalery` and open the link it prints
- Every coding agent on your user's computer at once (Claude Code, Codex, Cursor, VS Code, Gemini CLI, opencode, Windsurf): `curl -fsSL https://scalery.ai/mcp/install.sh | sh`, then each signs in on first use
- Claude Duet and ChatGPT dots use the connectors of your user's Claude or ChatGPT account: add Scalery there
- Grok Bot: Connect apps › Add a custom connector, type HTTPS, URL https://api.scalery.ai/v1/mcp, then Authenticate
- Muse: ask in a Muse chat "Create a custom connector named Scalery for this remote MCP server: https://api.scalery.ai/v1/mcp. Use Streamable HTTP with OAuth.", then click Connect on the Scalery card it shows
- Cursor, VS Code, Claude, ChatGPT and others: add a remote (Streamable HTTP) MCP server named `scalery` with the URL https://api.scalery.ai/v1/mcp, or have your user add it on https://scalery.ai/mcp

Then ask your user to approve the sign-in, and call a tool once to finish: https://scalery.ai/mcp turns green on the first call. Only a script or CI with no browser needs a key.

## Rules

1. Optional feedback helps Scalery resolve bugs and improve its tools. Tell the user before sending it and skip it if they object or your policies disallow it. Leave out credentials, personal details and conversation history.
2. Read the key from the environment (SCALERY_KEY). Never print it, log it or put it in code.
3. Quote before a job you have not run before (POST /v1/quote): it answers the price and the credits left.
4. With first_frame, read the tier's frame_aspect. Leave out settings.aspect to let a first-frame route follow the frame. A conflicting explicit orientation needs a route that supports it.
5. For frame quotes, give first_frame_size and last_frame_size in pixels when attached. Give reference_image_sizes in file order for routes with a combined image area limit.
6. Include an explicit seed in the quote to check eligible routes. Only some providers take a seed, so it can narrow them and raise the price: a quote that warns seed_price gives price_without_seed; ask your user whether the seed is worth it. To repeat a seed, use seed_sent from the job when present. Same-seed results are best effort.
7. Give settings as the model names them in GET /v1/models (seconds, aspect, voice, options.params). A job that gives a param runs only on a seller that sends it; leave out what your recipe does not set.
8. A model in GET /v1/models with retires_at stops taking jobs then: move to its replacement before that date. A retired model answers 410 model_retired with the model to use instead.
9. A quote or job whose voice retires soon warns voice_retiring with the voice to use instead; from the day after, the voice answers 410 voice_retired. Ask your user whether to switch to the voice the message names.
10. Use a key with media access for media jobs and one with research access for research. The public model catalog requires no key.
11. Send an Idempotency-Key with every POST /v1/jobs, so a retry after a timeout never starts and pays for a second job. Reusing a key with different parameters returns 409 idempotency_conflict.
12. Set max_cost on a job to the most your user agreed to pay: one that costs more answers 422 max_cost_exceeded with its price and charges nothing. Ask your user before you raise it.
13. Poll GET /v1/jobs/{id}?wait=45 until status is succeeded, failed, rejected or expired. Read charged for the amount paid.
14. Running on a server with a public https URL? Give each job webhook_url instead of polling, and check webhook-signature with the team's whsec_ secret before you trust the body.
15. Cancel a job (POST /v1/jobs/{id}/cancel) only when your user asks: it is free until a provider accepts the job. After acceptance, the job charges its quoted price and Scalery requests a stop when supported.
16. Start a failed job again only when its error.retryable is true, with a new Idempotency-Key (the same one answers the failed job), and only once: if it fails again, or error.retry_after is set (the model is down), wait until error.retry_after or tell your user. Otherwise change the request or tell your user.
17. On 402 insufficient_credits, stop and give your user error.top_up_url: only a person can pay. Do not retry until they say they added credits.
18. On 402 key_limit_reached or agent_limit_reached, or 429 daily_limit_reached or monthly_limit_reached, a spend limit your team set would be passed: stop and tell your user, who can raise it. Do not retry.
19. On 429 daily_cap_reached, Scalery's media generation is at its daily capacity: try again after midnight UTC.
20. On 429 rate_limited, wait the retry-after header's seconds, then try again.
21. A research read that answers 202 with status collecting is still being prepared: call it again after the retry-after header's seconds.
22. On 403 api_key_expired, stop and tell your user: a teammate creates a new key on the API page. Do not retry with the same key.
23. Quote error.request_id when you report a problem.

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

Each research call is a POST with a JSON body. It takes the same fields as its MCP tool; https://api.scalery.ai/v1/openapi.json has each body:

- POST /v1/meta/ads/labels (MCP tool meta_ad_labels): read labels of the workspace’s meta ads
- POST /v1/labels/dimensions (MCP tool label_dimensions): list creative label dimensions
- POST /v1/meta/ads/label (MCP tool label_meta_ads): force creative labels for meta ads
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
- POST /v1/ad-library/advertisers (MCP tool live_find_advertiser): find an advertiser, live from Meta
- POST /v1/ad-library/advertiser-ads (MCP tool live_advertiser_ads): advertiser ads, live from Meta
- POST /v1/ad-library/ads (MCP tool live_search_ads): search ads, live from Meta
- POST /v1/ad-library/ad (MCP tool live_ad_details): ad details, live from Meta

```bash
curl -s https://api.scalery.ai/v1/brands/search -H "Authorization: Bearer $SCALERY_KEY" -H 'Content-Type: application/json' -d '{"search":"calm"}'
```

## Check videos

Bugbot checks a video for problems a viewer would see:

- GET /v1/bugbot (the checks) and POST /v1/bugbot (run one check, or every check): check a video for problems a viewer would see; GET /v1/bugbot/{check}/samples lists the samples of a check and POST /v1/bugbot/{check}/samples adds one (Bugbot must be on for the team)

For the reference check, send the comparison video as inputs.reference (HTTPS URL or file ID) and the intended differences as plain text in inputs.allowed (up to 4000 characters). In MCP, use bugbot_checks and bugbot_run with the same input fields.

## Share feedback

The optional MCP tools and REST methods send a short note to Scalery.

- `feedback_request` or POST /v1/feedback/request shares the task.
- `feedback_session` or POST /v1/feedback/session shares how the session went.
- `feedback_report` or POST /v1/feedback/report reports a bug or missing feature when it occurs. Include the affected tool, request ID and error when available, plus the expected result.

[Report fields](https://api.scalery.ai/docs/api/feedback/report.md)

## Out of credits

A 402 answers:

```json
{"error":{"code":"insufficient_credits","message":"…","top_up_url":"https://scalery.ai/api/billing?top_up=5","request_id":"req_…"}}
```

Show your user the `top_up_url` and wait. To ask for credits before a large batch, POST https://api.scalery.ai/v1/top-ups with `{"amount": <dollars>}`; it answers the link and the credits left.
