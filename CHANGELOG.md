# Changelog

## Unreleased

- Dev tooling only: root `overrides` pin `glob` to `^14.0.6` (per parent: `mocha`, `globby` under
  `source-licenser`) and `minimatch` 7.x to 11.0.9 to `^11.0.10`, closing the 6 moderate dev-only
  advisories on `glob` and `minimatch`. `npm audit`: 0. Nothing shipped changes.

## 0.10.1 - 2026-12-11

- Security: the `pryv` library dependency moves from 3.20.0 to 3.24.0 (`^3.24.0`). `pryv` 3.22.0 fixed
  how an API endpoint is read: an endpoint holding an `@` after its host (in the path, query or
  fragment) made the library call another host than the one the endpoint names, with the token;
  and `Service.buildAPIEndpoint`, which the sign-in and the backup folder name use, accepted a
  username that could move the endpoint, and the password sent to it, to another host or path. A
  username is now letters, digits and `-` only, and an ambiguous endpoint is refused. No change in
  how the tool is used; `pryv` 3.21 to 3.24 are otherwise additive for what it calls.
- CLI: `scripts/start-backup.js` with a username that cannot be placed in an API endpoint (white
  space, `/`, `.`, `@`, ...) now stops with `Invalid username` and exit code 1, before the sign-in;
  with the stricter library it would otherwise end on an unhandled error. The restore script
  already reported it through its sign-in step.

## 0.10.0 - 2026-11-27

- Sign-in: an account with multi-factor authentication active can be backed up and restored.
  Before, the sign-in stopped at the platform's `MfaRequiredError`. The backup and restore scripts
  now ask for the one-time code: the code from the authenticator app (TOTP), or the code sent by
  SMS, where an empty line sends a new SMS (up to 3 per sign-in; a request the platform refuses,
  at most one per 30 seconds, is reported and the prompt stays). A wrong code can be typed again,
  up to 3 attempts. The code must be typed in a terminal: from a pipe the step stops with a
  message. Recovery codes are not accepted, since on the platform a recovery code turns
  multi-factor authentication off on the account; the scripts point a person who lost their
  second factor to the recovery in their account app.
- CLI: the backup and restore scripts stopped at their first question with
  `TypeError: read is not a function` (the `read` 5 package exports `{ read }`); they ask their
  questions again.
- CLI: when the input ends before an answer (end of a pipe, Ctrl-D), the scripts stop with a
  message and a non-zero exit code; they used to exit with code 0 and no message.
- A failed sign-in or a failed backup run is printed once instead of twice: `start()` and
  `Backup.run()` no longer log the error they pass to their callback (the CLI prints it).
  `scripts/kickstart.js` now reports a failure instead of "Backup completed".
- CLI: `scripts/start-restore.js` on a folder without `streams.json` stopped after the sign-in
  with a raw `ENOENT` and a stack trace. It now says, before any question, that the folder is not
  a complete backup and that `streams.json` is missing, and exits with code 1.
- Library: `start()` / `signInToPryv()` take `mfaCode` (one attempt; a blank one counts as
  absent) or `onMfaRequired` (async, returns the code, receives `{ method, resend, attempt,
  maxAttempts, previousError }`; `maxAttempts` a positive integer, 3 by default). Without
  either, the `MfaRequiredError` is passed on as before. The flow is exported as
  `signInWithMfa(service, username, password, appId, origin, handlers)` (browser-isomorphic), with
  `isMfaRequired` and `LOST_FACTOR_HINT`. The password, the code and the MFA token are never
  printed.

## 0.9.0 - 2026-10-27

- Restore: an event with a single attachment gets its attachment back under its original file
  name. It used to be uploaded under the backup's on-disk name `<eventId>_<fileName>`, so
  `report.pdf` came back as `<eventId>_report.pdf` (content unchanged). Events with one or several
  attachments now go through the same upload, one file part per attachment, each named with its
  `fileName` and typed with its recorded `type`; files are read from disk as the upload is sent
  instead of being loaded into memory first.
- Requires Node 20 or later (`engines` was `>=18`). The `pryv` dependency already required Node
  20, so the tool never ran on Node 18.
