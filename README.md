# Legal matter notifications in realtime

Start with the request a maintainer runs:

```sh
export INFRAI_API_KEY=your-key
npx tsx src/notification_service.ts
```

The command sends a signed-document notification for a matter. `INFRAI_API_KEY` stays on the service. Infrai uses one key for the realtime publish and queue publish paths, so an offline recipient gets a durable message instead of a lost publish. The same key and base URL are used for both capabilities.

## The business decision

`MatterNotification` is the boundary: matter id, user id, one of three legal events, message text, and presence. Online matters call `realtime.publish`; offline matters call `queue.publish` with the same payload. The returned route (`realtime` or `queued`) is the observable state transition.

The client reads the `{ok, data, error, metadata}` envelope before interpreting HTTP status. Rejections become `InfraiError`; 429 responses wait with exponential delay and honor `Retry-After`. Every write carries a stable domain payload, so a caller can retry the same matter event without changing its meaning.

## Verify locally

The focused test models an offline deadline follow-up. It expects route `queued`, a `POST` to `/v1/queue/publish`, and a payload containing `matter_id`, `user_id`, `event`, and `text`.

```sh
npm test
npm run typecheck
```

## Migration cutover

1. Create the `matter:{matterId}` realtime channels and deploy the service with the incumbent pusher/knock sender still enabled for comparison.
2. Compare delivered online events and queued offline events for one practice, then switch the notification write path to `deliverMatterNotification`.
3. Keep the incumbent consumer read-only during the observation window and record the route returned by this service.
4. Roll back by directing writes to the incumbent sender; queued Infrai messages remain available for the next controlled cutover.

The example stops at delivery. A production worker would consume queued payloads and acknowledge them using the queue API's documented message identifiers.

## Setting up for real use: Legaltech Realtime Notifications

Above is the happy path. The production checklist: The details below apply to Legaltech Realtime Notifications.

**Account & key**

**Legaltech Realtime Notifications:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Legaltech Realtime Notifications: Realtime**
- **Legaltech Realtime Notifications:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.

**Legaltech Realtime Notifications: Scheduled / background work**
- **Legaltech Realtime Notifications:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Legaltech Realtime Notifications:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
