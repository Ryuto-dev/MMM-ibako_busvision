# MMM-ibako_busvision

A [MagicMirror²](https://magicmirror.builders/) module that reads **bus approach information**
from Ibaraki Kotsu's [Bus-Vision](https://mc.bus-vision.jp/ibako/view/searchStop.html) and shows
how many minutes until the next bus.

![screenshot](docs/screenshot.png)

*Left: `mode: "stop"` (approach information per bus stop) / right: `mode: "route"` (only
routes 52 and 50 passing Mito Station, merged into one list in time order)*

日本語のドキュメントは [README.ja.md](README.ja.md) を参照してください。

---

## Features

- **Correctly distinguishes "before departure" from "running"** — Bus-Vision reports different
  content before and after a bus leaves its first stop. The module detects both states and shows
  the scheduled time plus a "before departure" badge, or the scheduled/predicted time with the
  delay and the current position.
- **Route list mode (`mode: "route"`)** — merge several poles into a single time-ordered list,
  filtered to the routes you care about ("the next 52 and 50 through Mito Station").
- **Designed not to load the server** — minimum update interval, process-wide request
  serialisation, exponential backoff, ETag-based conditional GET, and shared results between
  instances. See [Scraping etiquette](#scraping-etiquette-server-load).
- **Timezone safe** — Bus-Vision only returns JST wall-clock times; the remaining minutes are
  still correct when MagicMirror runs in UTC (Docker, for example).
- **Zero dependencies** — only Node.js 18+ built-ins, so `npm install` is not needed.
- Japanese and English translation files included.

## About the data source

| Item | Detail |
| --- | --- |
| Endpoint | `https://mc.bus-vision.jp/ibako/view/approachSpecifiedStop.html` |
| Official site | <https://mc.bus-vision.jp/ibako/view/searchStop.html> |
| Provider | Ibaraki Kotsu Co., Ltd. (茨城交通株式会社) |
| API key | **Not needed** (public HTML is scraped) |
| Official API | None (HTML scraping only) |
| Usage limits | No explicit rate limit is published. **This module enforces at least 30 seconds between requests on its own.** |

> **Note**
> This module works by scraping HTML, not through an official API. Ibaraki Kotsu tolerates
> scraping, but only on the understanding that **it does not put load on the server**. Do not set
> `updateInterval` too low (the floor is 30 seconds, 60 seconds or more is recommended in
> practice). If the site's HTML changes, the display may break.

## Installation

```bash
cd ~/MagicMirror/modules
git clone https://github.com/Ryuto-dev/MMM-ibako_busvision.git
```

There are no external packages, so `npm install` is not needed. Restart MagicMirror.

## Finding the stop codes (`stopCd` / `poleCd`)

### Method 1: read them from the Bus-Vision URL

1. Search for the stop at <https://mc.bus-vision.jp/ibako/view/searchStop.html>
2. Open "通過全車両接近表示" (approach of all buses)
3. Use the parameters from the URL as they are

```
https://mc.bus-vision.jp/ibako/view/approachSpecifiedStop.html?stopCdSpecified=345&poleCdSpecified=1&lang=0
                                                                              ^^^                ^
                                                                          stopCd: 345      poleCd: 1
```

`poleCd` is the number of the platform (のりば). The same stop has different codes for each
direction and platform.

### Method 2: use the bundled search tool

```bash
cd ~/MagicMirror/modules/MMM-ibako_busvision
node tools/find-stop.js 東前団地 --check
```

With `--check` the tool also verifies that each platform actually returns approach information,
and prints the result ready to paste into `config.js`. (It throttles requests to one every
0.8 seconds.)

## Configuration

### Minimal configuration

```js
{
  module: "MMM-ibako_busvision",
  position: "top_left",
  config: {
    stops: [
      { stopCd: 345, poleCd: 1, label: "東前団地西（上り）" }
    ],
    updateInterval: 60
  }
}
```

### Route list mode (`mode: "route"`)

List "the next 52 and 50 passing Mito Station (north exit)" in time order:

```js
{
  module: "MMM-ibako_busvision",
  position: "top_right",
  config: {
    mode: "route",
    routes: ["52", "50"],
    stops: [
      { stopCd: 51, poleCd: 3 },
      { stopCd: 51, poleCd: 7 }
    ],
    maxEntries: 6,
    showOriginPole: true,   // show which platform each bus departs from
    updateInterval: 60
  }
}
```

At Mito Station (north exit) routes 50 and 52 appear on **both platform 3 and platform 7**, so
both are listed in `stops`. Duplicate departures are removed automatically and everything is
sorted by time.

### Options

#### Display mode

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | string | `"stop"` | `"stop"`: one section per bus stop / `"route"`: one list merged across poles and filtered by route |
| `routes` | array | `[]` | Route numbers shown in `mode: "route"`. Strings and numbers may be mixed (`["52", "50"]`, `[52, 50]`). An empty array means all routes |
| `filterRoutes` | boolean | `true` | `false` disables filtering by `routes` |
| `title` | string | `null` | Heading for `mode: "route"`. `null` builds it from the stop names and route numbers |
| `showOriginPole` | boolean | `false` | In `mode: "route"`, show which stop / platform each bus departs from |

#### Stops and refresh

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `stops` | array | `[]` | Stops to show, `[{ stopCd, poleCd, label }]`. Without `label` the site's name is used |
| `updateInterval` | number | `60` | Refresh interval in seconds. **Values below 30 are raised to 30** |
| `maxEntries` | number | `3` | Number of departures shown: per stop in `mode: "stop"`, for the whole list in `mode: "route"` |
| `maxMinutes` | number | `0` | Hide departures further away than this many minutes (`0` = no limit) |
| `keepPastMinutes` | number | `1` | How many minutes a departure stays visible after its time |
| `showBeforeDeparture` | boolean | `true` | Also show buses that have not left their first stop. `false` shows running buses only |

#### Display content

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `timeFormat` | string | `"both"` | `"relative"` (in 12 min) / `"absolute"` (13:54) / `"both"` |
| `highlightWithinMinutes` | number | `5` | Highlight departures this many minutes away or sooner |
| `showHeaderPerStop` | boolean | `true` | Heading with the stop name |
| `showRouteNumber` | boolean | `true` | Route number badge |
| `showDestination` | boolean | `true` | Destination |
| `showRouteName` | boolean | `false` | Route name (via). Hidden by default because it is long |
| `showDelay` | boolean | `true` | Delay / on-time indicator |
| `showLocation` | boolean | `true` | Current position (running) / first stop (before departure) |
| `showUpdateTime` | boolean | `true` | Time of the last refresh |
| `showNotice` | boolean | `false` | Notices from the Bus-Vision site |
| `showErrors` | boolean | `true` | Show fetch errors on screen |
| `tickAnimation` | boolean | `true` | Recompute the remaining minutes every second (no server access) |
| `compact` | boolean | `false` | Drop secondary information to save width (for side columns) |

## "Before departure" versus "running"

Bus-Vision reports different information before and after a bus leaves its first stop. The
module detects this and switches the display.

| | Before departure | Running |
| --- | --- | --- |
| State on the site | `発車前` | `ほぼ定刻` / `約 N 分遅れ` |
| Time | scheduled time only (`13:54`) | scheduled + predicted (`定刻13:13（予測13:24）`) |
| Position | "〇〇 をまだ発車していません" | "〇〇（N個前）" |
| Delay | unknown (not confirmed) | shown in minutes |
| Shown by the module | muted colours + `発車前` badge | normal colours + delay badge, scheduled time struck through |

So "in N minutes" for a bus that has not departed is only an estimate from the timetable and the
real arrival may differ. For running buses the predicted time is used, which is more accurate.

## Scraping etiquette (server load)

So as not to load Ibaraki Kotsu's server, the module implements:

1. **Minimum update interval** — an `updateInterval` below 30 seconds is raised to 30 (so a
   misconfiguration cannot hit the site every second)
2. **Process-wide request serialisation** — concurrent requests are impossible and at least
   1.2 seconds are left between any two requests
3. **Shared results** — several module instances looking at the same `stopCd:poleCd` cause only
   one fetch
4. **Conditional GET** — `ETag` / `If-None-Match`; when nothing changed the site answers `304`
   and no body is transferred
5. **Exponential backoff** — on failure the interval doubles (up to 10 minutes), so an outage is
   not hammered
6. **Startup stagger** — initial fetches for several stops are spaced 1.5 seconds apart
7. **Local re-rendering** — the one-second "in N minutes" countdown is computed from the local
   clock and never touches the server
8. **Honest User-Agent** — requests carry the module name and repository URL

`suspend()` / `resume()` are supported, so polling stops while the module is hidden.

## Development

### Tests

Real fetched HTML is kept as fixtures, and the parser and display logic are verified against it.

```bash
npm test
# or individually
node test/parser.test.js       # parser (49 tests)
node test/route-mode.test.js   # route list mode (21 tests)
```

Timezone independence:

```bash
TZ=UTC node test/parser.test.js
TZ=Asia/Tokyo node test/parser.test.js
TZ=America/New_York node test/parser.test.js
```

### Preview without a browser install

```bash
# live data
node tools/preview.js --port 3000 --stops 345:1

# route list mode as well
node tools/preview.js --port 3000 --stops 51:3,51:7 --routes 52,50

# saved HTML (offline)
node tools/preview.js --port 3000 --fixture test/fixtures/running.html
```

### File layout

```
MMM-ibako_busvision.js   frontend (display logic)
node_helper.js           backend (polling / instance multiplexing)
lib/parser.js            Bus-Vision HTML parser (pure functions, no dependencies)
lib/fetcher.js           rate-limited fetch layer
css/                     styles
translations/            ja / en
test/                    tests and real HTML fixtures
tools/find-stop.js       stop code search CLI
tools/preview.js         preview server that needs no browser install
```

## Known limitations

- Bus-Vision's HTML is generated by Teeda and contains duplicate `id` attributes (invalid HTML),
  so a dedicated extraction routine is used instead of a DOM parser. A site redesign can break
  it.
- A bus that has not departed has no predicted time, so its remaining minutes come from the
  timetable.
- Departures whose route number is blank on the site (shown as `?`) are not matched by `routes`.
- Times after midnight (`24:30` and similar) are treated as `00:30` the next day.

## License

MIT — see [LICENSE](LICENSE).

This module is **not** an official product of Ibaraki Kotsu Co., Ltd. For the content of the
approach information, the display on Bus-Vision is authoritative.
