# Next Improvements

This document records the rationale and boundaries for the next Steam and managed-storage deliveries. GitHub issues own their acceptance criteria and completion state; `ROADMAP.md` owns delivery order.

## Steam playtime and activity

Tracked by [#42](https://github.com/SergioGL-14/GameVault/issues/42).

Confirmed Steam library refreshes retain provider playtime and last activity. GameVault sums the last known playtime of retained ownerships into one visible total unless the user has explicitly edited it; the manual value then remains authoritative. Inactive ownerships and disconnected accounts retain their evidence. The latest known activity appears in the game detail.

The schema 10 migration protects existing playtime values greater than zero. Existing zeros remain unprotected because their origin does not establish whether the user edited them manually.

Application type, supported features, categories, language capabilities, age information, and content descriptors remain pending in #42. Known non-game application types may be hidden without deleting their canonical records or ownership history, while unknown types remain visible.

This work does not add separate per-platform totals, IGDB, social activity, friends, reviews, purchasing, or a statistics dashboard.

## Managed-image cleanup

Tracked by [#45](https://github.com/SergioGL-14/GameVault/issues/45).

Managed images can outlive a cancelled edit, replacement, metadata refresh, or deleted record. Immediate deletion is unsafe because one file may be referenced by several fields or records and an import may still be publishing it.

Automatic cleanup must take a complete snapshot of managed references in SQLite and remove only strict managed-image files with no references. Game covers, game backgrounds, profile avatars, and profile backgrounds all participate in the reference set. Active imports and recent temporary files require protection. Files outside the managed directory, malformed names, remote URLs, and directories are never cleanup candidates.

Cleanup should run at a safe application lifecycle point, remain bounded, and report filesystem failures without blocking startup or changing database references. Content-hash deduplication and configurable cache quotas remain separate concerns.

## Scheduled Steam ownership refresh

Tracked by [#44](https://github.com/SergioGL-14/GameVault/issues/44).

Ownership synchronization calls `GetOwnedGames` and can activate or retire ownership records. It is different from startup metadata resumption, which only completes AppIDs from an ownership snapshot the user already confirmed and never asks Steam for a new library.

The current manual flow remains the default because ownership changes may contain ambiguous matches, private-profile failures, unexpectedly empty responses, expired authentication, or rate limits. A later scheduled flow must therefore be explicitly enabled, run only while GameVault is open, reuse complete-snapshot validation, and queue ambiguity for user review instead of applying it silently.

Scheduled ownership work must not overlap manual refresh, metadata enrichment, or account mutation. It needs conservative backoff and visible last-attempt, last-success, pending-review, and failure states. It does not imply background execution while GameVault is closed, realtime Steam events, scheduled achievement refresh, multiple accounts, cloud notifications, or a backend scheduler.

## Delivery order

1. Complete the remaining Steam store-record expansion in #42.
2. Add safe automatic managed-image cleanup in #45.
3. Keep opt-in scheduled ownership refresh in #44 as a later delivery until automatic ownership changes are a demonstrated need.
