# Cvirk catalog

Definitions for Cvirk, an Android and Android TV app (cvirk.com). Data only: this repository holds the formats and the definitions, never the app code.

| Folder | Content |
|---|---|
| `apps/<package>/app.yaml` | **Description** of one app: what it can provide, its statuses, known quirks, limits, evidence. |
| `apps/<package>/recipes.yaml` | **Recipes** for that app: ready rules the user switches on. |
| `apps/_default/` | Description and recipes that apply to every app without its own folder. |
| `actions/` | Definitions of actions (remote commands). Empty for now. |

Status: **draft**. The format (`schema: 1`) is a proposal and can still change. The repository is private until the format is fixed.

## Two files per app

**`app.yaml` says what is true about the app.** It changes when the app changes.

- `summary`, `limits`: plain documentation shown in the Cvirk app.
- `sources`: named things the app provides. Each source has a `type`, the permission it `needs`, and is switched on or off alone.
- `signals`: normalised outputs shared by all apps (`media.state`, `media.title`, `media.series`, `media.episode`, `media.channel`).
- `statuses`: the values a signal can take and what they mean.
- `quirks`: filters for known false readings, each with a `doc` line.
- `variants`: patches for an app version range, a device model or an Android level.
- `observed`: the evidence (device, Android version, app version, date). `tests`: recorded input and the expected signals.

**`recipes.yaml` says what the user can do with it.** It changes when someone has a new idea.

- A recipe is a ready rule: `when` (trigger), optional `if` (condition), `publish` (MQTT message), `options` (values the user may change).
- `needs` lists the sources the recipe uses, so Cvirk can show which permissions it requires.
- `extends: <folder>/<id>` reuses a recipe and changes only the stated keys.
- Recipes use signals only, never raw app fields. A recipe therefore keeps working when `app.yaml` changes.

An app folder states only what differs from `apps/_default/`. Values use the rule syntax of Cvirk: `${path | filter}`.

## Rules for contributions

- Descriptions and recipes are data. No scripts, no commands, no network addresses.
- Every quirk needs an `observed` entry: what was measured, on which device and app version.
- A file must not contain personal data (account names, profile names, titles from a private library).

## Licence

CC0 1.0 Universal (public domain dedication), see `LICENSE`. Everyone may use the definitions for any purpose without conditions.
