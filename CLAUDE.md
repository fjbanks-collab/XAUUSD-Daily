# XAUUSD-Daily routine — notification policy

This repo is used by a scheduled task ("XAUUSD-Daily") that runs a pre-London
4-vote XAUUSD assessment each morning and commits the report to `reports/`
and `LATEST.md`.

**Do not send a push notification (the `PushNotification` tool) when this
routine fires.** The user found the daily pings pointless and asked to have
them turned off (2026-12-23) — most days land on STAND ASIDE and a repeat
notification saying "still nothing to do" isn't worth the interruption.

Still do, every time the routine fires:
- Run the full analysis exactly as the scheduled prompt describes.
- Write `reports/<date>-xauusd.md` and overwrite `LATEST.md`.
- Commit and push as instructed.

Just skip the `PushNotification` call at the end — the report lives in the
repo and that's enough. If the user later asks to be notified again (e.g.
only on a stance flip or a composite crossing ±3), update this file rather
than reverting to notifying every day.
