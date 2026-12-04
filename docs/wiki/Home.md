# Reportarr wiki

- [Configuration](Configuration): every environment variable, mixing env and UI settings, exporting `.env`, download clients
- [Safety and limits](Safety-and-limits): dry run, the hourly and per-user limits, retries
- [Web UI](Web-UI): the tabs, the Activity views, Test buttons, how failures clear
- [Reverse proxy](Reverse-proxy): serving Reportarr under a path (nginx, Caddy)
- [Notifications](Notifications): Discord, email, emailing the reporter, HTML email templates
- [Subtitles](Subtitles): fixing subtitle reports with Bazarr
- [How matching works](How-matching-works): how a Plex report or Seerr issue becomes a file to replace
- [Security and limitations](Security-and-limitations)
- [Development](Development): project layout, adding an integration, tests, versions

## At a glance

Reportarr polls Plex reports and optionally Overseerr/Seerr issues, matches affected media to its configured *arr applications and coordinates replacement downloads. See [Safety and limits](Safety-and-limits) before enabling actions: dry-run mode is enabled by default.

![Reportarr activity grouped by report](https://raw.githubusercontent.com/trentnbauer/Reportarr/main/docs/screenshots/activity.png)

![Reportarr settings for the arr applications](https://raw.githubusercontent.com/trentnbauer/Reportarr/main/docs/screenshots/arr.png)

See [Web UI](Web-UI) for the activity log, filters, tests and settings, and [How matching works](How-matching-works) for the replacement workflow.
