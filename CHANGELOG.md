# Changelog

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