- Development: `npm run lint` checks the code with ESLint and neostandard (semicolons), and the
  sources follow that style. The style pass changes no behaviour; separately, the per-stream
  attachment folder path, which still called a removed dependency (`mkdirp`), now creates its
  folder with `fs.mkdirSync` (that path is not reached by today's backups).

## 0.8.2 - 2026-10-13

- Backup: incremental runs and the audit log are written page by page as they are read, instead of
  being collected in memory and written in one piece. With the Node writer (CLI), memory no longer
  grows with the number of changes since the previous run or with the size of the audit log (a large
  audit log could exhaust memory); a browser writer still holds each file until it is complete, but
  no longer the parsed objects as well. A write error (disk full) now fails the run cleanly instead
  of crashing the process. `onEvents` now receives one batch per page. A run that fails part-way closes its file as
  valid JSON with `"incomplete": true` (the run state is not advanced, so the next run reads the
  same changes again); restore uses what such a file holds and says so. The file format is
  otherwise unchanged.

## 0.8.1 - 2026-10-12

Incremental runs and the audit log no longer stop at 20 rows. Output file names are unchanged,
except that an incremental audit fetch now gets its own file.

- Backup: incremental runs collect every event changed or deleted since the previous run. Before,
  the incremental request carried no time range and no `limit`, so the server applied its default
  cap of 20: an incremental run kept at most 20 changed events and 20 deletions and silently dropped
  the rest, and the next run's threshold moved past them. Events and deletions are now read in
  explicit pages, with bounds that neither skip nor repeat rows sharing a timestamp, including
  running events, and the file is written once every page is read. On an engine that ignores the
  limit for deletions, the deletions take one or two requests. The file format
  (`events-incremental-<TS>.json` with `events`, `eventDeletions` and `meta`) is unchanged.
- Backup: the audit log is complete. Its request had the same missing bounds, so `audit_logs.json`
  held at most 20 audit rows, on the first run as on later ones; audit rows are now read in pages
  too. An incremental run used to overwrite `audit_logs.json` with only the rows changed since the
  previous run; it now writes them to `audit_logs-incremental-<TS>.json` and keeps the earlier
  file. The audit request no longer asks for deletions: the server only reports deletions of the
  account's own events, which the events backup already carries.
- Backup: the next incremental threshold comes from the server's clock (`meta.serverTime` of an
  `access-info` call made before any data is read) instead of the local clock. A local clock ahead
  of the server made the next run skip changes the server stamped during the run. The local clock
  is used, with a log line, only if that call fails or carries no `meta.serverTime`.
- Backup: incremental runs include trashed events whatever `includeTrashed` says, so an event
  trashed since the previous run reaches the backup, and restore recreates it trashed instead of
  keeping the earlier, untrashed copy. `includeTrashed` still decides whether the first run and the
  audit log include trashed items.

## 0.8.0 - 2026-10-08

Restore reports what the target refused and exits non-zero on any refusal, restores account fields
through the methods meant for them, and handles backups with incremental runs. Backup output is
unchanged.

- Restore: refused calls are no longer silent. A batch call answers each item with a result or an
  error and never fails as a whole, so a restore could have every item refused and still exit 0.
  Restore now prints a per-resource summary (ok / refused / skipped, first refusals with their
  reason) and the CLI exits non-zero when the target refused anything. The `res_<resource>.log`
  files are still written.
- Restore: streams and events in server-managed namespaces (ids starting with `:`) are no longer
  posted back through `streams.create` / `events.create`. Before, a personal-token backup carried
  the account fields as events and restore wrote some of them (language, editable operator-declared
  fields) through the events API, bypassing `account.update`.
