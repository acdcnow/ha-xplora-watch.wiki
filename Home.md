> [!NOTE]
> This page mirrors [`docs/index.md`](https://raw.githubusercontent.com/acdcnow/ha-xplora-watch/main/docs/index.md) from the repository at **v2.0.0**.
> The repository copy is the source of truth; if the two disagree, the repository wins.
> Regenerate with `python scripts/mirror_wiki.py`.

# Documentation

The [README](https://raw.githubusercontent.com/acdcnow/ha-xplora-watch/main/README.md) covers installation and a quickstart. This is the full manual —
one page per feature area.

## Getting started

- [Installation & configuration](Installation-and-configuration) — HACS/manual install, the config flow, options
- [Migrating from Ludy87/xplora_watch](Migrating-from-Ludy87-xplora-watch) — upgrading in place from the original
- [Try it without a watch (demo mode)](Try-it-without-a-watch-demo-mode) — explore the integration with no real device
- [Account types: Guardian vs. Contact](Account-types-Guardian-vs-Contact) — what each role gets

## Keeping Xplora happy

- [Update interval (polling)](Update-interval-polling) — the scan-interval presets and why polling defaults to off
- [Why this fork exists: the ban problem](Why-this-fork-exists-the-ban-problem) — the request-pattern changes and the numbers behind them

## Features

- [Ready-made dashboards](Ready-made-dashboards) — copy-and-paste dashboards, no manual sensors needed
- [Alarms & silent times](Alarms-and-silent-times) — sensors, services, common automations
- [Location history](Location-history) — the history sensor, retention, and daily archiving
- [Safe zones](Safe-zones) — the safe-zone sensors and trackers
- [Call & notification activity](Call-and-notification-activity) — call/SOS/power/low-battery events, the most-recent-call sensor, logbook lines, and the recorder-PII trade-off
- [Send a message](Send-a-message) — notifying the watch from Home Assistant
- [Voice, video & image messages](Voice-video-and-image-messages) — how chat attachments are downloaded and cached
- [Dashboard cards](Dashboard-cards) — every bundled Lovelace card, with screenshots and YAML
- [Services reference](Services-reference) — every `xplora_watch.*` service in one table

## Reference

- [Troubleshooting](Troubleshooting) — enabling debug logging
- Diagnostics: **Settings → Devices & Services → HA Xplora® Watch → Download diagnostics** gives a
  redacted snapshot (secrets and personal data removed) that answers most support questions.
