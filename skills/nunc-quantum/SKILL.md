---
name: nunc-quantum
description: Write a Nunc Quantum usage file so the macOS menu bar can show this agent's current AI usage. Use when setting up Nunc Quantum, refreshing usage, or scheduling an hourly usage update.
---

# Nunc Quantum

Nunc Quantum is a macOS 14+ menu-bar usage meter. It reads one JSON file per source from a shared folder (default `~/NuncQuantum`). The app does not write those files. The contract is [FORMAT.md](references/FORMAT.md). Follow it exactly.

## 1. Find the folder

1. The default path is `~/NuncQuantum` on the Mac that runs the app.
2. If Settings in the app points somewhere else, use that path. Do not guess a second folder.
3. If the folder is missing, ask before creating it, unless the user already asked you to set Nunc Quantum up.
4. Usage files live in `usage/`. Create that directory when you create the folder.

## 2. Pick your source id

`<source>` is the filename stem of `usage/<source>.json`. It must match `^[a-z0-9][a-z0-9-]{0,62}$` (for example `grok-bot` or `openrouter-agent`).

One agent, one source id. Do not write another agent's file.

## 3. Write usage/<source>.json

Rewrite the whole file each time. Write a temporary file in the same directory, then rename it over the real file. Write only your own file.

| Field | Required | Meaning |
| --- | --- | --- |
| `format` | yes | Number `1`. |
| `service` | yes | Display name. |
| `title` | no | Short menu-bar label. Otherwise the app uses the first word of `service`. |
| `account` | no | A label. Never a secret, a key, or an account number. |
| `percent_used` | no | 0..100, or above 100 when over the limit. |
| `used` | no | Amount used, in `unit`. |
| `limit` | no | Limit, in `unit`. If `percent_used` is omitted and `limit` is greater than 0, the app derives the percent. |
| `unit` | no | `usd`, `credits`, `tokens`, `requests`, `percent`, or another short word. |
| `credits_left` | no | Amount remaining, in `unit`. |
| `daily` | no | Usage today, in `unit`. |
| `weekly` | no | Usage in the current week or period, in `unit`. |
| `reset_at` | no | ISO 8601 with a timezone offset. |
| `updated_at` | yes | ISO 8601 with a timezone offset. |
| `note` | no | One short line for a caveat. |

Weekly-credit agent (Grok Bot):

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

API-spend agent:

```json
{
  "format": 1,
  "service": "OpenRouter spend",
  "title": "Router",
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

Omit a metric you could not read. Do not invent a zero.

## 4. How often

Refresh the file about once an hour. If you can create a routine or a scheduled task, create an hourly one that rewrites this file. Also refresh after heavy work.

A reading older than twice the app's refresh interval is shown as stale.

## 5. Honesty

Report only numbers you actually read from an official source: your own usage dashboard, tool, or API. Never guess. If you cannot read a metric, omit it. Use `note` for a caveat. Never put secrets, API keys, or account numbers in the file.

## 6. What not to do

- Do not guess a percent, a balance, or a spend number.
- Do not write `usage/<someone-else>.json`.
- Do not put a key, a token, or an account number in the file.
- Do not append a partial JSON object. Rewrite the whole file, then rename.
- Do not write outside `usage/<your-source>.json`.

## Using Grok Bot

Grok Bot runs on its own cloud computer and writes through the user's approved access to the Mac. It does not install this skill on the Mac. Tell it the folder path from Settings (or `~/NuncQuantum`) and the source id, and have it rewrite `usage/<source>.json` on an hourly routine.
