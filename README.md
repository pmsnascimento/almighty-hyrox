Português: [README.pt.md](README.pt.md)

# Almighty Hyrox

## Times every run and station of a Hyrox race

A Garmin watch app with the race plan and station loads built in. Everything runs on the watch.

fenix and Forerunner · No account · No ads or telemetry

## Screenshots

![Run screen](docs/screenshots/en/04-run.png) ![Station screen](docs/screenshots/en/05-station.png) ![Auto mode dot](docs/screenshots/en/12-auto-manual.png)

## What it solves

Run profiles do not know the race, and category weights are easy to mix up mid-competition. The next station and its load stay on screen: START pauses, LAP moves on.

## How it works

1. Mode and category are picked once, before the start.
2. A race is 8 x (1 km run + station); HIIT is 8 timed rounds.
3. GPS runs on the runs only (a setting).
4. Garmin Connect gets one lap per run and station.

## Features

- **Three modes**: Hyrox, Hybrid and HIIT.
- **Race ring**: warm for runs, cool for stations.
- **Auto mode**: optional, experimental change detection; less accurate indoors.
- **Sensors**: wrist, chest strap, foot pod or Stryd.
- **History**: splits of the last 10 results per mode.
- **Resume**: an interrupted race can continue.

## Privacy and data

Results and settings stay on the watch. Only the activity saved in Garmin Connect leaves it. The application does not check for updates itself; updates come through the Garmin Connect IQ Store.

## Get it

- [Garmin Connect IQ Store](https://apps.garmin.com/apps/e4c3d5c0-0591-44fc-b5ef-c2ec73e80ae3)
- Manuals: [English](docs/manual.md) · [Português](docs/manual.pt.md)
- Watches: fenix 6X Pro, Forerunner 55, 255, 255 Music, 255S, 255S Music and 265
- English and Portuguese (Portugal); Forerunner 55 in English only
- Quick start: pick mode and type, wait for GPS OK, START, then LAP after every segment

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](LICENSE).

## Technical details

Monkey C · Connect IQ
