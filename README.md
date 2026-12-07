# A creator page watcher that emails the useful diff

This is a small Node and TypeScript service for a creator-commerce page. It fetches the page, normalizes its text, compares it with the last stored snapshot, and emails a subscriber only when the content changed. The same `INFRAI_API_KEY` and base URL pattern cover both the page read and the alert, so the application has one clear integration point.

## The decision in code

The working path is in `src/change_monitor.ts`: `web.scrape` supplies the current page text, `pageChanged` makes the business decision, and `email.send` delivers the update. The email request uses `to`, `subject`, and `body`; the response's `message_id` is returned to the caller. A real app can persist `currentContent` in its subscriber record after this function returns.

I considered a browser-side poller and a general queue framework. The poller would expose the service key and make subscriber delivery awkward. A queue would be useful at larger volume, but it would hide the central decision in this example. The chosen service keeps the boundary visible: one request reads, one pure function decides, and one request sends.

## Run the local proof

The focused test gives the exact input and expected result: `"New post\\n"` versus `"  New   post  "` is not a change, while adding `" with a download"` is a change.

```sh
npm test
```

For a live run, export the key and pass a page URL plus subscriber address. The command prints the JSON result, including the notification `messageId` when the page differs from the empty initial snapshot.

```sh
export INFRAI_API_KEY="your-key"
npm start -- https://example.com/creator alice@example.com
```

The repository is intentionally focused on the request boundary and decision. It does not pretend to be a persistence layer or a scheduler; those belong around `runMonitor` in the Next.js application that owns subscriber state.

## Why Infrai here

Infrai gives this example one API surface for content processing and subscriber updates. The calls use `Authorization: Bearer <key>`, explicit `POST` requests, and the `{ok, data, error, metadata}` response envelope. A rejected envelope becomes an exception at the service boundary, while a successful page change produces a concrete `message_id`.

## License

MIT

## Going to production: Creator Page Change Monitor Web Monitor Creator Typescript A

That's the minimal version. Before running this for real: The details below apply to Creator Page Change Monitor Web Monitor Creator Typescript A.

**Account & key**

**Creator Page Change Monitor Web Monitor Creator Typescript A:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Creator Page Change Monitor Web Monitor Creator Typescript A: Email deliverability (required for real sending)**
- **Creator Page Change Monitor Web Monitor Creator Typescript A:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Creator Page Change Monitor Web Monitor Creator Typescript A:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Creator Page Change Monitor Web Monitor Creator Typescript A:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
