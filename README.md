# Danish Christmas Calendar Candle

A photorealistic Danish *kalenderlys* (advent calendar candle) for your Home Assistant dashboard. The candle burns down one number a day from 1 to 24 December, the flame flickers, and snow falls outside the window.

Use it as a tall card (portrait), or as a wide Christmas window (landscape) with an Advent wreath, a Christmas tree, presents and a countdown next to the candle.

After Christmas, a New Year theme takes over from 27 December: a Danish table bomb (*bordbombe*) with a fuse that burns down to midnight, fireworks over the town hall clock, and "Happy New Year" in sparks.

Built for wall panels such as the Shelly Wall Display XL, but it works on any dashboard.

> **Latest changes (2.5.5)**
>
> - New Year theme, on by default from 27 December to 1 January: a table bomb with a burning fuse, fireworks, the town hall clock and "Happy New Year" in sparks at midnight.
> - Choose the amount of fireworks: `ny_rockets: less`, `normal` or `more`.
> - The candle keeps burning on 25 and 26 December, and Santa, the reindeer and the elf come by more often.
>
> Read the [changelog](https://github.com/ronnikn/danish-christmas-calendar-candle/blob/main/CHANGELOG.md) for more.

[![Open your Home Assistant instance and open this repository in the Marketplace (HACS).](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ronnikn&repository=danish-christmas-calendar-candle&category=plugin)

<p align="center">
  <img src="https://raw.githubusercontent.com/ronnikn/danish-christmas-calendar-candle/main/images/landscape.jpg" alt="Landscape layout with countdown, candle and Christmas tree" width="800">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ronnikn/danish-christmas-calendar-candle/main/images/landscape-advent.jpg" alt="Landscape layout on the 4th Sunday of Advent with presents and Advent wreath" width="800">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ronnikn/danish-christmas-calendar-candle/main/images/before-and-advent.png" alt="Portrait layout before December (left) and on the 3rd Sunday of Advent (right)" width="640">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ronnikn/danish-christmas-calendar-candle/main/images/newyear.jpg" alt="New Year theme at midnight: the table bomb has exploded, with fireworks and Happy New Year in sparks" width="800">
</p>

## Features

### The candle

- **Burns down day by day.** Each day's number burns from 08:00 to midnight. At night and early in the morning, the day's number is left untouched. On Christmas Eve only a stub is left.
- **No numbers outside December.** Before 1 December, and from January onwards, the candle is plain.
- **Living flame.** The flame flickers irregularly and lights up the surroundings.

### The window

- **Falling snow** in layers outside the window.
- **Frost on the glass** on random days, or only when your outdoor sensor is below 0 °C. The colder it is, the more frost.
- **Outdoor thermometer** on the outside of the glass, driven by a temperature sensor of your choice.
- **Visitors outside.** Blurred figures right outside the glass: a snowman on some days, Santa or a reindeer walking past, an elf peeking in over the window sill, and Santa's sleigh flying across the sky in the last evenings before Christmas.
- **Garland that grows.** Optionally, one new decoration is added to the garland every day in December.
- **Woven Christmas hearts** hanging in the window (optional).

### Landscape layout

- **Choose what stands on each side of the candle:** countdown, Advent wreath, presents, lots of presents, Christmas tree or nothing.
- **Advent wreath** hanging in the garland (left or right), and/or on the table. The right number of candles is lit on the Sundays of Advent, and the older candles have burnt lower than the newer ones. The Sundays are calculated automatically every year.
- **Christmas tree** that gets decorated through December: baubles, flags, straw ornaments, bows, candy canes, and fairy lights and a star on Christmas Eve.
- **Presents** that pile up as Christmas Eve gets closer.
- **Countdown** with the date, the outdoor temperature and the Sunday of Advent.

### New Year theme

- **From 27 December to 1 January** the card switches to New Year. It is on by default. Turn it off with `new_year: false`.
- **Table bomb with a burning fuse.** The fuse burns down slowly from 27 December and reaches the bomb at midnight on New Year's Eve. Gold or silver.
- **Midnight.** The bomb explodes with confetti that lands on the table, and "Happy New Year" (or "Godt nytår") with the year is written in sparks until 07:00.
- **Countdown to New Year.** Days until New Year, then hours and minutes on New Year's Eve, and seconds in the last minute.
- **Clear night with fireworks.** Random rockets, more and more as midnight gets closer, and the most in the first minutes of the new year.
- **Town hall tower** with a clock that shows the real time (optional, can be blurred and resized).
- **Next to the bomb (landscape):** countdown, champagne with rising bubbles and a cork that pops at midnight, or kransekage with sparklers.
- **Decoration at the top:** gold, silver and black, or colourful streamers.

### General

- **Portrait, landscape or automatic.** Automatic picks the layout from the shape of the card.
- **Danish or English text.** Follows the Home Assistant language by default.
- **Fills the screen.** The window stretches to fill the space above the decoration.
- **Light on the hardware.** All animation runs on the GPU (CSS transforms), so it also runs smoothly on small wall panels.
- **Visual editor** with all settings. No YAML needed.
- **Self-contained.** One JavaScript file with all images built in. It needs no internet access. A temperature sensor is optional.

## Installation

### Option 1: Marketplace / HACS (recommended)

Since Home Assistant 2026.11, HACS is built into Home Assistant as the **Marketplace** (**Settings → Marketplace**). On older versions, use HACS as before.

**With the link:**

1. Click the button at the top of this page. Home Assistant opens the repository in the Marketplace (or in HACS on older versions).
2. Click **Download**, and download the latest version.
3. Reload the browser (Ctrl+F5).

**Manually, Home Assistant 2026.11 or newer (Marketplace):**

1. Go to **Settings → Marketplace**.
2. Choose **Add from link**, and enter `https://github.com/ronnikn/danish-christmas-calendar-candle`.
3. Download the card, and reload the browser (Ctrl+F5).

**Manually, Home Assistant 2026.10 or older (HACS):**

1. In Home Assistant, go to **HACS**.
2. Click **⋮** in the top-right corner, and choose **Custom repositories**.
3. Add:
   - Repository: `https://github.com/ronnikn/danish-christmas-calendar-candle`
   - Type: **Dashboard**
4. Search for **Danish Christmas Calendar Candle** in HACS, and click **Download**.
5. Reload the browser (Ctrl+F5).

The Marketplace and HACS add the resource to your dashboards automatically. If you manage dashboard resources in YAML, add it yourself as described under manual installation.

### Option 2: Manual installation

1. Download `danish-christmas-calendar-candle.js` from the [latest release](https://github.com/ronnikn/danish-christmas-calendar-candle/releases/latest).
2. Copy the file to `/config/www/` in Home Assistant. Create the `www` folder if it doesn't exist, and restart Home Assistant once if you had to create it.
3. Go to **Settings → Dashboards → ⋮ → Resources → Add resource**. You may need to turn on **Advanced mode** in your user profile first.
   - URL: `/local/danish-christmas-calendar-candle.js`
   - Resource type: **JavaScript module**
4. Reload the browser (Ctrl+F5).

> **Updating manually:** replace the file, and add a version number to the resource URL so browsers fetch the new file, for example `/local/danish-christmas-calendar-candle.js?v=2`.

## Adding the card

Edit your dashboard, click **Add card**, and search for **Danish Christmas Calendar Candle** (searching for *kalenderlys* works too). You can also add it with YAML:

```yaml
type: custom:calendar-candle-card
```

That's it. All settings are optional.

A landscape example:

```yaml
type: custom:calendar-candle-card
layout: landscape
left: countdown
right: tree
temperature_entity: sensor.outdoor_temperature
show_visitors: true
frost: cold
garland_grows: true
show_hearts: true
```

A New Year example:

```yaml
type: custom:calendar-candle-card
layout: landscape
ny_bomb: silver
ny_right: kransekage
```

All options, with their default values (comments show the other choices):

```yaml
type: custom:calendar-candle-card

# Layout
layout: portrait                # portrait, landscape or auto
fill_screen: true
fill_margin: 8

# Christmas
show_countdown: false           # portrait
left: countdown                 # landscape: countdown, wreath, gifts, gifts_lots, tree or none
right: wreath                   # landscape: same choices as left
show_garland: true
garland_grows: false            # landscape
show_hearts: false              # landscape
show_wreath_other_days: false
hanging_wreath: "off"           # landscape: off, left or right
flame_animation: true
show_visitors: false

# New Year (27 December – 1 January)
new_year: true
ny_top: gold_silver             # gold_silver or colorful
ny_bomb: gold                   # gold or silver
ny_tower: true
ny_tower_blur: 4                # 0–20
ny_tower_zoom: 1.7              # 1–2.2; default 1.7 in landscape, 1.65 in portrait
ny_rockets: normal              # less, normal or more
ny_portrait: left               # portrait: left or center
ny_left: countdown              # landscape: countdown, kransekage, champagne or none
ny_right: champagne             # landscape: same choices as ny_left

# Window and weather
show_window: true
show_snow: true
snow_animation: true
weather_entity: weather.home    # optional: snow only when the weather is snowy
frost: "off"                    # off, random or cold
temperature_entity: sensor.outdoor_temperature   # optional
show_thermometer: true

# Title and language
title: Kalenderlys
show_title: false
language: auto                  # auto, en or da

# Interactions
tap_action:
  action: none                  # none, more-info, navigate, url, perform-action or assist
hold_action:
  action: none
double_tap_action:
  action: none

# Test
use_test_date: false
test_date: "2026-12-13 18:00"
```

`weather_entity` and `temperature_entity` are optional. Leave them out if you don't have them. `off` is in quotes, because YAML would otherwise read it as `false`.

> The old type `custom:kalenderlys-card` from earlier versions still works.

**Tip for wall panels:** put the card on its own view with the **Panel** view type, so it fills the whole screen.

## Settings

All settings can be changed in the visual editor, or in YAML.

### Layout

| Setting | Default | Description |
|---|---|---|
| `layout` | `portrait` | `portrait`, `landscape` or `auto` (landscape when the card is clearly wider than it is tall) |
| `fill_screen` | `true` | Fills the height of the screen, with the decoration at the bottom. `false` gives a fixed format |
| `fill_margin` | `8` | Space in pixels at the bottom when `fill_screen` is on (YAML only) |

### Christmas

| Setting | Default | Description |
|---|---|---|
| `show_countdown` | `false` | Portrait only: shows the countdown (e.g. "11 days until Christmas Eve") and the date at the bottom of the image. In landscape, choose `countdown` for `left` or `right` instead |
| `left` | `countdown` | Landscape: what stands to the left of the candle. `countdown`, `wreath`, `gifts`, `gifts_lots`, `tree` or `none` |
| `right` | `wreath` | Landscape: what stands to the right of the candle. Same options as `left` |
| `show_garland` | `true` | Garland at the top. In portrait, the Advent wreath hangs in the garland, so it is hidden too when the garland is off. In landscape, the hanging wreath stays |
| `garland_grows` | `false` | Landscape: one new decoration in the garland every day in December |
| `show_hearts` | `false` | Landscape: woven Christmas hearts in the outer window panes, and one over the candle once the flame has burnt far enough down |
| `show_wreath_other_days` | `false` | The Advent wreath is always lit on the four Sundays of Advent. Turn this on to light it on the other days of Advent too. In portrait, the wreath is only shown when it is lit. In landscape, the wreath (on the table and/or in the garland) is always there, and this only decides when its candles burn |
| `hanging_wreath` | `off` | Landscape: hangs the Advent wreath in the garland, like in portrait. `off`, `left` or `right`. It replaces the woven heart on that side, and stays even if the garland is turned off. Choose the side without the Christmas tree |
| `flame_animation` | `true` | The flames flicker, on both the candle and the Advent wreath, and the visitors move. `false` makes everything still |
| `show_visitors` | `false` | Snowman, Santa, reindeer, elf and sleigh outside the window (25 November – 6 January) |

### New Year

| Setting | Default | Description |
|---|---|---|
| `new_year` | `true` | New Year theme from 27 December to 1 January. `false` keeps the Christmas window (with the burnt-down candle) until January. The candle, the garland and the Christmas decorations are replaced by the table bomb and New Year decorations |
| `ny_top` | `gold_silver` | Decoration at the top: `gold_silver` (gold, silver and black) or `colorful` (colourful streamers) |
| `ny_bomb` | `gold` | The table bomb: `gold` or `silver` |
| `ny_tower` | `true` | The town hall tower with a clock behind the window. The clock shows the real time |
| `ny_tower_blur` | `4` | How blurred the tower is, from `0` (sharp) to `20` |
| `ny_tower_zoom` | `1.7` / `1.65` | Size of the tower, from `1` to `2.2`. The default is `1.7` in landscape and `1.65` in portrait |
| `ny_rockets` | `normal` | Amount of fireworks: `less`, `normal` or `more`. Applies from 27 December until midnight. The last hour is always a step up from the evening. New Year's night is always the same |
| `ny_portrait` | `left` | Portrait: `left` (bomb to the left, countdown to the right, always shown) or `center` (bomb in the middle, countdown below when `show_countdown` is on) |
| `ny_left` | `countdown` | Landscape: what stands to the left of the bomb. `countdown`, `kransekage`, `champagne` or `none` |
| `ny_right` | `champagne` | Landscape: what stands to the right of the bomb. Same options as `ny_left` |

### Window and weather

| Setting | Default | Description |
|---|---|---|
| `show_window` | `true` | Window with a winter evening in the background. `false` gives a dark background |
| `show_snow` | `true` | Snow in the window |
| `snow_animation` | `true` | The snow falls. `false` makes it still |
| `weather_entity` | – | Weather entity, e.g. `weather.home`. When set, the snow only falls when its state is `snowy` or `snowy-rainy` |
| `frost` | `off` | Frost on the glass: `off`, `random` (random days) or `cold` (when `temperature_entity` is below 0 °C; random days without a sensor) |
| `temperature_entity` | – | Temperature sensor for the outdoor thermometer, the countdown and `frost: cold`. Without a sensor, the thermometer is hidden |
| `show_thermometer` | `true` | Shows the thermometer (−20 to +20 °C) on the window. `false` shows the temperature only in the countdown text |

### Title and language

| Setting | Default | Description |
|---|---|---|
| `title` | `Kalenderlys` | Text for the title |
| `show_title` | `false` | Shows the title above the card |
| `language` | `auto` | Language of the text on the card: `auto` (follows Home Assistant), `en` or `da` |

### Interactions

| Setting | Default | Description |
|---|---|---|
| `tap_action` | nothing | What happens when you tap the card, e.g. navigate to another view |
| `hold_action` | nothing | What happens when you press and hold the card |
| `double_tap_action` | nothing | What happens when you double tap the card |

These use the standard Home Assistant actions (more info, navigate, URL, perform action, assist, nothing). Example:

```yaml
tap_action:
  action: navigate
  navigation_path: /lovelace/christmas
```

### Test

| Setting | Default | Description |
|---|---|---|
| `use_test_date` | `false` | Uses `test_date` instead of today's date |
| `test_date` | – | Date and time for testing, e.g. `"2026-12-13 18:00"` |

## How it works

### The candle and the Advent wreath

| Period | Candle | Advent wreath |
|---|---|---|
| Before 1 December | Plain candle without numbers, lit | Portrait: on the 1st Sunday of Advent, if it falls in November |
| 1–24 December | Burns down one number a day, from 08:00 to midnight | On the Sundays of Advent (or every day, see settings) |
| 25–26 December | The stub keeps burning | Hidden |
| From 27 December | Burnt down and blown out, with a thin wisp of smoke (or the New Year theme) | Hidden |
| January onwards | Plain candle without numbers | Hidden |

The 4th Sunday of Advent is the last Sunday on or before 24 December. The other three Sundays are one, two and three weeks earlier. When Christmas Eve falls on a Sunday, that day is also the 4th Sunday of Advent.

### Things that grow through December (landscape)

| | November | Through December | Christmas Eve |
|---|---|---|---|
| Christmas tree | Undecorated | Baubles (1st), flags (5th), straw ornaments (10th), bows (15th), candy canes (20th) | Fairy lights and star, until 6 January |
| Presents | 1 present | More presents every few days | All 8 presents |
| Lots of presents | 1 present | More presents every day or two | All 18 presents |
| Garland (`garland_grows`) | – | One new decoration a day | 24 decorations, until 6 January |

### Visitors outside (`show_visitors`)

Visitors appear from 25 November to 6 January.

| Visitor | When | How long |
|---|---|---|
| Snowman | About every second day | All day |
| Santa or reindeer | Can come by in any 10-minute period: 15 % chance before 15:00, 35 % after 15:00, 60 % all day on 23, 25 and 26 December, 75 % on Christmas Eve | Walks past 2–3 times, back and forth, with a pause in between. Each walk takes about 1½ minutes |
| Elf | 12 % before 15:00, 30 % after 15:00, 50 % on 23, 25 and 26 December, 60 % on Christmas Eve. Never while someone is walking past | Peeks in 2–3 times, in different window panes, for about 40 seconds each |
| Santa's sleigh | After 16:00: 15 % on 20–23 December, 70 % on Christmas Eve, and 30 % on Christmas Day on its way home (the other way) | Flies across once, in about 45 seconds |

The visitors are chosen from the date and time, so all screens show the same thing at the same time.

### New Year

| When | What happens |
|---|---|
| 27–30 December | The table bomb stands on the table, and the fuse burns slowly. Countdown in days. A rocket now and then after 16:00 |
| 31 December | Countdown in hours and minutes, and seconds in the last minute. More and more rockets through the evening |
| Midnight | The bomb explodes, confetti rains down and lands on the table, the champagne cork pops, and "Happy New Year" is written in sparks |
| 1 January | "Happy New Year" with the year. The spark text stays until 07:00. Fireworks for the first hours after midnight |
| 2 January | Back to normal |

The card uses the clock of the device showing the dashboard.

## Troubleshooting

**"Custom element doesn't exist: calendar-candle-card"**
The file isn't loaded. Check that the resource URL is correct and the resource type is *JavaScript module*. Then clear the cache with Ctrl+F5.

**I still see an old version**
Open the browser console (F12 → Console). You should see the line `CALENDAR-CANDLE-CARD vX.X.X` with the version number. If the version is old, add or raise `?v=` on the resource URL. On wall panels you may need to restart the panel or clear its browser cache.

**The animation stutters on my panel**
Try `flame_animation: false` and/or `snow_animation: false`.

**The first load is slow on my panel**
The file contains all images, so it is about 4 MB. It is only downloaded once, after which the browser keeps it in its cache.

## License

MIT
