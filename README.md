# Cvirk catalog

Definitions for Cvirk, an Android and Android TV app (cvirk.com). Data only: this repository holds the formats and the definitions, never the app code.

| Folder | Content |
|---|---|
| `apps/` | One profile per Android app: what can be read from it, source by source, with the known quirks. |
| `actions/` | Definitions of actions (remote commands) the app can offer. Empty for now. |

Status: **draft**. The format (`schema: 1`) is a proposal and can still change. The repository is private until the format is fixed.

## App profile

- File name = Android package name, for example `apps/com.wbd.stream.yaml`.
- `apps/_default.yaml` applies to every app without a file. A profile states only what differs from the default.
- `sources`: named things the app provides. Each source has a `type` and is switched on or off alone.
- `signals`: normalised outputs shared by all apps (`media.state`, `media.title`, `media.series`, `media.episode`, `media.channel`).
- `quirks`: filters for known false readings.
- `variants`: patches for an app version range, a device model or an Android level.
- `observed`: the evidence behind the profile (device, Android version, app version, date).
- `tests`: recorded input and the expected signals.

Values use the rule syntax of Cvirk: `${path | filter}`.

## Rules for contributions

- Profiles are data. No scripts, no commands, no network addresses.
- Every quirk needs an `observed` entry: what was measured, on which device and app version.
- A profile must not contain personal data (account names, profile names, titles from a private library).

## Licence

CC0 1.0 Universal (public domain dedication), see `LICENSE`. Everyone may use the definitions for any purpose without conditions.
