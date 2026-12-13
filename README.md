
# Home Assistant Custom App: Tailscale with features

Zero config VPN for building secure networks.

![Warning][warning_stripe]

> This is a **fork** of the [community app][community_app]!

> ## Changes compared to the community app
> - Release pending changes from community app
>   - Show timestamps in app logs by default
>   - Use a 5s startup healthcheck interval
> - Release unmerged changes from community app
>   - Make Tailscale SSH configurable
>   - Make ha cli available in Tailscale SSH sessions (within bash shell with banner and completion)
>   - Support Supervised installations
>   - Create persistent notification also (not just log warning) when key expiration or invalid networking DNS settings are detected
>   - Optionally copy Tailscale Serve's certificate files to /ssl folder
>   - Make DSCP configurable on tailscaled's network traffic

> ## One-click migration from the community app to this fork
> - Install the **Advanced SSH & Web Terminal** app and disable it's protection mode
> - **Please create a complete system backup before executing this script!**
> - From the cli execute: `curl -s -o /tmp/migrate_from_community_app https://raw.githubusercontent.com/lmagyar/homeassistant-addon-tailscale/refs/heads/main/scripts/migrate_from_community_app && bashio /tmp/migrate_from_community_app`
>
> **Note:**
> - This will install the forked version (if not already installed), backup and
>   stop the community version, copy and update the configuration, and (this is
>   the big thing) will also copy the internal state of the app, then start
>   the forked version.
> - With copying the app internal state, the new forked app will start up
>   with the exact same state, i.e. with the same tailnet authentication also. So
>   **do not** remove the current device from Tailscale's admin page, the forked
>   app will jump into it's place.
> - And even if you executed previously some tailscale configuration inside the
>   app's container, those settings will be also migrated with the internal
>   state.

| <img width="75%" title="Migration log" src="https://github.com/lmagyar/homeassistant-addon-tailscale/raw/main/images/migration_log.png"> |
| :---: |
| _Migration log (from the community app to this fork)_ |

![Warning][warning_stripe]

[![GitHub Release][releases-shield]][releases]
[![Last Updated][updated-shield]][updated]
![Reported Installations][installations-shield]
![Project Stage][project-stage-shield]
[![License][license-shield]][licence]

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

[![Github Actions][github-actions-shield]][github-actions]
![Project Maintenance][maintenance-shield]
[![GitHub Activity][commits-shield]][commits]

## About

Tailscale is a zero config VPN, which installs on any device in minutes,
including your Home Assistant instance.

Create a secure network between your servers, computers, and cloud instances.
Even when separated by firewalls or subnets, Tailscale just works. Tailscale
manages firewall rules for you, and works from anywhere you are.

## Installation

1. In Home Assistant, go to **Settings** -> **Apps** -> **Install app**.
1. In the **...** menu at the top right corner click **Repositories**, add
   `https://github.com/lmagyar/homeassistant-addon-tailscale` as repository.
1. Find the "Tailscale with features" app and click it. If it doesn't show
   up, wait until HA refreshes the information about the app, or click
   **Check for updates** in the **...** menu at the top right corner.
1. Click the "INSTALL" button.

## Documentation

For more details, please see the app's [Documentation][Documentation] pages.

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[commits-shield]: https://img.shields.io/github/commit-activity/y/lmagyar/homeassistant-addon-tailscale.svg
[commits]: https://github.com/lmagyar/homeassistant-addon-tailscale/commits/main
[Documentation]: https://github.com/lmagyar/homeassistant-addon-tailscale/blob/main/tailscale/DOCS.md
[github-actions-shield]: https://github.com/lmagyar/homeassistant-addon-tailscale/workflows/Publish/badge.svg
[github-actions]: https://github.com/lmagyar/homeassistant-addon-tailscale/actions
[installations-shield]: https://img.shields.io/badge/dynamic/json?label=reported%20installations&query=$[%2709716aab_tailscale%27].total&url=https%3A%2F%2Fanalytics.home-assistant.io%2Faddons.json
[license-shield]: https://img.shields.io/github/license/lmagyar/homeassistant-addon-tailscale.svg
[licence]: https://github.com/lmagyar/homeassistant-addon-tailscale/blob/main/LICENSE
[maintenance-shield]: https://img.shields.io/maintenance/yes/2026.svg
[project-stage-shield]: https://img.shields.io/badge/project%20stage-beta-orange.svg
[releases-shield]: https://img.shields.io/github/tag/lmagyar/homeassistant-addon-tailscale.svg?label=release
[releases]: https://github.com/lmagyar/homeassistant-addon-tailscale/tags
[updated-shield]: https://img.shields.io/github/last-commit/lmagyar/homeassistant-addon-tailscale/main?label=updated
[updated]: https://github.com/lmagyar/homeassistant-addon-tailscale/commits/main
[warning_stripe]: https://github.com/lmagyar/homeassistant-addon-tailscale/raw/main/images/warning_stripe_wide.png
[community_app]: https://github.com/hassio-addons/app-tailscale
