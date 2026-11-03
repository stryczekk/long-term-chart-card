<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/icon-dark.png">
    <img src="docs/icon.png" width="96" height="96" alt="">
  </picture>
</p>

# Long-term Chart Card

[![hacs][hacs-badge]][hacs] [![Validate][validate-badge]][validate] [![Buy Me a Coffee][bmc-badge]][bmc]

![Long-term Chart Card: temperatures and humidity on two aligned axes](docs/screenshot.png)

A Lovelace chart for **weeks, months and years** of data — from Home
Assistant **long-term statistics** (no extra software), or from
**InfluxDB** through the [InfluxDB Proxy][proxy] integration.

- **Long-term statistics out of the box** — Home Assistant keeps hourly
  mean/min/max forever for every numeric entity with a `state_class`. This
  card reads them directly; nothing else to install.
- **min/max band** under every line, so you see the spread, not only the average
- optional **gradient fill** under a line, for the whole card or one series
- optional **min / avg / max table** for the selected period
- **two Y axes** — e.g. temperature on the left, humidity on the right —
  with the **grids aligned**, so there is one set of grid lines, not two
- **period buttons** (24 h, 7 days, 30 days, 3 months, 6 months, 1 year by default)
- **tooltip** snapped to real samples, hover dots, live values in the legend
- **click the legend** to hide a series — the scale adapts to what is left
- **readable grid**: round steps (22, 24, 26 — not 21.7, 23.4), optional
  step floors so a quiet day does not look like a storm
- works on a phone: tap to see values, the tooltip stays for a few seconds
- follows your Home Assistant language (English, Polish, German) and number format
- **works remotely** — the card only ever talks to Home Assistant, never to
  a database directly

## Installation

### HACS (recommended)

Long-term Chart Card is in the HACS default store:

1. Open **HACS**, search for **Long-term Chart Card** and download it — or
   click the button to open it in HACS directly:

   [![Open your Home Assistant instance and open this repository inside HACS.][hacs-open-badge]][hacs-open]

2. Refresh the browser (the resource is added by HACS)

Not found? Your HACS may not have refreshed its list yet: add it as a custom
repository instead — HACS → ⋮ → **Custom repositories** →
`https://github.com/stryczekk/long-term-chart-card`, category **Dashboard**.

### Manual

Copy `long-term-chart-card.js` to `config/www/`, then add a resource
(**Settings → Dashboards → ⋮ → Resources**): URL
`/local/long-term-chart-card.js`, type **JavaScript module**.

## Examples

Temperatures from long-term statistics:

```yaml
type: custom:long-term-chart-card
title: Temperatures
entities:
  - sensor.living_room_temperature
  - sensor.bedroom_temperature
  - entity: sensor.outside_temperature
    name: Outside
```

Temperature and humidity on two axes, a calmer grid:

```yaml
type: custom:long-term-chart-card
title: Bedroom
days: 30
y_min_step: 0.5
y_min_intervals: 4
entities:
  - sensor.bedroom_temperature
  - entity: sensor.bedroom_humidity
    axis: right
```

Years of history from InfluxDB (needs the [InfluxDB Proxy][proxy] integration):

```yaml
type: custom:long-term-chart-card
title: Heating season
source: influx
days: 365
periods:
  - { days: 30 }
  - { days: 365 }
  - { days: 730, label: 2 years }
entities:
  - sensor.living_room_temperature
```

### Events — what was going on

Temperature with what moved it: bands while the heating ran or a window
was open, dashed lines for moments such as the doorbell. A thin lane at the
bottom keeps overlapping events apart; the tooltip and the legend say what
was active.

![Temperature with heating, a window and the doorbell](docs/events.png)

```yaml
type: custom:long-term-chart-card
title: Living room
entities:
  - sensor.living_room_temperature
events:
  - entity: climate.living_room
    attribute: hvac_action          # the state is just "heat" - what it does is here
    states: [heating]
  - binary_sensor.living_room_window  # active = anything but off/closed/idle/...
  - entity: cover.living_room_south
    states: [closed]                  # covers: closed is the interesting part
    name: Blinds down
  - event.doorbell                    # event, button, input_button, scene: a line per press
  - entity: sensor.living_room_humidity
    below: 40                         # numeric thresholds, as in a numeric_state trigger
    name: Dry air
```

Combinations ("the heater is on **and** the window is open") are one
template binary sensor in Home Assistant away; put that sensor in `events`.

## Options

