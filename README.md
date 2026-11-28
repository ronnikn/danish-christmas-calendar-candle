# Danish Christmas Calendar Candle

A photorealistic Danish *kalenderlys* (advent calendar candle) for your Home Assistant dashboard. The candle burns down one number a day from 1 to 24 December, the flame flickers, snow falls outside the window, and an advent wreath shows up on the four Sundays of Advent.

Built for wall panels such as the Shelly Wall Display XL, but it works on any dashboard.

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=ronnikn&repository=danish-christmas-calendar-candle&category=plugin)

<p align="center">
  <img src="[images/before-and-advent.png](https://raw.githubusercontent.com/ronnikn/danish-christmas-calendar-candle/main/images/before-and-advent.png)" alt="The candle before December (left) and on the 3rd Sunday of Advent (right)" width="640">
</p>

https://raw.githubusercontent.com/ronnikn/danish-christmas-calendar-candle/main/images/before-and-advent.png

## Features

- **Burns down day by day.** The candle melts slowly through the day and reaches the next number at midnight. On Christmas Eve only a stub is left.
- **No numbers outside December.** Before 1 December, and from January onwards, the candle is plain.
- **Living flame.** The flame flickers irregularly and lights up the surroundings.
- **Falling snow** in layers outside the window.
- **Advent wreath** on the four Sundays of Advent. The right number of candles is lit, and the older candles have burnt lower than the newer ones. The Sundays are calculated automatically every year.
- **Fills the screen.** On tall screens the decoration sits at the bottom, and the window stretches to fill the space above it.
- **Light on the hardware.** All animation runs on the GPU (CSS transforms), so it also runs smoothly on small wall panels.
- **Visual editor** with all settings. No YAML needed.
- **Self-contained.** One JavaScript file with all images built in. It needs no entities, sensors or internet access.

## Installation

### Option 1: HACS (recommended)

**With the link:**

1. Click the **Open in HACS** button above. Home Assistant opens with the repository ready in HACS.
2. Click **Download**, and download the latest version.
3. Reload the browser (Ctrl+F5).

**Manually in HACS:**

1. In Home Assistant, go to **HACS**.
2. Click **⋮** in the top-right corner, and choose **Custom repositories**.
3. Add:
   - Repository: `https://github.com/ronnikn/danish-christmas-calendar-candle`
   - Type: **Dashboard**
4. Search for **Danish Christmas Calendar Candle** in HACS, and click **Download**.
5. Reload the browser (Ctrl+F5).

HACS adds the resource to your dashboards automatically.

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

> The old type `custom:kalenderlys-card` from earlier versions still works.

**Tip for wall panels:** put the card on its own view with the **Panel** view type, so it fills the whole screen.

## Settings

All settings can be changed in the visual editor, or in YAML:

```yaml
type: custom:calendar-candle-card
title: Kalenderlys
show_title: false
show_countdown: false
show_window: true
show_garland: true
show_snow: true
snow_animation: true
flame_animation: true
show_wreath_sundays: true
show_wreath_other_days: false
fill_screen: true
use_test_date: false
test_date: "2026-12-13 18:00"
```

| Setting | Default | Description |
|---|---|---|
| `title` | `Kalenderlys` | Text for the title |
| `show_title` | `false` | Shows the title above the card |
| `show_countdown` | `false` | Shows the countdown (e.g. "11 dage til juleaften") at the bottom of the image |
| `show_window` | `true` | Window with a winter evening in the background. `false` gives a dark background |
| `show_garland` | `true` | Garland at the top. The advent wreath hangs in the garland, so it is hidden too when the garland is off |
| `show_snow` | `true` | Snow in the window |
| `snow_animation` | `true` | The snow falls. `false` makes it still |
| `flame_animation` | `true` | The flames flicker, on both the candle and the advent wreath. `false` makes them still |
| `show_wreath_sundays` | `true` | Shows the advent wreath on the four Sundays of Advent |
| `show_wreath_other_days` | `false` | Also shows the advent wreath on the other days of Advent |
| `fill_screen` | `true` | Fills the height of the screen, with the decoration at the bottom. `false` gives a fixed format |
| `fill_margin` | `8` | Space in pixels at the bottom when `fill_screen` is on |
| `use_test_date` | `false` | Uses `test_date` instead of today's date |
| `test_date` | – | Date and time for testing, e.g. `"2026-12-13 18:00"` |

## How it works

| Period | Candle | Advent wreath |
|---|---|---|
| Before 1 December | Plain candle without numbers, lit | On the 1st Sunday of Advent, if it falls in November |
| 1–24 December | Burns down one number a day | On the Sundays of Advent (or every day, see settings) |
| From 25 December | Burnt down and blown out, with a thin wisp of smoke | Hidden |
| January onwards | Plain candle without numbers | Hidden |

The 4th Sunday of Advent is the last Sunday on or before 24 December. The other three Sundays are one, two and three weeks earlier. When Christmas Eve falls on a Sunday, that day is also the 4th Sunday of Advent.

The card uses the clock of the device showing the dashboard.

## Troubleshooting

**"Custom element doesn't exist: calendar-candle-card"**
The file isn't loaded. Check that the resource URL is correct and the resource type is *JavaScript module*. Then clear the cache with Ctrl+F5.

**I still see an old version**
Open the browser console (F12 → Console). You should see the line `CALENDAR-CANDLE-CARD vX.XX` with the version number. If the version is old, add or raise `?v=` on the resource URL. On wall panels you may need to restart the panel or clear its browser cache.

**The animation stutters on my panel**
Try `flame_animation: false` and/or `snow_animation: false`.

## License

MIT
