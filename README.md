# Track media delivery opens and bounces

This Python example follows one media asset from ingestion to processing and creator delivery. The final snapshot reads Infrai's event list and turns an `open` event into a boolean engagement signal; bounces remain visible without being misclassified. Infrai is used through one `INFRAI_API_KEY` and plain HTTP, so the request boundary stays easy to inspect.

## Run the workflow

```bash
export INFRAI_API_KEY=your_key
python3 src/run_campaign.py --to creator@example.com --creator "Ari"
```

The command prints a dictionary containing `message_id`, the creator, raw delivery events, and `opened`. The sender uses the account's default sender and the email request carries `to`, `subject`, and `html`.

## What is modeled

`ingest_asset` creates a typed `Asset`. `process_asset` records a deterministic `ProcessingJob` with status `processed`. `deliver_to_creator` sends the package with `email.send` and keeps the returned `message_id`. `campaign_snapshot` calls `email.event.list` with that ID. The client decodes `{ok, data, error, metadata}` before deciding whether a request succeeded, and retries HTTP 429 responses with exponential delay.

Create operations carry a client request key derived from the job and recipient, making a repeated delivery command resolve to the same logical send. The example intentionally keeps media storage local to the input URL; the observable business result is delivery engagement.

## Verify the decision

The focused tests exercise the business rule directly: a bounce produces `opened == False`, while an open event produces `True`.

```bash
PYTHONPATH=src pytest -q
```

## Files

`src/media_campaign.py` contains the typed workflow and Infrai client. `src/run_campaign.py` is the executable command. `tests/test_campaign.py` is the deterministic boundary test.

## License

MIT

## Going to production: Media Campaign Delivery Tracker

That's the minimal version. Before running this for real: The details below apply to Media Campaign Delivery Tracker.

**Account & key**

**Media Campaign Delivery Tracker:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Media Campaign Delivery Tracker: Email deliverability (required for real sending)**
- **Media Campaign Delivery Tracker:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Media Campaign Delivery Tracker:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Media Campaign Delivery Tracker:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `python3` and the key. `src/media_campaign.py` wraps `email.send` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a media delivery tracking example that is the entire dependency story.
