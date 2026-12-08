# Release notes

One section per version, newest first: `## <version>` (the tag without the `v`). The `- ` bullets are what the
display lists under "What's new" on its Updates screen (manifest.json `notes`): at most 6 bullets, one line each, at
most 34 characters. The release workflow fails if the tag's section is missing or a bullet is too long
(`firmware/tools/release_notes.py`). Prose below the bullets goes only into the GitHub release.

## 0.3.1

- Wi-Fi joins the nearest AP
- Rescan when HA is unreachable

Same as 0.3.1-beta.1, now stable. With more than one access point on the same network (mesh, extender), the display
could join a far one and stay on it: Wi-Fi showed connected, but Home Assistant stayed offline because the connection
kept timing out. Wi-Fi now scans every channel and joins the strongest access point. A wake from deep sleep reuses the
last access point only when its signal was good (-75 dBm or better), and when Home Assistant cannot be reached the
display does a full scan instead of reconnecting to the same access point.

## 0.3.1-beta.1

- Wi-Fi joins the nearest AP
- Rescan when HA is unreachable

With more than one access point on the same network (mesh, extender), the display could join a far one and stay on
it: Wi-Fi showed connected, but Home Assistant stayed offline because the connection kept timing out. Wi-Fi now scans
every channel and joins the strongest access point. A wake from deep sleep reuses the last access point only when its
signal was good (-75 dBm or better), and when Home Assistant cannot be reached the display does a full scan instead of
reconnecting to the same access point. The log shows the channel and signal strength of every join.

## 0.3.0

- First release out of beta
- Battery: live, standby, deep sleep
- Standby: touch updates at once
- Fewer power settings
- Faster wake from deep sleep

The first stable release. On battery, *Save battery* now runs three phases after the last key press or touch:
**Live for** 1, 3 or 5 minutes (the dashboard updates), **Then standby for** none, 5 (default), 15, 30 or 60 minutes
or never (the dashboard stays on screen and stops updating; Wi-Fi stays on, so a touch or any key brings it up to date
at once and the web console stays reachable), then deep sleep (the sleep face; Power wakes it). The old Standby
battery mode, *Check every* and *Display › Standby* are gone; stored settings move over on their own. Standby with
Wi-Fi on uses more power than deep sleep, so pick *None* for the longest battery life. A wake from deep sleep reuses
the Home Assistant access token kept in RTC memory while it is still valid, instead of asking for a new one.

## 0.2.0-beta.8

- Sleep face: battery days left
- Faster .local name lookup

The sleep face shows the battery percentage and an estimate of the days left ("about N days left", or "charging").
The estimate starts from a power model and moves toward the measured drain as the battery drops. The `.local` name
now answers IPv6 (AAAA) lookups too, so browsers find the device in well under a second instead of about 5 s, and a
wake on a cached IP renews its DHCP lease when it stays up. Dependency updates for the font tools and the emulator.

## 0.2.0-beta.7

- Bus tile reads OVapi sensors
- Next bus on the same route tile
- Minutes shown as whole minutes

Route tiles take OVapi's single-departure sensors directly (no template sensor) and an optional second sensor for
the next departure. Sensors in `min` show whole minutes. CI: font generation no longer depends on the runner's
Pillow layout engine.

## 0.2.0-beta.6

- List tile: rare birds nearby
- Chart styles: band and compare
- One wake per quiet-hours change
- More free memory on the display
- Console updates over the air
- mDNS name repairs itself

New: a list tile shows rows from a sensor attribute, made for the Waarneming integration
(github.com/daangeijs/ha-waarneming): rare bird sightings around home and in chosen waarneming.nl areas, with
Dutch names, place, distance and how long ago. History charts gain a band (lowest to highest per period) and a
compare line (the day or week before).

Better: the display learns how fast its sleep timer runs and wakes once per quiet-hours change instead of twice.
About 30 KB of long-lived data moved to PSRAM. A console update over the air no longer stops on the first try.

Fixed: the .local name could stop answering after a wake while the display still answered on its IP; a check
every minute now repairs it. A very fast stream of HA updates no longer crashes the display.

## 0.2.0-beta.5

- Agenda, bins and weather tiles
- Now playing with favorites
- Good morning page after quiet
- Guest Wi-Fi QR code tile
- Nobody home: longer sleep
- Fixes a crash going to sleep

New tiles: the agenda and Next tiles read HA calendars; the bin day tile says which bin goes out and when; the
weather tile draws the condition with high, low, wind and a 5-day strip; now playing shows title and artist with
play, skip and volume taps, and favorites picked in the console. The guest Wi-Fi tile shows a QR code to join, with
the name and password in large type. On the first wake after quiet hours a Good morning page shows the weather,
today's events and the bins, for 20 minutes or until a press.

Better: a history tile can show the past and the forecast in one chart, the forecast drawn lighter. The quiet face
has a "Tomorrow" row with the forecast, the first event and the bins. While nobody is home the display wakes every
2 hours and shows "Nobody home". Asleep, it shows the date and "Asleep" instead of a time of day. The battery % no
longer goes up without a charger, and diagnostics show awake time per phase.

Fixed: a crash in mDNS when the display went into deep sleep (#326).

## 0.2.0-beta.4

- History charts on the display
- Rain and weather forecast charts
- Quiet hours replace night mode
- Asleep mark, no frozen clock
- Key wake without restart flash
- Dependency updates

History tiles fetch HA statistics or history for the screens on display only, stream-parsed into PSRAM; a very
chatty sensor shows "Too many changes" instead of dropping the connection. Forecast tiles read an attribute list or
`weather.get_forecasts` and look ahead from now. Quiet hours (default 23:00–07:00) show "Back at 07:00" with three
Home values and sleep on battery; any press shows the dashboard. Before glance sleep the clock becomes "Asleep ·
updated hh:mm".

## 0.2.0-beta.3

- Fixes crashes from low memory
- Hold Power 2 s to turn off
- Front light off after 1 min
- Price chart: low/high + times
- Check for updates shows result
- HA 2025.12 energy meters

Internal RAM: the TLS record pool moved to PSRAM and task stacks shrank. On the device the low point went from
under 1 KB to 66 KB, and the slow creep is gone. This fixes the `abort()` restarts and "Not enough memory" on an
update check (ha-paper#7). History and forecast charts are in the web console; the display draws them from beta.4.

## 0.2.0-beta.2

- Deep sleep 30 min after an update
- Battery history in diagnostics
- Power key logged (debug #225)
- Full version on update screen
- New web flasher, version picker
- Known: watchdog reset on battery

## 0.2.0-beta.1

- First public beta as HA Paper
- Pages turn without a full flash
- Larger text sizes for the panel
- Device log in the web console
- Power+Prev 5 s restarts display
- Fewer TLS and Wi-Fi heap spikes
