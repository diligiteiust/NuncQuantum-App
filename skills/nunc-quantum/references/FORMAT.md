# Nunc Quantum usage folder

This is the contract for `<folder>/usage/<source>.json`. Format version 1. The app reads these files. It creates `<folder>/usage/` on first launch when the folder does not exist, and it does not write usage files after that.

The default folder is `~/NuncQuantum`. If Settings points somewhere else, use that path.

## File name

`<source>` is the filename stem. It must match `^[a-z0-9][a-z0-9-]{0,62}$`. Any other file is ignored. Files larger than 64 KB are skipped.

## Object

A JSON object. Unknown keys are ignored.

| Field | Required | Meaning |
| --- | --- | --- |
| `format` | yes | Number `1`. Any other value is an unsupported-format row. |
| `service` | yes | Display name, for example `Grok Bot weekly credits`. |
| `title` | no | Short menu-bar label, for example `Grok`. When it is missing, the app uses the first word of `service`. |
| `account` | no | A label. Never a secret, a key, or an account number. |
| `percent_used` | no | Number, normally 0..100. Values above 100 mean over the limit. |
| `used` | no | Amount used, in `unit`. |
| `limit` | no | Limit, in `unit`. When `percent_used` is missing and `limit` is greater than 0, the app uses `used / limit * 100`. |
| `unit` | no | `usd`, `credits`, `tokens`, `requests`, `percent`, or another short word. `used`, `limit`, `credits_left`, `daily`, and `weekly` are all in this unit. |
| `credits_left` | no | Amount remaining, in `unit`. |
| `daily` | no | Usage today, in `unit`. |
| `weekly` | no | Usage in the current week or billing period, in `unit`. |
| `reset_at` | no | ISO 8601 timestamp with a timezone offset. |
| `updated_at` | yes | ISO 8601 timestamp with a timezone offset. |
| `note` | no | One short line. |

A reading is stale when `now - updated_at` is greater than twice the refresh interval (one hour by default). The exact boundary is still fresh. A future `updated_at` is shown as-is and is not stale.

The menu bar shows `<title> <rounded percent>%` when `percent_used` is present. Otherwise it shows `credits_left`, then `used`. US dollars are `$3.40`. Other units are `<number> <unit>`. A stale reading has a trailing `?`.

## Examples

Weekly credits:

```json
{
  "format": 1,
  "service": "Grok Bot weekly credits",
  "title": "Grok",
  "account": "work",
  "percent_used": 42,
  "used": 42,
  "limit": 100,
  "unit": "credits",
  "credits_left": 58,
  "daily": 6,
  "weekly": 42,
  "reset_at": "2026-03-16T00:00:00Z",
  "updated_at": "2026-03-10T15:04:05Z",
  "note": "Read from the Grok usage page"
}
```

API spend:

```json
{
  "format": 1,
  "service": "OpenRouter spend",
  "title": "Router",
  "percent_used": 18,
  "used": 93.45,
  "limit": 500,
  "unit": "usd",
  "credits_left": 406.55,
  "daily": 12.10,
  "weekly": 93.45,
  "reset_at": "2026-03-16T00:00:00Z",
  "updated_at": "2026-03-10T15:04:05Z",
  "note": "Key budget from the OpenRouter key endpoint"
}
```

Write the whole file each time: write a temporary file in the same directory, then rename it over `usage/<source>.json`. Write only your own file.
