# Changelog

## 1.3.0 (2026-12-11)

- Added three trackers: Aramex, Aramex Australia and New Zealand (formerly Fastway), and Pakistani couriers (TCS, Leopards, M&P, Trax, Blue-Ex, PostEx, Call Courier, Pakistan Post, DEX and Speedaf).
- Added the `find-shipping-location` skill: USPS, UPS and FedEx counters, drop-off and pickup points near a US ZIP code, with hours and distance.
- Checked every Actor's inputs, limits and prices against its live Apify listing. UPS now returns the dated scan history, ship date, service and destination; Maersk takes 100 numbers per run on every plan; the multi-carrier tracker returns UPS status only, so UPS numbers always go to the UPS tracker.
- Skills now point at shared reference files with explicit relative paths.
- If the plugin was connected before this version, disconnect and reconnect the `package-tracking` server once so the new tools appear.

## 1.2.0 (2026-11-17)

- First release in this repository: the Package Tracker plugin for Claude.
