# Antigravity

[Google Antigravity](https://antigravity.google/) is Google's agentic IDE and CLI (`agy`).

Implementation: `antigravity()` in `src/live.rs`. Limits only, and only with `--live` or confirmed TUI `l`.

## No local data

- Conversations (`~/.gemini/antigravity*/conversations/*.pb`) are protobuf with no readable usage fields, so there are no tokens or cost.
- Quota isn't stored on disk, so there are no offline limits.

## Source: `agy usage --json`

The [documented](https://antigravity.google/docs/cli/commands/usage/) script interface (agy 1.5.22+):

```sh
AGY_CLI_DISABLE_AUTO_UPDATE=true agy --log-file /dev/null usage --json
```

- Run from `PATH`, stdin and stderr null, stdout capped at 1 MiB, killed after 15s.
- The environment variable stops agy from updating itself; `--log-file /dev/null` stops it from writing a log. `--log-file` is a global flag and must come before `usage`.
- agy refreshes its own login; toknote reads no Google credentials.
- agy not on `PATH`: Antigravity is skipped silently. Non-zero exit, timeout, unparsable output or `status != "SUCCESS"`: `antigravity: agy usage failed; run agy to sign in`. agy's error text is never printed.
- Fails for accounts where Antigravity isn't offered (`Eligibility check failed`), even when the IDE shows quota.
- Takes about 2s; the 60s live cache avoids repeat runs.

### Output (fields toknote reads, agy 1.5.32)

```json
{
  "status": "SUCCESS",
  "command": {
    "data": {
      "groups": [
        {
          "name": "Gemini Models",
          "buckets": [
            {"id": "gemini-weekly", "window": "weekly", "remaining_fraction": 0.066, "reset_time": "2026-12-20T02:58:47Z", "disabled": null},
            {"id": "gemini-5h", "window": "5h", "remaining_fraction": 0.54, "reset_time": "2026-12-17T07:41:02Z", "disabled": null}
          ]
        },
        {
          "name": "Claude and GPT models",
          "buckets": [
            {"id": "3p-weekly", "window": "weekly", "remaining_fraction": 0, "reset_time": "2026-12-21T20:31:43Z", "disabled": null},
            {"id": "3p-5h", "window": "5h", "remaining_fraction": 1, "reset_time": null, "disabled": true}
          ]
        }
      ]
    }
  }
}
```

Other keys (`response`, `usage`, names, descriptions) aren't declared.

## Mapping

| Bucket                  | `pool` | Label        | `window` |
| ----------------------- | ------ | ------------ | -------- |
| `gemini-5h`             | `gemini` | `Gemini`     | `5h`     |
| `gemini-weekly`         | `gemini` | `Gemini`     | `7d`     |
| `3p-5h`                 | `3p`   | `Claude+GPT` | `5h`     |
| `3p-weekly`             | `3p`   | `Claude+GPT` | `7d`     |

- `used_pct = (1 − remaining_fraction) × 100`, clamped to 0–100.
- `disabled: true` buckets are skipped. agy disables a pool's 5h bucket once its weekly limit is spent and reports it as `remaining_fraction: 1` with no reset; showing `0% used` would mislead.
- Unknown bucket id prefixes or windows are skipped.
- Rows sort by pool (Gemini first), then 5h before 7d.

## Not used: the Cloud Code endpoint

agy reads quota from `POST https://daily-cloudcode-pa.googleapis.com/v1internal:retrieveUserQuotaSummary` with agy's OAuth token. toknote doesn't call it: it's undocumented, Google has said third-party quota reads aren't supported on consumer plans, and it would mean reading and expiry-checking agy's credentials.
