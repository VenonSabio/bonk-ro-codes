# codes.json schema (version 1)

The BONK RO game servers download `codes.json` from
`https://raw.githubusercontent.com/VenonSabio/bonk-ro-codes/main/codes.json`
without a token and read it as described here. The game server is written
against this schema: change it only together with the game.

## Example

```json
{
  "schema": 1,
  "codes": {
    "WELCOME": {
      "enabled": true,
      "rewards": { "bonks": 500 },
      "maxUsesPerPlayer": 1,
      "label": "Welcome code"
    },
    "UPDATE2027": {
      "enabled": false,
      "rewards": { "bonks": 1000 },
      "maxUsesPerPlayer": 1,
      "startsAt": "2027-01-01T00:00:00Z",
      "expiresAt": "2027-12-31T23:59:59Z",
      "label": "Example: next update (disabled)"
    }
  },
  "hashed": {}
}
```

## Top level

| Key | Required | Meaning |
|---|---|---|
| `schema` | yes | always `1` |
| `codes` | yes | plain codes: code name → entry (`{}` when empty) |
| `hashed` | yes | secret codes: hash → entry (`{}` when empty) |

## Code names (keys of `codes`)

- They are normalized: uppercase; spaces, tabs and newlines removed; allowed
  characters `A-Z 0-9 - _`; length 3–32.
- What a player types is normalized the same way, so `welcome`, ` Welcome `
  and `WEL COME` all redeem `WELCOME`.

## Entry fields

| Field | Required | Meaning |
|---|---|---|
| `enabled` | yes | boolean |
| `rewards` | yes | object with at least one key (see below) |
| `maxUsesPerPlayer` | no | integer 1–100, default 1 |
| `startsAt`, `expiresAt` | no | ISO-8601 UTC, `YYYY-MM-DDTHH:MM:SSZ` |
| `userIds` | no | array of positive integers; exclusive code, only these Roblox users may redeem it |
| `maxTotalUses` | no | integer 1–10000; global cap across all players |
| `label` | no | admin note, at most 80 characters; never shown to players |

## Rewards

Allowed keys (the allowlist is the `REWARDS` table at the top of
`tools/codes.py` in the private `bonk-ro` repo):

| Key | Value |
|---|---|
| `bonks` | integer 1–100000, the game's currency |
| `items` | array of 1–10 cosmetic ids such as `"TitleFirstBonk"`; the server checks them against the catalog |
| `xpBoostMinutes` | integer 1–1440 |

## `hashed`

- Maps the lowercase hex SHA-256 of the UTF-8 string
  `"bonkro-code:v1:" + NORMALIZED_CODE` to an entry with the same fields.
- Use it for exclusive or secret codes: the plain code never appears in the repo.
- Test vector: `example` → normalized `EXAMPLE` → SHA-256 of
  `bonkro-code:v1:EXAMPLE` =
  `96921e0818007db8c0793e0008335c277280eda7b495bf44f2f8fa13b029ca59`.
- The hashes are public, so a short or guessable secret code can be found by
  hashing guesses. Use 12 or more random characters.

## Extra checks done by `tools/codes.py validate`

These go beyond the schema to catch editing mistakes early:

- Keys of `codes` must already be written normalized (`WELCOME`, not `welcome`).
- Keys of `hashed` must be 64 lowercase hex characters.
- A code can't be in both `codes` and `hashed` (the tool normalizes and hashes
  each plain code to compare).
- Unknown top-level keys, entry fields and reward keys are errors, so typos
  such as `expiresat` don't pass silently.
- Numbers must be whole numbers written without quotes (`500`, not `500.0` or `"500"`).
- Times must be real dates (no `2027-02-30T00:00:00Z`), and `startsAt` must be
  before `expiresAt`.
- `userIds` and `items` can't be empty or list the same value twice; user ids
  are at most 2^53 − 1, item ids use `A-Z a-z 0-9 _ . -` (at most 64 characters).
- The same key twice inside one JSON object is an error.
- A label under `hashed` must not contain the secret code.
- The file must be UTF-8 without a BOM.

The tool writes the file with 2-space indentation, sorted keys and a trailing
newline. Files edited by hand don't need that layout.
