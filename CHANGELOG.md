# Changelog

## 2.4.0 – 2026-12-06

- The Advent wreath is now always lit on the Sundays of Advent. The setting "Light the Advent wreath on Advent Sundays" (`show_wreath_sundays`) is removed. Use "Light the Advent wreath on the other days of Advent" (`show_wreath_other_days`) to light it on the other days too.
- Fixed: "Fill screen height" could stop short on narrow, tall screens in landscape.

## 2.3.2 – 2026-12-06

- Fixed: in landscape, the Advent wreath next to the candle disappeared when both "Light the Advent wreath" settings were turned off.

## 2.3.1 – 2026-12-06

- Landscape: the hanging Advent wreath is always there when chosen, like the wreath on the table. "Advent Sundays" and "other days of Advent" now decide when the candles burn, on both wreaths.
- Landscape: the hanging Advent wreath stays when the garland is turned off.
- The two Advent wreath settings are renamed "Light the Advent wreath on Advent Sundays" and "Light the Advent wreath on the other days of Advent". In portrait they work as before.

## 2.3.0 – 2026-12-04

- New setting `weather_entity`: choose a weather entity, and the snow only falls in the window when the weather is `snowy` or `snowy-rainy`. Without a weather entity, it snows as before.

## 2.2.0 – 2026-12-02

- New **Interactions** section in the visual editor: choose what happens when you tap, hold or double tap the card (`tap_action`, `hold_action`, `double_tap_action`). Uses the standard Home Assistant actions. The default is nothing, as before.

## 2.1.3 – 2026-12-02

- The visual editor: "Show countdown" has moved to the Layout section, next to the orientation it applies to.
- When the woven heart hangs over the candle, the big ball in the middle of the garland moves a little to the side, so they don't hang straight under each other.

## 2.1.2 – 2026-12-02

- The hanging Advent wreath in landscape is 10 % larger.

## 2.1.1 – 2026-12-02

- The hanging Advent wreath in landscape is 15 % larger and hangs higher, so its bow sits in the garland instead of under the garland's own bow.
- Woven hearts: in landscape, a third heart hangs over the candle once the flame has burnt far enough down not to reach it.
- No garland decorations hang behind the hanging Advent wreath.

## 2.1.0 – 2026-12-02

- New setting `hanging_wreath`: in landscape, the Advent wreath can hang in the garland on the left or right, like in portrait.

## 2.0.3 – 2026-12-01

- Santa, the reindeer and the elf come by 25 % more often.

## 2.0.2 – 2026-12-01

### New

- `show_thermometer`: choose whether the thermometer is shown on the window, or the temperature only in the countdown text.

### Changed

- The thermometer now goes from −20 to +20 °C.
- The falling snow is now behind the thermometer.
- Santa's sleigh flies higher, in the upper window panes, so it no longer looks like it slides along the window bar.
- The visual editor only shows the settings that apply to the chosen orientation.
- The Advent wreath in landscape has warmer colours, as if lit by the candle.

### Fixed

- A thin dark line at the sides of the top of the candle.
- The candle burnt a little too far: at the end of a day it had started on the next day's number. Now the next number is untouched until 08:00.

## 2.0.1 – 2026-12-01

- The reindeer pulling Santa's sleigh now gallop as they fly across the sky.

## 2.0.0 – 2026-12-01

### New

- **Landscape layout.** A wide Christmas window with the candle in the middle. Choose with `layout: portrait`, `landscape` or `auto`.
- **Choose what stands next to the candle** in landscape (`left` and `right`): countdown, Advent wreath, presents, lots of presents, Christmas tree or nothing.
- **Advent wreath on the table** in landscape, with candles lit on the Sundays of Advent.
- **Christmas tree** that gets decorated through December, with fairy lights and a star on Christmas Eve.
- **Presents** and **lots of presents** that pile up towards Christmas Eve.
- **Countdown in landscape** with the date, the outdoor temperature and the Sunday of Advent.
- **Visitors outside the window** (`show_visitors`): snowman, Santa, reindeer, an elf peeking in, and Santa's sleigh in the last evenings before Christmas.
- **Frost on the glass** (`frost`): on random days, or when the outdoor sensor is below 0 °C.
- **Outdoor thermometer** on the window, driven by `temperature_entity`.
- **Garland that grows** with one new decoration a day in December (`garland_grows`).
- **Woven Christmas hearts** in the window (`show_hearts`).
- **Language setting** (`language`): Danish or English text on the card. Follows the Home Assistant language by default.

### Changed

- The candle now burns each day's number from 08:00 to midnight, instead of around the clock.
- The countdown in portrait now shows the date and the outdoor temperature under the number of days.
- The visual editor is now in English.
- The version number now uses three parts (2.0.0).

### Unchanged

- Card type `custom:calendar-candle-card` (and the old `custom:kalenderlys-card`), file name and all existing settings. A portrait card with default settings looks the same as in 1.20.

## 1.20

Last version before 2.0.0.

- Photorealistic calendar candle that burns down one number a day from 1 to 24 December.
- No numbers outside December.
- Flickering flame, falling snow and a window with a winter evening.
- Advent wreath in the garland on the four Sundays of Advent.
- Fills the screen on tall wall panels.
- Visual editor in Danish.
