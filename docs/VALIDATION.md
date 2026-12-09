# Test notes

These are earlier checks recorded in the full game workspace, before the
shared matchmaking and camera modules were added to `main`. They aren't a new
test run of this checkout.

## Matchmaking

- Built lobby and race Rojo projects successfully.
- Generated and parsed both sourcemaps.
- Exercised Solo and Online requests in Studio dry-run mode.
- Confirmed malformed modes are rejected server-side.
- Confirmed duplicate requests and late cancellation have explicit states.
- Confirmed live teleport calls remain behind configuration and Studio guards.
- Confirmed the race runtime validates schema, source, expected users, payload
  age, destination, and reserved-server state.

## Ceremony camera

- Measured visible stage parts and active participant bounds.
- Reserved screen space below the results banner.
- Prevented camera zoom changes caused by animation breathing and posing.
- Exercised the ceremony view across multiple participant slots.

## Shared modules on main

- The matchmaking and camera sample files contain no production Place IDs,
  Roblox asset IDs, credentials, API keys, or tokens.
- The example runtime configuration defaults to `false`.
- The initial module update added no Roblox Place, model, image, texture, audio,
  or video files. The README now includes a later development screenshot.
- Existing tracked game snapshots and basket-development assets remain part of
  the repository history; they were not re-uploaded or changed in this pass.

`tests/MatchProtocol.spec.luau` checks a valid payload and rejection of duplicate
users, mismatched counts, a wrong schema, and an unsupported mode. It uses Roblox
services and needs the shared modules mapped in Studio. It wasn't rerun as
part of this documentation edit.

The Studio dry-run checks above don't establish that a real group completed
the entire queue-to-teleport flow. Earlier UI checks confirmed queue entry and
cancellation separately. Later local build work is also ahead of this public
source snapshot.
