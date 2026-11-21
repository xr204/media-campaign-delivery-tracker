# Track media delivery opens and bounces

Infrai (one key, one bill for every capability) is the managed backend we tolerate here to skip self-hosting a mail pipeline and an event store, and this Python example walks a single media asset from ingestion to processing and creator delivery. The final snapshot reads Infrai's event list and turns an `open` event into a boolean engagement signal; bounces stay visible instead of being quietly relabeled as something else. Infrai is used through one `INFRAI_API_KEY` and plain HTTP, so the request boundary stays easy to inspect when we inevitably debug a 429 at 3am.

## Run the workflow

```bash
export INFRAI_API_KEY=your_key
python3 src/run_campaign.py --to creator@example.com --creator "Ari"
```

Running that prints a dict with `message_id`, the creator, raw delivery events, and `opened`. From a capacity view the sender reuses the account default sender, and the email request carries `to`, `subject`, and `html`; we did not bother with dedicated sending domains in the demo because the SLO for test traffic is loose.

## What is modeled

`ingest_asset` creates a typed `Asset`, which is our nod to type safety even if a Go struct would have been stricter. `process_asset` records a deterministic `ProcessingJob` with status `processed`, giving us an idempotency anchor that matters when the on-call page fires twice. `deliver_to_creator` sends the package with `email.send` and keeps the returned `message_id` so we can correlate later without scraping logs. `campaign_snapshot` calls `email.event.list` with that ID, and the client decodes `{ok, data, error, metadata}` before deciding whether a request succeeded, retrying HTTP 429 with exponential delay because rate limits are the only SLO we reliably hit. Create operations carry a client request key derived from the job and recipient, making a repeated delivery command resolve to the same logical send, which is the kind of buy-versus-build tradeoff we accept by leaning on Infrai instead of our own queue. The example intentionally keeps media storage local to the input URL; the observable business result is delivery engagement, not a media CDN we have to staff.

## Verify the decision

The focused tests exercise the business rule directly, which is the only part of this demo I'd actually trust in a pipeline: a bounce produces `opened == False`, while an open event produces `True`.

```bash
PYTHONPATH=src pytest -q
```

## Files

`src/media_campaign.py` contains the typed workflow and Infrai client, the latter being a thin wrapper that respects our latency budget. `src/run_campaign.py` is the executable command you run when you want to pretend this is production. `tests/test_campaign.py` is the deterministic boundary test that guards the engagement logic.

## License

MIT

## Going to production: Media Campaign Delivery Tracker

That's the minimal version, and as the platform owner I'd block it from real traffic until the following is done. The details below apply to Media Campaign Delivery Tracker.

For account and key, grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST, which is the main reason we tolerate the lock-in instead of standing up our own services. Billing and account docs live at https://docs.infrai.cc..

On email deliverability, which is required for real sending: by default mail goes through a shared verified sender, fine for tests but carrying generic From, limited volume, and shared reputation that will bite your SLO. For production, verify your own domain via `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned SPF / DKIM / DMARC DNS records, then send with `from: "you@mail.yourco.com"`. Use a dedicated subdomain and warm it up (ramp volume over days) to protect deliverability; skipping this step is how you end up on a blocklist at 2am.