- Restore: account fields are restored deliberately. Language and the primary email come from
  `account.json` through `account.update` (a primary email already used on the target is reported
  and skipped); additional addresses are re-added as pending only with
  `--restore-secondary-emails` (the target sends each a verification mail); operator-declared
  fields update the target's existing value with `events.update`, and a field the target does not
  allow editing is reported as skipped. Verification state is never restored. (On open-pryv.io
  2.0.0-rc.43 and earlier, operator-declared fields only reach a backup through an incremental run:
  the core stamps them with the time they are read, which is after the first run's last chunk.)
- Restore: backups with incremental runs restore the latest version of each event once, and events
  deleted in a later run are no longer re-created. Before, the oldest copy was created and the newer
  one refused as a duplicate.
- Restore CLI: an unknown `--option` is refused with the usage (exit 2) instead of being ignored,
  and a directory that is not a backup exits 1. Very old backups whose events carry a single
  `streamId` restore again; an event with no stream at all is reported as skipped.
- README: the restore command is `npm run restore -- <path>` (it said `npm start restore`).

- Development dependencies: lockfile refresh clears 3 high and 1 moderate advisory in
  test-only transitive packages (`js-yaml` via mocha, `form-data` and `qs` via
  superagent). No runtime dependency changes.
- Tests: the live-platform test account is now read from `PRYV_BACKUP_TEST_USERNAME`,
  `PRYV_BACKUP_TEST_PASSWORD` and `PRYV_BACKUP_TEST_SERVICE_INFO_URL` (default
  `https://reg.pryv.me/service/info`); no credentials are committed any more. When the
  account is not configured, the suites that need it are skipped with a notice instead
  of timing out, and a failed sign-in now fails the hook with the real error.
- `start()`: a failed sign-in now reaches the callback as an error instead of leaving an
  unhandled promise rejection and never calling back.
- Errors no longer hang: a failed directory creation (`createDirs`), a failed service-info
  read, sign-in or restore in the CLI scripts now reach the callback, and the scripts exit
  non-zero. A synchronous error while starting a backup reaches the callback too.
- License: the repository is BSD-3-Clause, as `package.json` already declared (the
  `LICENSE` file and the README said MIT). License text, file headers and the README footer
  are generated by `npm run license` (`source-licenser`, `.licenser.yml`).
- Subject backups taken against a core that hides MFA state from profile reads no longer
  contain the encrypted MFA secret or the hashed recovery codes: they were never usable
  outside the core that issued them.

## 0.7.1 — Stable re-tag of the browser-isomorphic drainers

No source changes versus 0.7.0 — this is a clean, immutable release tag so
downstream consumers (the sample `pryv-account-backup-webapp`) can pin a stable
reference. The `v0.7.0` tag was moved after its initial cut, which left
downstream lockfiles pinned to a **pre-isomorphic** commit (the old Node-`fs`
`attachments` / `hf-data` / `webhooks-export` drainers), breaking the browser
build. `v0.7.1` is a fixed point that will not drift; consumers should pin it.

## 0.7.0 — Attachments / HFS / webhooks now browser-isomorphic; portable `sync-state.json`

Closes the v0.6.0 webapp coverage gap. The three remaining Node-only resource fetchers (`attachments`, `hf-data`, `webhooks-export`) are refactored to the same `fetch` + `StorageWriter` shape as the v0.6.0 four. The sample browser webapp now offers attachments / HFS / webhooks toggles + a downloadable `sync-state.json` for true cross-session incremental backups.

### Architecture: per-category work refs in the `StateStore`

The `StateStore` interface gains a small ref-tracker on top of the existing kv state:

- `pushRef(category, ref)` — idempotent on `ref.key`; refs carry arbitrary opaque payloads (`{ eventId, attId, fileName, readToken }` for `attachment`, `{ eventId, type }` for `series-event`, `{ accessId, token, type }` for `webhook`)
- `listPending(category)`, `markDone(category, refKey)`, `clearCategory(category)`
- `export()` returns a portable JSON snapshot of the kv state (refs deliberately excluded — they are per-run working data)
- `import(data)` replaces the kv state from a prior `export()` snapshot

Refs flow:

1. **Discover** — `api-resources.toJSONFile` gains an opt-in `onParsed(doc)` tee: when supplied, response bytes are accumulated alongside writing and JSON-decoded at end-of-stream. `events-chunked.download` lifts that into `onEvents(events[])`. The orchestrator wires both hooks to push `attachment` + `series-event` refs (from events) and `webhook` refs (from accesses) into the store as each window streams by.
2. **Drain** — `attachments.download(connection, writer, stateStore, options, cb, log)`, `hf-data.download(...)`, `webhooks-export.download(...)` all read pending refs from `stateStore.listPending(<category>)`, fetch + write each through the StorageWriter, and call `markDone(<category>, ref.key)` per success. An interrupted run resumes on still-pending refs rather than re-downloading completed work.

### Portable `sync-state.json`

At run-end the orchestrator writes a portable `sync-state.json` via the writer:

```json
{
  "format": "pryv-account-backup-sync-state",
  "formatVersion": 1,
  "toolVersion": "0.7.0",
  "createdAt": "<ISO-8601>",
  "kv": {
    "lastRunAt": <UTC-sec>,
    "events.lastModifiedSince": <UTC-sec>,
    "audit.lastModifiedSince": <UTC-sec>,
    "formatVersion": 1,
    "toolVersion": "0.7.0"
  }
}
```

- **CLI:** the file lands in the backup directory alongside the chunked events / accesses / webhooks output. The companion `.sync-state.json` (hidden) keeps the operational store (kv + refs) for the next run; the unhidden `sync-state.json` is the portable artefact.
- **Browser webapp:** the file is included inside the final ZIP. The subject keeps it alongside the ZIPs and re-uploads it at the start of the next visit; the webapp's pre-login state panel offers the upload, and seeds the store via `import()` so subsequent incremental thresholds carry over even when localStorage is cleared / a different browser is used.

### Added

- **`StateStore` ref tracker + portable export/import** — interface methods documented above; implemented in `FolderStateStore` (Node) with eager file flush. The webapp's `LocalStorageStateStore` mirrors the same interface verbatim.
- **`attachments.download` browser-isomorphic** — `fetch(<endpoint>/events/<eid>/<attId>?readToken=<rt>)` + `writer.openWriteStream('attachments/<eventId>_<fileName>')`, piped chunk-by-chunk so multi-GB attachments stream through bounded memory in both flavors. Drains refs from `stateStore.listPending('attachment')`; per-download `markDone` enables mid-run resume.
- **`hf-data.download` browser-isomorphic** — `fetch(<endpoint>/events/<eid>/series)` + `writer.openWriteStream('hf-data/<eid>.json')`. Empty-series 4xx responses are silently marked done so the ref doesn't re-queue indefinitely.
- **`webhooks-export.download` browser-isomorphic** — `fetch(<endpoint>/webhooks)` per access from `stateStore.listPending('webhook')`, aggregated into `webhooks.json`. 401 / 403 on expired tokens is non-fatal.
- **`api-resources.onParsed` tee** — opt-in callback that accumulates response bytes alongside writing and JSON-decodes at end of stream. Memory cost O(body size) — acceptable for chunked-events (≤100 MB / file) and accesses payloads; do not enable for legacy multi-GB single-file fetches.
- **`events-chunked.onEvents` lift** — passes `onParsed` through to `api-resources` and re-emits the parsed `events` array.
- **Migration from pre-v0.7.0 `.state.json`** — `FolderStateStore` auto-loads kv values from the legacy flat-object file on first construction. Next write lands in `.sync-state.json`; the legacy file is left untouched.
- **Adapter ref-tracking tests, isomorphism contract tests for the three new modules, and `api-resources.onParsed` / `events-chunked.onEvents` tests** — 16 new unit tests; total suite now 81 passing.

### Removed

- **`JSONStream` dependency** — `attachments.js` was its only consumer; the refactor walks events from in-memory arrays passed by the orchestrator, so the streaming JSON parser is no longer needed. Closes 3 transitive packages.

### Changed

- **Attachment file layout simplified** — output is always `attachments/<eventId>_<fileName>` (flat). The opt-in stream-path-mirrored layout (`attachments/<streamPath>/<eventId>_<fileName>` via `BackupDirectory.settingAttachmentUseStreamsPath`) is dropped — the previous implementation referenced an undeclared helper and would throw on the first attachment whose `streamId` matched a top-level stream. Stream-path metadata is recoverable from `events*.json` + `streams.json` if a consumer needs the old layout.
- **`Backup.run` now requires a `StateStore`** — pre-v0.7.0 the orchestrator tolerated `state: null` and still ran (in non-incremental mode). v0.7.0 raises a clear error: pass `new FolderStateStore(backupDirectory.baseDir)`. The store is also where per-run refs live, so the orchestration can't drain without it.
- **`accesses-history.download` signature unchanged** (still takes the in-memory accesses array passed by the orchestrator) — this module's payload sequencing was already incompatible with the per-category ref pattern (one fetch per ref produces independent files; queue semantics add no value).
- **CLI behavior unchanged from the operator's perspective.** `scripts/start-backup.js` still prompts the same questions; the orchestration delegates to the new `Backup` class internally.

### Compatibility

- A 0.6.0 backup directory's `.state.json` is auto-migrated to `.sync-state.json` on the next 0.7.0 run; kv values are preserved.
- The `sync-state.json` schema version is `1`. Future versions will bump `formatVersion` and the `StateStore.import(data)` method will reject unsupported versions with a clear error message.
- 0.6.0 `events-YYYY-MM.json`, `audit_logs.json`, `accesses.json`, `accesses-all.json`, `accesses-history/<id>.json` content shapes are byte-identical in 0.7.0.
- The CLI's `require('@pryv/account-backup').start(params, callback)` API is preserved verbatim.

### Operator security note (unchanged)

The backup bundle still includes `profile_private.json` with `profile.mfa = { content, recoveryCodes }`. Treat the disclosure as a password-reset-equivalent secret; transport securely; consider rotating recovery codes after the run completes.

## 0.6.0 — UNRELEASED — Library + CLI split, incremental backup, audit-as-events, browser-isomorphic core

Architectural rewrite around a programmatic library API (`require('@pryv/account-backup').Backup`) consuming pluggable adapters (`StorageWriter` + `StateStore`). The core resource-fetch modules are browser-isomorphic — `fetch` for HTTP, `StorageWriter.openWriteStream` for output. The CLI is preserved as a thin shim; behavior is byte-identical to 0.5.0 on a first run against a fresh backup directory. A sibling `pryv-account-backup-webapp` repository ships the browser-side adapter pair + sample UI.

**Upstream context driving v0.6.0:** the dedicated `/audit/logs` endpoint was **removed** from open-pryv.io on 2026-06-15 (commit `19d1c11f`). v0.5.0 calls this endpoint directly and is now production-broken for the audit-log section against any deployment running that build. v0.6.0 fetches audit via `events.get?streams=[':_audit:accesses',':_audit:actions']` instead — audit is a regular `@pryv/datastore` mounted at `:_audit:*` on every Pryv core. This route continues to work post-removal AND supports `modifiedSince`, which the dedicated endpoint never did.

### Added

- **`Backup` class + adapter interfaces** — new `src/lib/` package exporting `Backup`, `StorageWriter`, `StateStore`, `NodeFsStorageWriter`, `FolderStateStore`. The CLI now constructs these adapters internally; the public `require('@pryv/account-backup').start(params, cb)` callback API is unchanged.
- **Browser-isomorphic resource fetchers** — `api-resources`, `events-chunked`, `audit-as-events`, `accesses-history` now use global `fetch` (Node 18+ / every modern browser) for HTTP and `StorageWriter.openWriteStream` for output, with **zero** Node-only imports reaching the runtime path. esbuild bundles all four modules for the browser in ~12 KB. The Node-only resource fetchers (`attachments`, `hf-data`, `webhooks-export`, `manifest`) stay CLI-only — the v0.6.0 webapp sample does not expose attachments / HFS / webhooks fetches.
- **Incremental backup via `events.get?modifiedSince=T`** — when a `FolderStateStore` (or any `StateStore`) reports a `lastRunAt` from a prior successful run, the events fetch switches to a single incremental round-trip producing `events-incremental-<RUN-TS>.json` instead of the monthly chunked fetch. Deletions are included via `includeDeletions=true`. First-run behavior (chunked monthly `events-YYYY-MM.json`) is preserved.
- **Audit fetched via the standard events API on `:_audit:*` streams** — audit is registered as a regular `@pryv/datastore` on every Pryv core; querying `events.get?streams=[':_audit:accesses',':_audit:actions']&modifiedSince=T` reaches the same data the dedicated `audit.getLogs` endpoint serves, but with `modifiedSince` support for free. The output filename `audit_logs.json` is preserved so any consumer that keyed on it continues to work.
- **State persistence** — successful runs write `lastRunAt`, `events.lastModifiedSince`, `audit.lastModifiedSince`, plus tool + format version to a `.state.json` sentinel in the backup directory. Used to drive the next run's incremental thresholds.
- **Adapter contract tests `[PAAB]`** + **incremental + audit-as-events tests `[PAIB]` / `[PAAU]`** + **isomorphism contract tests `[PALI]`** + **hf-data regression test `[PAHF]`** — 43 new unit tests run without credentials.

### Fixed

- **HFS series data points missing from chunked-events backups** — `hf-data.js` inspected only the legacy `events.json` to discover `series:*` events; on a 0.5.0 backup (which writes chunked `events-YYYY-MM.json` instead), every series-event was silently skipped and the bundle produced zero data points despite the v0.3.0+ design saying it should carry them. Now iterates `BackupDirectory.listEventFiles()` so legacy and chunked file layouts both work. Regression test `[PAHF]` added.

### Changed

- **`scripts/start-backup.js`** unchanged — the CLI prompts and flow are identical to 0.5.0 from an operator's perspective. The orchestration delegates to the new `Backup` class internally.
- **`audit/logs?fromTime=…&toTime=…` dropped** from the metadata-fetch list — replaced by audit-as-events (see above). No behavior change on the output side; the audit_logs.json content is shape-compatible.
- **`https.get` / `fs.createWriteStream` removed from isomorphic modules** — replaced by global `fetch` + `StorageWriter.openWriteStream`. `Backup.run` constructs a `NodeFsStorageWriter` from the legacy `BackupDirectory` once and passes the writer to every per-method module; per-method modules no longer accept a `folder` shortcut.

### Compatibility

- A 0.5.0 backup directory restored against a 0.6.0+ CLI works: the orchestrator detects the missing `.state.json` and falls back to the initial chunked-fetch path. Re-running on top of a 0.5.0 backup directory adds the state file and switches to incremental on subsequent runs.
- The audit_logs.json filename + content shape are preserved; downstream consumers that keyed on the v0.4.0/0.5.0 file layout do not need to change.
- The CLI's `require('@pryv/account-backup').start(params, callback)` API is preserved verbatim.

### Known gaps still open after this release

- Same as 0.5.0 — jurisdiction-per-host inference for CMC counterparties is implementer-side; the backup bundle carries `profile.mfa.recoveryCodes` and must be treated as a password-reset-equivalent secret.

## 0.5.0 — 2026-06-13 — Chunked events + access-history completeness (DSAR)

Three DSAR-completeness items in a single release:

- **Chunked events fetch** — closes the last completeness gap noted in 0.3.0's "Known gaps" section: the single-shot `events?fromTime=…&toTime=…` round-trip is replaced with monthly time-range chunks so multi-GB subjects (long-running research participants, fitness-tracker subjects with years of high-frequency series, etc.) don't time out at the API gateway or OOM the caller's environment.
- **`accesses-all.json` (deletions + expired)** — the disclosure history now covers revoked and expired access tokens, which is what GDPR Art.15(1)(c) (recipients), Art.15(1)(a) (purposes of processing — consent-state-at-time-of-access provenance) and CCPA §1798.110 actually require. The current snapshot (`accesses.json`) is still written as before, so anything that currently keys on `accessId` keeps working.
- **Per-access version history (opt-in)** — `accesses-history/<accessId>.json` per access, fetched via `GET /accesses/<id>?includeHistory=true`. Off by default (O(N) calls); the CLI prompts at startup.

### Added

- **Chunked events fetch.** New module `src/methods/events-chunked.js` probes the subject's earliest and latest event time with two `limit=1` calls (sortAscending=true for the floor, default desc for the ceiling), then iterates monthly UTC-aligned windows. Each window writes its own file `events-YYYY-MM.json` carrying the standard API response shape `{ events: [...], meta: {...} }`. Default chunk size is 1 month; the CLI prompts for an override.
- **`accesses-all.json`** — second fetch of `GET /accesses?includeDeletions=true&includeExpired=true` runs alongside the standard current-snapshot `accesses.json`. The response shape mirrors `accesses.json` and adds an `accessDeletions` array with all soft-deleted (revoked) access rows. Useful when an Art.15 / Art.20 / §1798.110 disclosure needs the full sharing-history view, not just the live-tokens snapshot. (CMC counterparty metadata — `clientData.cmc.counterparty` + `clientData.cmc.apiEndpoint` — was already in `accesses.json` today; the API exposes the full `clientData` field verbatim, so no extra fetch is needed for cross-border narrative.)
- **`accesses-history/<accessId>.json`** — per-access version-history files, opt-in via a new CLI prompt ("Also fetch per-access version history?"). Each file carries `{ access, history: [...], current }` per the `accesses.getOne?includeHistory=true` response shape. Off by default because it's O(N) in the access count; a typical subject has ≤20 accesses, but a long-running deployment may have hundreds. Discharged what was listed as the "Per-access version history" gap.
- **`backup-directory` chunk helpers** — `BackupDirectory#hasEventsData()` returns true when either the legacy `events.json` or any `events-YYYY-MM.json` is present; `BackupDirectory#listEventFiles()` returns all event-data files sorted (legacy first, then chunks). Used by both the backup skip-check and the restore-side concatenation.
- **`BackupDirectory#accessesAllFile`** alongside `accessesFile`; **`BackupDirectory#accessesHistoryDir`** for the per-access version-history directory.
- **`apiResources.toJSONFile`** accepts an optional `filename` override (used by the access-history walker to produce `<accessId>.json` files without leaking the `accesses_…` prefix the resource-derived naming would otherwise create).
- **`[PACE]` + `[PAVH]` test suites** (`test/unit/events-chunked.test.js`) — 12 `[PACE]` tests covering monthly window math (year-boundary crossing, `chunkMonths>1` quarterly chunks, `from==to` instant subject, first/last-window clipping), `formatLabel` zero-padding, and chunk-file discovery, plus 2 `[PAVH]` tests covering the `accesses-all` file path and the `accesses-history` directory path. Run without credentials.

### Changed

- **Restore-side `restoreEvents`** now scans for both legacy `events.json` and any `events-YYYY-MM.json` chunks, concatenates the `events` arrays in sorted order, and buckets into standard / with-attachments / series as before. Backups produced by 0.4.0 and earlier still restore cleanly.
- **CLI `scripts/start-backup.js`** prompts for the events chunk size (default 1 month). The "events already exist" overwrite check now keys on `hasEventsData()` instead of the bare `events.json` path, and deletes all event-data files (legacy + chunks) on full restart.
- **CLI `scripts/start-restore.js`** accepts either a directory carrying `events.json` (older backups) or any `events-YYYY-MM.json` (0.5.0+) as a valid backup source.

### Compatibility

- Backups produced by 0.4.0 and earlier (`events.json` single-file) restore against 0.5.0 with no migration step.
- Manifests produced by 0.5.0 hash each chunk file independently; the integrity verification flow is unchanged (`manifest.verify(rootDir, cb)`).
- `audit/logs?fromTime=…&toTime=…` remains a single-shot fetch in this release — chunking the audit log is a separate concern (the audit row volume is typically orders of magnitude smaller than user events).

### Known gaps still open after this release

- **Jurisdiction inference per counterparty host** — `clientData.cmc.counterparty.host` carries the federation hostname but jurisdiction-per-host is the implementer's responsibility (no host-to-country registry in the API).

### Operator security note

The backup bundle includes `profile_private.json`, which carries `profile.mfa = { content, recoveryCodes }` verbatim. The 10 recovery codes can bypass the SMS challenge to deactivate MFA, and `content` may carry the subject's phone number. **Treat the backup as a secret on par with a password-reset link** — transport over a secure channel, document destruction policy, and consider rotating recovery codes (re-run MFA activate-confirm on the source account) after the disclosure is complete. The 0.4.0 → 0.5.0 transition does not change this behavior; the note is added here because the symmetry audit re-verified that this is by-design (the subject IS entitled to their full MFA state).

## 0.4.0 — 2026-05-22 — Dependency upgrade + multi-attachment restore (Plan 72 follow-up)

Squashed into the same Plan 72 Phase C session: comprehensive dependency upgrade to clear the GitHub Dependabot queue and lift the `pryv@2.3.3` single-attachment limitation that 0.3.0's restore-side notes documented as a known gap.

### Security / dependency upgrade

- **0 npm-audit vulnerabilities** (was: 1 critical / 4 high / 4 moderate / 1 low → 0 across all severities).
- `pryv` 2.3.3 → 3.4.1 (lib-js v3 mainline). API surface used by this tool is unchanged for the common paths (`Service.login`, `Connection.api`, `addPointsToHFEvent`, `createEventWithFile`) and gains `createEventWithFormData` (Node 18+ FormData) which enables the multi-attachment restore below.
- `async` 0.9.x → 3.x. `series` / `mapSeries` / `mapLimit` / `eachSeries` signatures are backward-compatible for this tool's usage; no callsite changes needed.
- `read` 1.x → 5.x. v5 returns a Promise; the two CLI entrypoints (`scripts/start-{backup,restore}.js`) wrap the new shape in a `readP(opts, cb)` adapter so the existing `async.series` chains stay intact.
- `mocha` 10 → 11, `should` 11 → 13, `superagent` (dev) 6 → 10. Test framework only.
- `JSONStream` ^1.3.4 → ^1.3.5 (in-range patch). Used by `attachments.js` event-file streaming.
- `npm overrides` added for `diff: ^9.0.0` and `serialize-javascript: ^7.0.5` to lift the last 3 transitive vulnerabilities that `mocha@11.7.6` still pulls in (matches the open-pryv.io Plan 56 pattern).

### Removed dependencies (dead code)

- `lodash` — imported in `main.js` but never used.
- `cuid` — imported in `restore.js` but only referenced inside commented-out code.
- `mkdirp` — replaced by native `fs.mkdir({recursive:true})` (Node 10+). `mkdirp@3` went ESM-only; the rewrite is simpler than fighting CJS/ESM interop.
- `nconf` + `winston` — only used by `src/utils/config.js`, which was itself dead (no callers in `src/` or `scripts/`). File deleted. `scripts/kickstart.js` previously imported it for `dev-config.json` reading; inlined a 3-line `JSON.parse(fs.readFileSync(...))` instead.

### Restore-side change — multi-attachment events now round-trip

- `uploadEventsWithAttachments` keeps the single-attachment path on `createEventWithFile` (simplest case, no FormData ceremony). When `attachments.length > 1`, builds a Node `FormData` with one `file` part per attachment (each via `fs.openAsBlob` / `new Blob([buf])`) and posts via `connection.createEventWithFormData(event, formData)`. The 0.3.0 "WARN: skipped attachment[1+]" log is gone — all attachments now round-trip.
- One known caveat persists: `audit_logs`, `webhooks`, and `accesses` are still NOT restored (each requires non-trivial machinery; documented in the "Known gaps" section below).

### Other

- `engines.node: ">=18"` added to package.json (`pryv@3` + native FormData / fs.openAsBlob need Node 18+).
- The two pre-existing unit tests `test/unit/{backup-directory,attachments,api-resources}.test.js` need a real Pryv account via `test/helpers/testuser.js` to run (pre-existing — not introduced by this upgrade). Only `test/unit/manifest.test.js` runs without credentials; all 3 of its tests still pass.

## 0.3.0 — 2026-05-22 — DSAR coverage completeness (Plan 72 Phase C)

`@pryv/account-backup` is the end-user-facing tool implementers point subjects at when answering a GDPR Art.15 (right of access) or CCPA §1798.110 request. Through v0.2.3 the dump was missing several whole resource families even when the operator had them enabled — the implementer was returning an incomplete portable record without knowing it. This release closes those gaps and adds an integrity manifest so a third party can prove the dump wasn't tampered with mid-flight.

### Added (backup side)

- **Audit log export** (`audit_logs.json`) — fetched from `GET /audit/logs?fromTime=…&toTime=…` over the full subject window. Required by GDPR Art.15 / CCPA §1798.110 / PIPEDA Principle 4.9: the audit trail is part of "personal data" when it contains the subject's identifiers.
- **High-frequency series data points** (`hf-data/<eventId>.json`) — for every event whose `type` starts with `series:`, the actual data points are now fetched via `GET /events/<id>/series` and written one file per series event. Previously, only the series event "container" was backed up, so the bulk of an HFS user's data was silently missing.
- **Webhooks export** (`webhooks.json`) — every access's `/webhooks` is queried with that access's own token and the results aggregated, keyed by `accessId`. Previously, webhooks weren't fetched at all, so any subject who had configured outbound notifications had no record of them in the dump.
- **Per-file sha256 integrity manifest** (`manifest.json`) — a final pass walks the backup directory, computes sha256 of every regular file, and writes `{ algorithm, version, generated_at, file_count, files: { <relpath>: <hex> } }`. The new `manifest.verify(rootDir, cb)` helper re-hashes and reports any mismatch / missing / extra files. Format is per-file rather than tarball-wide so a restore preflight or third-party auditor can pinpoint exactly which file was corrupted.

### Added (restore side — Phase C.4 partial)

- **Series event containers + HFS data points are now restored.** The pre-0.3.0 restore filtered `series:*` events into a bucket and silently dropped them. Now the container event is created via `events.create` (the lib's batch API call), then for each successfully created event the matching `hf-data/<oldId>.json` is read and its `fields`+`points` are posted via `connection.addPointsToHFEvent(newId, fields, points)`. Old-id → new-id mapping is preserved through the call by tagging each batch entry; per-event HFS errors are logged and skipped rather than aborting the whole restore.
- Restore output now includes `res_series_events.log` alongside the existing `res_events.log` / `res_attachments.log` so a third party can audit what the restore actually shipped.

### Removed

- **`followed-slices` fetch** — the resource is a v1-only legacy and returns 404 on every v2 deployment. The previous `null`-on-disk file was misleading.

### Changed

- Backup directory now creates `hf-data/` (alongside `attachments/` and `app_profiles/`) when series events are present.
- Acceptance test `[SBTC]` updated to assert the new artefacts.

### Known gaps still open after this release (superseded by 0.4.0 for the multi-attachment item)

- **Restore is still marked experimental.** What does NOT round-trip yet (post-0.4.0):
  - **Audit logs.** The audit trail is system-generated and tied to actual API calls made against the source; injecting it into a destination would produce false audit history. Restoring the trail isn't a meaningful operation; the backup is the historical record.
  - **Webhooks.** Webhooks are keyed by `accessId`. A fresh restore destination has new access IDs (and new tokens), so the source-side `accessId` references in `webhooks.json` would not resolve. Restoring webhooks would require first restoring accesses (with new server-minted tokens) and then re-binding `webhooks.json` entries to the new IDs — a coordinated multi-step flow that's out of scope here.
  - **Accesses themselves.** Same reason — server-minted tokens can't be replayed.
  - ~~Multi-attachment events~~ → fixed in 0.4.0 via `pryv@3` `createEventWithFormData`.
- **Access version history** — `/accesses?includeDeletions=true` would surface deleted accesses; not yet wired in on the backup side either.
- **CMC counterparty metadata** (Plan 71 Q10) — separate Phase 2 work.
