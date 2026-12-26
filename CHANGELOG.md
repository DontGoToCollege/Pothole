# Changelog

## 0.3.2 (2026-12-26)

The window title and the heading show the version number.

## 0.3.1 (2026-11-28)

Pothole uses about a quarter of the memory it did: around 40 MB instead of 165 MB while it sits in the tray, and around 80 MB instead of 210 MB with the window open. The program file is bigger (138 MB instead of 67 MB), because it's no longer compressed: unpacking it is what used the extra memory.

## 0.3.0 (2026-11-25)

The dashboard chart can now show the last 60 minutes, 24 hours, 30 days, 12 months or 5 years: pick Minute, Hour, Day, Month or Year above the chart (Pothole remembers your choice). Daily counts are now kept for good so the month and year views fill in over time; counts from before this version carry over.

## 0.2.2 (2026-11-25)

The 24-hour chart on the dashboard is now a trend line (requests and blocked), with a dot on the current hour. Hovering an hour still shows its numbers.

## 0.2.1 (2026-11-25)

"Start with Windows" now reflects the real Windows startup entry, and Pothole puts that entry back whenever this PC uses it for DNS, so a restart never leaves the PC without DNS.

## 0.2.0 (2026-11-25)

- New **Use on this PC** switch at the top: points this PC's own DNS (IPv4 and IPv6) at Pothole, and puts back what was there before when you untick it. Windows asks for permission each time. Turning it on also turns on "start with Windows", so the PC never ends up without DNS after a restart.
- Pothole now also listens on IPv6 (`::1`), so Windows can't go around it through IPv6.
- Exiting while this PC uses Pothole offers to put the PC's DNS back first. While stopped, the header warns that this PC can't look up sites.

## 0.1.1 (2026-11-25)

Typing something that isn't a site name under Allow & block now keeps your text after the warning, so you can fix it instead of retyping.

## 0.1.0 (2026-11-25)

First version: ad-blocking DNS server with one-click Start/Stop, dashboard (totals, 24-hour chart, top sites, blocked sites and devices), activity log with block/allow buttons, block lists (StevenBlack, HaGeZi, OISD or any hosts/domain/Adblock list, refreshed daily), your own allow and block lists, upstream DNS presets, pause blocking, tray icon and start with Windows.
