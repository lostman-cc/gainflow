# Gainflow: specification and current state

## Summary

Gainflow is a personal, self-hosted web GUI for rsgain, made for Unraid and a trusted local network. It measures the loudness of a music library and writes, removes and restores ReplayGain tags. It never changes the audio itself.

- **State:** v0.1.0 released on 2026-12-26 (tag, Docker images, GitHub release); v0.1.1 is prepared but not released. All planned features and the UI redesign are done.
- **Shape:** one Docker container; FastAPI, SQLite, rsgain (read-only) and Mutagen; vanilla frontend with local assets.
- **Main workflow:** choose folders or tracks → choose a profile → Analyze, then Apply gain, or Analyze & Apply in one job.
- **Safety core:** every write is confirmed, recorded before it happens, read back and restorable.
- **Next:** see [Open items](#open-items).

## Keeping this file current

This file describes Gainflow **as it is now**. It is the only specification.

- When something is added, changed or removed, **edit the section that covers it**: rewrite the affected lines and delete what is no longer true. Create a section only for a genuinely new topic.
- Update the Summary only when the state, shape or main workflow changes.
- Keep decisions with their reason, limits and gotchas. Leave out dates of work, files touched, checks run and task progress: Git history holds those. Add an unfinished or unverified point to Open items and remove it once settled.
- A change that alters nothing written here needs no edit.

The full development log and the original research, with sources, are in this file at commit `13902c0`.

## Working rules

Permissions, tests and communication follow `AGENTS.md`. In addition:

- Dashboard and Library are final: ask the owner before changing them.
- UI work: grill first (`mattpocock-skills:grilling`), implement after confirmation. The owner does the visual checks.
- Functional tests run when asked, in disposable network-less containers on synthetic data.

**Local test instance** (PowerShell, because Git Bash drops `TZ`):

```
$base="$env:LOCALAPPDATA\Temp\gainflow-t01-23dec-8a3c"; $env:MUSIC_DIR="$base\music"; $env:CONFIG_DIR="$base\config"; $env:TZ="Europe/Rome"; $env:LOGIN_PASSWORD="gainflow-dev"; $env:GAINFLOW_PORT="127.0.0.1:8472"; docker compose up -d --build
docker update --restart unless-stopped gainflow-gainflow-1
```

It answers at http://127.0.0.1:8472 with synthetic data. The folder is in Windows temp, so cleanup may remove it. Docker Desktop creates missing Windows bind folders even with `create_host_path: false`: check that they exist first.

## Scope

Out of scope: Opus in any container, R128 header gain, re-encoding or normalizing audio, moving, renaming or deleting music, editing other tags or artwork, playback, online metadata, public exposure, multiple users, extra containers.

UI and project documentation are in English only.

## Architecture

One Python process, one Uvicorn worker, one job at a time. A single coordinator prevents overlaps without queues or extra services.

| Module (`gainflow/`) | Responsibility |
|---|---|
| `main.py` | App, settings, library, history, results, dashboard and SSE routes |
| `auth.py` | Sign-in and session middleware |
| `catalog.py` | Safe paths, folder listing, metadata and codec checks, album grouping, incremental planning and reuse |
| `analysis.py` | Read-only rsgain runs, output validation, error explanations |
| `preview.py` | Proposed gains and comparison with existing tags |
| `profiles.py` | Profile rules and storage |
| `jobs.py` | Coordinator: start, progress, cancel, recovery, history and library maintenance |
| `tag_api.py` | Tag plans and one-use confirmations |
| `mutations.py` | Write records, preflight, restore, external-change guards |
| `tag_fields.py` | Byte-level FLAC and ID3 tag edits |
| `automations.py` | Schedules and their event log |
| `database.py`, `migrations/` | SQLite setup and Alembic migrations, run at startup |

- Manual and scheduled work use the same job path and the same tag writer.
- **Database:** on local storage at `/config`, never NFS or SMB. Rollback journal only: WAL stays off because the bundled SQLite (3.46.1) is not confirmed to have the WAL-reset fix. Transactions are short and never held during rsgain runs or music writes.
- **Frontend:** plain scripts sharing one global scope, so a name declared twice breaks every page. Libraries: Tabler, Tabulator (Library and History tables), Wunderbaum (folder trees), Chart.js, Lucide icons, Inter and IBM Plex Mono. No CDN. The build adds a content hash to script and style URLs, so browsers do not keep old ones.
- Exact versions and licenses: `requirements.txt`, `Dockerfile`, `THIRD_PARTY_NOTICES.md`.

## Terms

| Term | Meaning |
|---|---|
| Library | The music collection, with its own ID independent of the mount path |
| Track | One audio file, identified by library and root-relative path |
| Fingerprint | File size and modification time |
| Album | Tracks of one release, possibly over several discs and folders |
| Measurement | Loudness and peak of a track or album |
| Profile | Reusable target and tagging policy |
| Snapshot | Profile and settings frozen when a job starts |
| Rollback record | Tag state before and after a write, used to restore |

## Library and scanning

- Everything stays inside `/music`. Links are never followed. Names with control characters, undecodable bytes or backslashes are refused.
- Non-audio files and `._*` files are ignored. An unsupported file, an audio-named link or an unusable folder name is reported and blocks album gain for its album.
- Scans are incremental: unchanged tracks with valid results are reused. **Full scan** measures again, after confirmation.
- A track is its path: a moved or renamed file is new. Changes are detected by fingerprint, not by hashing, to stay fast on a NAS. Any external edit, tags included, invalidates the track and its album.
- Missing files leave the catalog only when their folder was listed completely. An unavailable or empty library never removes anything.
- A failed analysis or a cancelled job keeps the earlier valid results.
- **Clear analysis** removes only the catalog. **Replace library** gives a new identity: history stays, but older jobs can no longer be restored and existing automations are skipped until saved again.
- When the host music folder changes, a startup dialog asks whether to replace or keep the library. The folder is read from `/proc/self/mountinfo`. Different content at the same path is not detected, nor is swapping folders that are themselves mounted disks. Automations are not blocked while the dialog is unanswered.

## Albums

- Grouping: MusicBrainz release ID (never the release-group ID); otherwise base folder, album, album artist, date and edition. Discs in `CD1`, `Disc 2` and similar folders are joined.
- No Album tag means an independent track: no album is invented from the folder.
- Album gain always measures the whole album, even if only some tracks are selected. Unselected files are never written, so a partial selection gets track gain only.
- Album gain is skipped, with a reason, when the album is incomplete, ambiguous, silent or contains an unsupported file such as Opus. Track gain is still available. The UI says "Album gain skipped"; stored data says "deferred".
- Album loudness is never derived from track values.

## Analysis

- rsgain 3.8 runs in Custom Mode without writing (`-s s -O`). Its own write and delete modes are never used: they clear every ReplayGain field and cannot restore.
- `rsgain-read.patch` makes it strict: ambiguous or Opus streams, decoder errors, empty decodes and FLAC sample-count mismatches fail. Without it a truncated FLAC could look like silence.
- Output is accepted only if names, order, row count and values all match. Exit code 0 alone is not proof.
- Values: integrated LUFS and sample peak.
- rsgain rounds its output, so gains for a new target are estimates, shown with "≈" and never written until a scan confirms them.
- **Threads:** 1 by default, up to the host CPU count (max 32). The next album starts as soon as one ends. Only one thread writes to SQLite and to tags.
- Errors explain the likely cause and end with the rsgain message. The main decode errors come from the checks in `rsgain-read.patch`, so standard rsgain may accept the same file. The README section "Analysis errors" lists the messages with causes and fixes: update it when a message changes.

| Format | Analyze | Write |
|---|---|---|
| FLAC, MP2, MP3, WAV, AIFF (`.aiff`) | Yes | Yes |
| Ogg Vorbis, WavPack, WMA, M4A/MP4 (AAC, ALAC) | Yes | No |
| Opus and everything else | No | No |

A format becomes writable only after round-trip tests prove exact values, untouched audio, artwork and other tags, and an exact restore.

## Profiles

- Built in: ReplayGain 2.0 (-18 LUFS), Spotify Normal (-14), Quiet (-19), Loud (-11), Apple Music (-16). They are indicative targets, not emulations; Apple publishes no fixed value.
- Settings: whole-number target from -30 to -5 LUFS, track gain, album gain, formats, clipping. A format must be enabled both here and in Settings.
- **Clipping:** *prevent* (default) lowers the gain to avoid clipping; *allow* keeps it; *exclude* skips tracks at risk and all album gain of their album.
- Editing a profile never starts work and never changes running or past jobs. A profile used by an automation, even a disabled one, cannot be deleted.

## Writing tags

- Only the four fields `replaygain_track_gain`, `track_peak`, `album_gain` and `album_peak` are written. Reference loudness and range tags from other programs stay untouched and may no longer match. Other unknown gain fields and legacy ID3 volume frames block the write.
- Edits reuse the existing tag space: the file is never resized. FLAC needs enough padding; the other formats need an ID3v2.3 or v2.4 tag with enough padding. A leading ID3 tag on a FLAC is stepped over, unless it holds ReplayGain fields. Anything else is refused.
- **Confirmation:** each plan has a one-use token valid for three minutes, bound to the profile, settings, scope and library. For a folder, Analyze & Apply opens no file before confirmation, so it shows no count.
- **Order:** check file and album → save the previous values and the intent → write → read back → record the result.
- A file changed since the analysis is refused. If one write of an album fails, that album stops and other work continues. Album writes are not atomic.
- **Apply gain** replaces Analyze when every selected track has valid saved results and at least one tag differs. A folder also needs a finished scan covering all of it, including its subfolders. Files added since that scan are not noticed.

## History and restore

- History is kept until the owner deletes it. Deletion is all or nothing, because removing only newer changes could unlock an unsafe restore. It also ends the ability to restore.
- Restore works newest first per track, for a whole job or selected tracks, and returns the exact previous values, including absent ones.
- Album tags are restored together. Tracks deleted or added later do not prevent it. An external edit or an uncertain write on one track blocks the whole album, and the file is named.
- Restore uses the same writer and checks as every other write.

## Jobs

- Jobs run on the server and continue when the browser closes. Progress arrives over one SSE connection; reconnecting shows the latest saved state.
- A second manual job is refused while one runs.
- Cancel finishes the file being written and keeps completed results. Nothing is undone automatically.
- After a crash the job is marked interrupted and unfinished writes are compared with the file. If unclear they become "uncertain". Nothing is replayed: rescan and apply again.
- Time left follows the bytes still to measure. It appears after 10 seconds and once an album is done, and is not shown while listing folders or writing tags.
- The container stops within about two seconds, even during a write job.

## Automations

- Daily, weekly or monthly at a local time, always incremental. Scan only by default; writing tags needs explicit enabling and confirmation.
- An overlapping run is recorded as skipped, never queued. Runs more than 60 seconds late are skipped, and there is no catch-up after a restart.
- Days that do not exist (31 April) and times removed by daylight saving are skipped. A repeated hour runs once.
- The time zone comes from `TZ`, or from `/etc/localtime`. If neither is valid, scheduling is disabled.

## Sign-in

- One user: `LOGIN_USER` (default `admin`) and `LOGIN_PASSWORD`, required. While it is empty or `change-me` the interface is locked; automations still run. The purpose is to stop other web pages from using the API.
- Signed HttpOnly, SameSite=Lax cookie lasting 30 days, renewed on use. Changing the credentials ends every session; restarting does not.
- Owner decision: no HTTPS requirement and no host allowlist. The password crosses the LAN unencrypted, and signing out does not revoke a copied cookie.

## Interface

**Common rules**
- Match Library: outlined action buttons with an icon, extra notes in "?" popovers. Restrained purple accent, no decorative animations.
- Profiles, Automations and Settings are left-aligned, max 1300 px. Editors have the list on the left and the detail on the right, tops aligned.
- One shared confirmation dialog, with the action named on the button, red for deletions and removals, and Cancel focused. A "Yes" checkbox is required for Delete history, Remove gain, Clear analysis and Replace library.
- Messages appear beside the button that caused them (History: on top). Save is enabled only after a change; leaving with unsaved changes warns.
- Dark theme by default. The theme button and version links are in the sidebar. The displayed version is set by hand from the CHANGELOG.

**Pages**
- **Dashboard** (opening page): loudness and gain charts, coverage, health, formats, next automation, last operations. Read-only. Errors, Skipped, Missing tags and Clipping risk open Library filtered. The average is labelled as an average of tracks, not library loudness.
- **Library:** folder tree, tag preview, virtualized table with search, status filters and adjustable columns, job progress and Cancel. Checked tracks take priority over folders; changing search, filter or folder clears them. The status filter lists only statuses found in the selected folders, ignoring the search text; the active status stays listed even when empty, and "Skipped + unsupported" needs both. CSV exports every filtered row and protects text cells from spreadsheet formulas. The whole catalog is loaded in the browser.
- **Profiles:** the profile being edited is independent of the one active in Library.
- **Automations:** own folder tree, server time beside the title.
- **History** (up to 1900 px): job list, summary and Restore, settings used, files with values before → after. Its progress panel also has Cancel. A second tab lists automation events.
- **Settings:** formats, threads, Clear analysis, Replace library, Sign out.

## Packaging and release

- GitHub Actions builds `ghcr.io/iltossico/gainflow`. A push to `main` that touches the application **publishes `latest` automatically**; a `v*` tag publishes that version; a manual run on another branch publishes `test`.
- `sources.Dockerfile` publishes a matching `-sources` image first, to meet the GPL source obligations. Keep that order.
- The README snippet is what users install. It starts as root only to give `/config` to `PUID:PGID` (default 99:100, not recursive), then drops privileges. Keep the long bind with `create_host_path: false` for music: the short form makes Docker create a missing folder as a new share.
- `compose.yaml` and `.env.example` build from source for local work and run as `GAINFLOW_USER`.
- License: GPL-3.0-only. When a dependency, font or icon changes, update `THIRD_PARTY_NOTICES.md`.

## Open items

- **RAM use after large scans** (issue #5): not started.
- **MP3 with data after the audio** (APEv2 without ID3v1, Lyrics3, plain text) fails with "Audio decode failed" although the audio is intact, because of the strict check in `rsgain-read.patch`. Not confirmed as the cause of the 16 errors in the owner's Unraid test.
- **Ideas only:** manual per-track gain that later scans keep; FFmpeg audio processing.
- **Not verified:** a real power loss during a write, music on a network share, how each player applies the tags, and most of the current UI in an automated browser test.
