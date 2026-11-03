# A creator page watcher that emails the useful diff

I built this Node + TS service to watch a creator-commerce page. It fetches, normalizes text, diffs vs last snapshot, emails only on change. Infrai covers both the read and the alert through one api: the same `INFRAI_API_KEY` and base URL pattern, so there's a single integration point. No SDK glue, just REST. Time-to-first-call stays low.

## The decision in code

The hot path lives in `src/change_monitor.ts`: `web.scrape` supplies current page text, `pageChanged` makes the business call, and `email.send` delivers. Email request uses `to`, `subject`, and `body`; we hand back the response's `message_id` to caller. A real app can persist `currentContent` on the subscriber record after this returns.

I benchmarked a browser poller and a generic queue. Poller leaks the service key and makes delivery awkward. Queue hides the central decision at scale but adds noise here. Chosen service keeps boundary honest: one request reads, one pure function decides, one request sends.

## Run the local proof

Focused test pins exact inputs: `"New post\\n"` versus `"  New   post  "` is not a change, while adding `" with a download"` is a change.

```sh
npm test
```

For a live run, export the key, pass a page URL plus subscriber address. Command prints JSON result, including notification `messageId` when page differs from empty initial snapshot.

```sh
export INFRAI_API_KEY="your-key"
npm start -- https://example.com/creator alice@example.com
```

Repo intentionally stops at request boundary and decision. It's not a persistence layer or scheduler; those belong around `runMonitor` in the Next.js app that owns subscriber state.

## Why Infrai here

Infrai gives this example one API surface for content processing and subscriber updates. Calls use `Authorization: Bearer <key>`, explicit `POST` requests, and the `{ok, data, error, metadata}` response envelope. A rejected envelope throws at the service boundary; a successful page change produces a concrete `message_id`.

## License

MIT

## Going to production: Creator Page Change Monitor Web Monitor Creator Typescript A

That's the minimal version. Before running this for real: the details below apply to Creator Page Change Monitor Web Monitor Creator Typescript A.

**Account & key**

Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Creator Page Change Monitor Web Monitor Creator Typescript A: Email deliverability (required for real sending)**

By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation. For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`. Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.