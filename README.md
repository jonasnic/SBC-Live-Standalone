# SBC Live Standalone

Standalone Home Assistant Lovelace card based on `slider-button-card`, with:

- live updates while dragging
- hover protection (requires active click/touch drag)
- Zigbee-friendly throttling

## Card Type

`custom:sbc-live-standalone`

## File

`sbc-live-standalone.js`

## Manual Install

1. Copy `sbc-live-standalone.js` into your Home Assistant `config/www/` folder.
2. Add this Lovelace resource:

```yaml
url: /local/sbc-live-standalone.js
resource_type: module
```

3. Use the card in dashboard YAML:

```yaml
type: custom:sbc-live-standalone
entity: light.your_light
name: Live Dimmer
```

## Throttle (Zigbee)

The default send interval is `120 ms`.

In the JS file, search for:

`LIVE_MIN_INTERVAL_MS = 120`

Adjust if needed:

- `80-100` ms: smoother, more traffic
- `120-150` ms: balanced
- `200` ms: lighter traffic

## Notes

- This standalone build does not require installing the original `slider-button-card`.
- Derived from `custom-cards/slider-button-card` (MIT).
-   https://github.com/mattieha/slider-button-card