| Option | Default | Description |
|---|---|---|
| `entities` | **required** | list of entity ids, or objects (see below) |
| `title` | — | card title |
| `source` | `statistics` | `statistics` (Home Assistant long-term statistics) or `influx` (InfluxDB Proxy) |
| `days` | second period button (7 with the default buttons) | period selected when the card loads |
| `periods` | 1, 7, 30, 90, 180, 365 days | buttons above the chart: `{ days, label }`, label optional |
| `show_range` | `true` | draw the min/max band |
| `band_opacity` | `0.12` | opacity of the min/max band, `0`–`1` (`0` draws no band) |
| `fill` | `false` | fill the area under every line with a gradient of its colour; per entity with `fill: true/false` |
| `fill_opacity` | `0.35` | opacity of that fill at the line, fading to transparent at the bottom, `0`–`1` |
| `line_width` | `1.8` | line thickness, `0.5`–`8` |
| `height` | `220` | chart height in px, `80`–`1000`; the card takes more rows in a sections view |
| `show_stats` | `false` | a table under the legend: min, average and max of each visible series over the selected period (min/max from the band, i.e. the real extremes); hover a value to see when it happened |
| `show_legend` | `true` | the legend under the chart (values and click-to-hide) |
| `show_periods` | `true` | the period buttons; the chart stays on `days` |
| `decimals` | `1` | decimals in the legend and tooltip |
| `y_step` | automatic | force the grid step of the primary (left) axis; the right axis keeps its own round step on the same grid lines |
| `y_min_step` | — | never pick a finer step on the left axis |
| `y_min_step_right` | — | the same for the right axis |
| `y_min_intervals` | — | widen the range to at least this many grid intervals |
| `events` | — | list of entity ids, or objects (see below): bands while active, lines for moments |
| `event_opacity` | `0.15` | opacity of the event bands over the whole chart height, `0`–`1` (`0`: only the lanes at the bottom) |

Entity object:

| Key | Description |
|---|---|
| `entity` | entity id |
| `name` | label (default: friendly name) |
| `color` | a CSS colour: `#hex`, a name, `rgb()`/`hsl()` or `var(--…)`; anything else falls back to the palette of nine distinct hues |
| `axis` | `left` (default) or `right` |
| `fill` | fill under this line (overrides the card-wide `fill`) |

Event object:

| Key | Description |
|---|---|
| `entity` | entity id — any domain |
| `attribute` | use this attribute instead of the state, e.g. `hvac_action` of a `climate` entity |
| `states` | the values that count as active; default: anything but `off`, `closed`, `idle`, `not_home`, `standby`, `unavailable`, `unknown`, `none` |
| `above`, `below` | numeric thresholds instead of `states`: active while the value (state or `attribute`) is above and/or below them, as in a `numeric_state` trigger; non-numeric values are not active |
| `mode` | `band` (default) or `marker` (a line at every change); `event`, `button`, `input_button` and `scene` entities are markers by default |
| `name` | label (default: friendly name) |
| `color` | as for entities; default: the next palette colour after the series |

Bands closer than 2 pixels are joined, so a presence sensor that flips
every few minutes reads as one block over a week. Click an event in the
legend to hide it.

A taller card without the legend and the buttons, e.g. for a wall tablet:

```yaml
type: custom:long-term-chart-card
days: 30
height: 320
line_width: 2.5
band_opacity: 0.25
show_legend: false
show_periods: false
entities:
  - sensor.outside_temperature
```

## Where the data comes from

- **`source: statistics`** — `recorder/statistics_during_period`, 5-minute
  statistics for ranges up to 2 days (kept ~10 days), hourly beyond (kept
  forever). Only entities with a `state_class` have statistics.
- **`source: influx`** — `GET /api/influx_proxy/series`, served by the
  [InfluxDB Proxy][proxy] integration; aggregation step chosen for the range.

Events come from the same place: **`statistics`** — the recorder's history
(`history/history_during_period`), so as far back as the recorder keeps it
(10 days by default); **`influx`** — `GET /api/influx_proxy/states`, as far
back as InfluxDB goes. A text attribute is stored by the `influxdb`
integration as `<name>_str`; the card asks for both forms.

Data refreshes every 5 minutes, not on every state change.

## Development

```bash
node --test tests/          # unit tests of scales, formatting, translations
tests/browser/run.sh        # renders the card in headless Chromium and checks it
tests/browser/run.sh --shot # ...and refreshes docs/screenshot.png
```

The browser test feeds the card a fake `hass` with a real week of Home
Assistant statistics (`tests/browser/fixture.json`; the outdoor series is
cleaned of direct-sun spikes on the outdoor sensor) and checks lines, the
min/max band, both axes, the legend toggle, the tooltip, period switching,
locale formatting, the InfluxDB error paths, HTML injection through
`friendly_name`, units, names and colours, detach/re-attach, repeated
`setConfig`, out-of-order responses, wide right-axis ranges and single samples,
and events (bands, lanes, markers, legend, tooltip, both sources, a failed history call).
`tests/browser/run.sh --shot` also writes `docs/events.png` from made-up events.

## Support

Everything here is free and will stay free. If it saved you an evening of
tinkering, you can [buy me a coffee][bmc] ☕ — thank you!

## License

MIT

[proxy]: https://github.com/stryczekk/ha-influx-proxy
[hacs-open]: https://my.home-assistant.io/redirect/hacs_repository/?owner=stryczekk&repository=long-term-chart-card&category=plugin
[hacs-open-badge]: https://my.home-assistant.io/badges/hacs_repository.svg
[hacs]: https://hacs.xyz
[hacs-badge]: https://img.shields.io/badge/HACS-Default-41BDF5.svg
[validate]: https://github.com/stryczekk/long-term-chart-card/actions/workflows/validate.yml
[validate-badge]: https://github.com/stryczekk/long-term-chart-card/actions/workflows/validate.yml/badge.svg
[bmc]: https://buymeacoffee.com/stryczekk
[bmc-badge]: https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=black
