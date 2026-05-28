# Fix peer tracking disabled by default; include endpoint history in backup/restore

## Repository
- [`WGDashboard/WGDashboard`](https://github.com/WGDashboard/WGDashboard)

## Date
- 29-05-2026

## Category
- Cybersecurity Tooling

## Contribution Type
- Bug Fix

## Problem

Peer endpoint history and traffic tracking silently stopped recording for all users after a prior commit introduced a global `peer_tracking` config gate in the background thread. The default value for this new key was set to `"false"`. The initialization logic only writes a default when the key does not yet exist in the config file, so every new install and every upgrade from a version without this key received tracking disabled with no visible indication to the user or operator. Prior to this change, tracking was always active and governed only by per-configuration flags (`PeerTrafficTracking`, `PeerHistoricalEndpointTracking`), which both default to `True`.

Three additional pre-existing defects compounded the regression:

1. `peersHistoryEndpointTable` was the only SQLAlchemy `Table` definition in `createDatabase()` missing `extend_existing=True`. Calling `createDatabase()` more than once on the same `metadata` instance — as occurs during every `restoreBackup()` call — raised `InvalidRequestError` for this table while all others succeeded silently.
2. `__dropDatabase()` did not include `_history_endpoint`, so old rows persisted across restore operations.
3. `__dumpDatabase()` did not include `_history_endpoint`, so endpoint history was permanently lost in every backup cycle.

## Solution

1. Changed the default for `peer_tracking` from `"false"` to `"true"` in `DashboardConfig.py`, restoring pre-regression behaviour. Existing installs with an explicit value in their config file are unaffected.
2. Added `extend_existing=True` to `peersHistoryEndpointTable`, consistent with every other table definition in `createDatabase()`.
3. Added `_history_endpoint` to `__dropDatabase()` so stale rows are cleared before a restore.
4. Added `peersHistoryEndpointTable` to `__dumpDatabase()` so endpoint history is included in backup files and survives backup/restore cycles.
5. Removed a debug `print()` statement that fired every 10 seconds per active configuration once tracking was enabled.

## Outcome

Peer traffic and endpoint history recording is restored for all users on new installs and upgrades. Backup and restore operations now handle the endpoint history table consistently with all other tracking tables. No schema changes, no API changes, no breaking changes.

## Contribution Links
- PR: https://github.com/WGDashboard/WGDashboard/pull/1288
- Issue / Discussion: https://github.com/WGDashboard/WGDashboard/issues/1275
- Commit: https://github.com/ViperNetwork/WGDashboard/commit/fac4f19b37aac811b32d214bb21846f0600a0d41
