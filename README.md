# When Open When letters are set to open: aggregate timing of 6,661 date-locked digital letters

What time of day people set a date-locked "Open When" letter to open, how far ahead they lock it, and how soon it is opened once it unlocks. The data comes from OpenWhen (https://www.openwhen.cards), a website for writing these letters, and covers every date-locked letter sealed from 2026-04-07 to 2026-12-04.

Author: Albert Nahas, OpenWhen. Licence: CC BY 4.0. DOI: [10.5281/zenodo.24853763](https://doi.org/10.5281/zenodo.24853763). A written summary with charts is at https://www.openwhen.cards/open-when-letters-timing-study. A companion dataset on how all Open When letters are written and opened is at https://doi.org/10.5281/zenodo.24085754.

## Files

- `open-when-letter-timing.csv`: every figure in one tidy table (section, metric, label, value, unit).
- `timing-study.json`: the same figures as published on the website.

## Method

- Metadata only. No letter text, title or guardian question was read. Every published figure covers at least 50 letters.
- A date-locked letter is one whose sender set a date and time before which it cannot be opened (6,661 letters).
- We store no time zone. A letter's unlock time is read in the time zone of the country its sender first arrived from, only for the 28 countries that have a single time zone (daylight saving applied). That covers 3,540 letters, 53.1% of date-locked letters. Countries with several zones (the United States, Indonesia, Australia, Brazil, Canada, Mexico and others) are left out.
- Since 2026-10-04T15:16 UTC the composer fills in "tomorrow at 9:00" when a sender turns the date lock on. Letters left at that time are counted as not chosen by the sender and are left out of the time-of-day, lead-time and opening figures. Before that date, and before two links that prefill a time (from 2026-11-01), 40.3% of 1,580 letters were set for midnight.
- An open is the first time a letter is revealed in a browser other than the one it was written in. Opening figures cover letters sealed from 2026-09-05 that unlocked by 2026-11-26, so each had at least a week.

## Cite

Albert Nahas, OpenWhen (2026). When Open When letters are set to open: aggregate timing of 6,661 date-locked digital letters. https://doi.org/10.5281/zenodo.24853763
