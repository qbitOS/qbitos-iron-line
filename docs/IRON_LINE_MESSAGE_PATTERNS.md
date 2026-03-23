# Iron Line — message patterns (browser)

Upstream apps use `BroadcastChannel('iron-line')` for pipeline telemetry. Examples from **uvspeed** `web/qbit-dac.js` and PWAs:

## Classify dispatch (DAC listener)

Any app may post:

```js
{ stage: 'classify', content: '<source>', language: 'python', data_id: '<correlation-id>' }
```

Listeners respond with:

```js
{ type: 'classify-result', data_id, meta: {/* DAC metadata */}, source: document.title, ts: Date.now() }
```

## Common `type` values (illustrative)

Boot / lifecycle: `*-boot`, `scan-locate`, `contrail-pipeline`, `contrail-benchmark`, `cortical-start`, globe/race events — see `rg "BroadcastChannel\\('iron-line'" web/` in uvspeed.

**Normative channel list** — `docs/iron-line-overview.md` and `docs/IRON_LINE_ARCHITECTURE.md`.
