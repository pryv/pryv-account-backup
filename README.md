# Pryv.io account backup

<!--
[![Build Status](https://travis-ci.org/pryv/pryv-account-backup.svg?branch=master)](https://travis-ci.org/pryv/pryv-account-backup)
[![Coverage Status](https://coveralls.io/repos/github/pryv/pryv-account-backup/badge.svg?branch=master)](https://coveralls.io/github/pryv/pryv-account-backup?branch=master)
-->

Simple script to backup your Pryv.io data — also a programmatic library consumed by the operator-hosted sample web app [`pryv-account-backup-webapp`](https://github.com/pryv/pryv-account-backup-webapp) when non-technical subjects need a one-click "Start backup" UX.

Two flavors, one library:

- **CLI** (`npm start`) — this repo. Canonical flavor; produces a folder of JSON + binary files plus a per-file sha256 integrity manifest for third-party auditors.
- **Sample web app** — [`pryv-account-backup-webapp`](https://github.com/pryv/pryv-account-backup-webapp). Operator-hosted; subjects log in via a form and download a series of subject-portable ZIP files. Same coverage as the CLI minus the auditor-facing manifest.

## Script Usage

*Prerequisites:* [Node](https://nodejs.org/en/) 18 or newer (required since 0.4.0 — uses native `FormData` + `fs.openAsBlob`).

In your terminal, run the following commands:

`git clone https://github.com/pryv/pryv-account-backup.git` to download the script

`cd pryv-account-backup` to go in the script folder

`npm install` to download required dependencies

`npm start` to launch the backup script.

This will ask you for the **service-info url**, **username** and **password** of the Pryv account you wish to back up.

If the account has **multi-factor authentication** active, the script then asks for the one-time code: the code from your authenticator app, or the code sent by SMS when you sign in. For SMS, leave the line empty to have a new code sent, up to 3 times per sign-in (the next empty line cancels; Ctrl-C cancels at any time); the platform sends at most one code per 30 seconds, and a refused request is reported while the prompt stays. A wrong code can be typed again, up to 3 attempts. The code must be typed in a terminal: run from a pipe, the script stops at that step with a message. Recovery codes are not accepted: on the platform a recovery code turns multi-factor authentication off on the account. If you lost your second factor, use the recovery in your account app, then run the backup again.

The scripts need a terminal for their questions: if the input ends before an answer (end of a pipe, Ctrl-D), they stop with a message and a non-zero exit code.

You can finally choose to backup also trashed data as well as attachment files.

### Format

Your data will be downloaded in `./backup/{apiEndpoint}/`

This downloads the following in JSON format:
* Public profile
* Accesses — current-snapshot `accesses.json` **plus `accesses-all.json` (revoked + expired) since 0.5.0**, and optional **`accesses-history/<accessId>.json`** per access (via `?includeHistory=true`, opt-in CLI prompt) for the full disclosure-history view (consent-state-at-time-of-access provenance)
* Streams
* Events — **chunked by UTC month into `events-YYYY-MM.json` files since 0.5.0** so multi-GB subjects don't time out the single round-trip; older backups stay in a single `events.json` and restore cleanly
* Account Info
* **Audit log** (`audit_logs.json`, then `audit_logs-incremental-<TS>.json` on later runs) — every audited operation on the subject (added in 0.3.0)
* **Webhooks** per access (`webhooks.json`, keyed by `accessId`) — added in 0.3.0

As well as the following in binary files:
* Attachment files (when `includeAttachments: true`) — written to `attachments/<eventId>_<fileName>` (flat layout since 0.7.0)
* **High-frequency series data points** (`hf-data/<eventId>.json`, one per `series:*` event) — added in 0.3.0

Finally, a **per-file integrity manifest** is written to `manifest.json` — sha256 of every other file in the backup, plus tool version + ISO generation timestamp. A third party reading the backup tarball can re-hash each file and compare to detect truncation, corruption, or tampering mid-flight. The `manifest.verify(rootDir, cb)` helper does this programmatically.

A **portable `sync-state.json`** is also written at the root of the backup directory — kv state (incremental thresholds + tool version) only, suitable for moving the disclosure across machines or driving the next run from a different baseDir. The CLI auto-reads it on the next run; the sample webapp accepts it as an upload on its login screen. Schema: [`docs/sync-state.md`](docs/sync-state.md).

### Running conditions

The operation might take a while in case the data size is substantial. Please, leave requests [here](https://github.com/pryv/pryv-account-backup/issues)

## Use as a library

`@pryv/account-backup` is consumable as a programmatic library in addition to the CLI. The sample webapp [`pryv-account-backup-webapp`](https://github.com/pryv/pryv-account-backup-webapp) uses this surface; custom tools (migration scripts, Pryv-to-Pryv transfer flows, integration tests) can do the same.

The package is git-clone-distributed, **not on the npm registry**. Pin to a tag (the latest is listed on the [tags page](https://github.com/pryv/pryv-account-backup/tags)) via:

```json
{
  "dependencies": {
    "pryv-account-backup": "github:pryv/pryv-account-backup#v0.10.1"
  }
}
```

### Two API surfaces

**Legacy callback API** (preserved through every release; what the CLI uses internally):

```javascript
const backup = require('pryv-account-backup');

backup.start({
  service: SERVICE_INFO_URL,
  username: USERNAME,
  password: PASSWORD,
  includeTrashed: true,                  // default false
  includeAttachments: true,              // default false
  includeAccessHistory: false,           // opt-in (O(N) calls)
  eventsChunkMonths: 1,                  // initial chunked-fetch granularity
  backupDirectory: new backup.Directory(API_ENDPOINT)
}, (err) => {
  // ...
});
```

**Since v0.10.0:** the multi-factor sign-in below (`mfaCode`, `onMfaRequired`, `signInWithMfa`, `isMfaRequired`, `LOST_FACTOR_HINT`); with v0.9.0 or earlier, `start()` stops at the `MfaRequiredError`.

`start()` and `signInToPryv()` sign in to an account with multi-factor authentication when given either `mfaCode` (one attempt with that code) or `onMfaRequired`, an async function that receives `{ method, resend, attempt, maxAttempts, previousError }` and returns the code (`method` is `'totp'` or `'sms'`, or absent on older cores, which only offered SMS; `resend()` sends a new SMS code; after a wrong code it is called again, up to `maxAttempts` times, 3 by default; an empty answer cancels). With neither, the `MfaRequiredError` thrown by lib-js's `Service.login` is passed on unchanged. The same flow is exported for other tools:

```javascript
const { signInWithMfa } = require('pryv-account-backup');

const connection = await signInWithMfa(service, username, password, APP_ID, undefined, {
  onMfaRequired: async ({ method, resend }) => askTheUserForTheCode(method, resend)
});
```

Recovery codes are deliberately not a sign-in path (a recovery code turns multi-factor authentication off on the account); `LOST_FACTOR_HINT` is a ready-made sentence pointing the person to their account's own recovery.

**Class-based API** (v0.6.0+, the entry point library consumers should prefer):

```javascript
const {
  Backup,
  NodeFsStorageWriter,
  FolderStateStore
} = require('pryv-account-backup');

const writer = new NodeFsStorageWriter(backupDirectory);
const state  = new FolderStateStore(backupDirectory.baseDir);
const backup = new Backup({
  connection,       // a pryv.Connection (logged-in via Service.login)
  writer,
  state,
  options: { includeTrashed: true, includeAttachments: true, eventsChunkMonths: 1 }
});

backup.run((err) => {
  // ...
});
```

The class form decouples **what the backup does** (orchestration) from **where the output lands** (`StorageWriter` adapter) and **how incremental state is tracked** (`StateStore` adapter). Custom adapters let library consumers target alternative outputs — the sample webapp swaps `NodeFsStorageWriter` for a browser-side `BrowserBlobZipStorageWriter` and `FolderStateStore` for `LocalStorageStateStore`.

### Incremental backup

On the second and subsequent runs against the same backup directory, the orchestrator reads `.sync-state.json` (the hidden operational store, written at the end of every successful run; auto-migrated from a pre-v0.7.0 `.state.json` if present) and fetches only what changed since the previous run: events via `events.get?modifiedSince=T&state=all` plus deletions via `includeDeletions=true`, written to a single `events-incremental-<TS>.json` (`{ events, eventDeletions, meta }`) rather than re-chunking the full history, and audit rows written to `audit_logs-incremental-<TS>.json`. Every request is read in explicit pages (time range + `limit`), so any number of changes is collected, and each page is written to the file as it arrives, so memory stays flat; a run that fails part-way leaves its file as valid JSON marked `"incomplete": true`. Trashed events are always included in incremental runs, so a trash since the previous run is restored. The threshold `T` is the server's clock (`meta.serverTime`) taken at the start of the previous run, not the local clock. Small resources (`account`, `streams`, `accesses`, `profile`, `webhooks`) are still full-re-fetched — they're tiny.

Deletions come from the core's event deletion records. A core with `versioning.deletionRecords.retentionDays` set (open-pryv.io, the release after 2.0.0-rc.114) removes those records after that many days: an incremental run whose previous run is older than the retention misses the deletions past it. In that case take a full backup (into an empty backup directory).

For cross-session / cross-machine portability, the visible companion `sync-state.json` (no leading dot) is also written at the end of each run via the `StorageWriter`. The sample webapp uses this same file as a downloadable + re-uploadable artefact to drive true cross-browser incremental. Full schema at [`docs/sync-state.md`](docs/sync-state.md).

### Audit log via the standard events API

Since v0.6.0 the audit log is fetched via `events.get?streams=[":_audit:accesses",":_audit:actions"]` (plus `&modifiedSince=T` on incremental runs), read in explicit pages — the same datastore the dedicated `audit.getLogs` endpoint used internally. Output filename `audit_logs.json` is preserved for the first run; incremental runs write `audit_logs-incremental-<TS>.json`. The dedicated `/audit/logs` route was removed from open-pryv.io on 2026-06-15; **v0.6.0 is the minimum required version** for current open-pryv.io deployments (v0.5.0 and earlier produce empty `audit_logs.json` files).

### Restore

Restore is **CLI-only** + marked experimental — `audit`, `webhooks`, and `accesses` are deliberately not replayed on the target (system-generated or token-bearing). The library does not expose `Restore` programmatically; use `npm run restore <path>` from the CLI or read `src/restore.js` for the orchestration shape.

## (Experimental) Restore Streams and Events to another account

```bash
npm run restore -- <path to backup dir>
npm run restore -- <path to backup dir> --restore-secondary-emails
```

The script asks for the target platform's service info URL and the target account's username and
password, and for the one-time code when the target account has multi-factor authentication active
(as the backup script does). What it does:

- **Streams and events** are re-created with `streams.create` / `events.create`. Streams and events
  in server-managed namespaces (any id starting with `:`, e.g. `:_system:`, `:system:`, `:_audit:`)
  and legacy `.`-prefixed system streams are never replayed this way. When a backup has incremental
  runs, only the latest version of each event is restored and events deleted in a later run are
  not re-created.
- **Account fields** are restored through the methods meant for them:
  - language and primary email from `account.json`, with `account.update`. If the primary email is
    already used by another account on the target platform, it is reported and the restore goes on;
  - additional addresses only with `--restore-secondary-emails`: each is added as **pending** and
    the target platform sends it a verification mail. The target caps addresses per account
    (`account:maxEmails`, 5 by default), so addresses past that cap are reported as refused;
  - account fields declared by the platform operator: the target's existing value is updated with
    `events.update`. A field the target does not allow editing is reported as skipped. Note that
    open-pryv.io 2.0.0-rc.43 and earlier stamp these fields with the time they are read, so they
    only reach a backup through an incremental run, not through the first one.
- **Verification state is never restored.** Whether an address is verified is decided by the
  target platform; the backup's status of each address is printed for the record.
- **The target's limits apply.** Everything is written through the API, so from open-pryv.io
  2.0.0-rc.100 the target's size limits (an event's `content` 10 MiB, `clientData` and `description`
  64 KiB each, 100 files per event, by default) and, when its operator sets them, its account quotas
  (`quota-exceeded`) refuse what is larger. Refused items are reported; for a backup holding larger
  ones, ask the operator to raise the limit for the time of the restore.
- **Refusals are reported.** At the end the script prints, per resource, how many calls succeeded,
  were refused or were skipped, with the first refusals and their reasons, and **exits non-zero**
  when the target refused anything. The full answers stay in the `res_<resource>.log` files written
  in the working directory.

## Contribute

Prerequisites: Node v20+

Install dependencies: `npm install`

Run tests: `npm run test`

### Running the tests

Most tests run offline. The acceptance tests and a few unit suites (`backup`, `backup-directory`, `api-resources`, `attachments`) sign in to a real Pryv.io platform, and need an existing test account given through environment variables:

| Variable | Meaning |
| --- | --- |
| `PRYV_BACKUP_TEST_USERNAME` | username of the test account (required) |
| `PRYV_BACKUP_TEST_PASSWORD` | password of the test account (required) |
| `PRYV_BACKUP_TEST_SERVICE_INFO_URL` | service info URL of the platform (default `https://reg.pryv.me/service/info`) |

```bash
PRYV_BACKUP_TEST_USERNAME=my-test-user PRYV_BACKUP_TEST_PASSWORD=... npm test
```

When the username or password is unset, those suites are skipped (reported as pending) with a notice naming the variables. Use a dedicated test account: the tests read its data and write a backup to the local `backup/` folder.

## License

[BSD-3-Clause](https://github.com/pryv/pryv-account-backup/blob/master/LICENSE)
