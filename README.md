<p align="center">
  <img src="gainflow/static/gainflow.svg" width="128" alt="Gainflow logo">
</p>

# Gainflow

Self-hosted web interface for [rsgain](https://github.com/complexlogic/rsgain). Gainflow measures the loudness of your local music library and manages ReplayGain tags, so compatible players keep a consistent volume. It never re-encodes, moves or renames your files.

> [!WARNING]
> The sign-in page is basic protection for your local network. Use Gainflow only on a trusted network and never expose it to the internet. Back up your music before writing tags.


![Gainflow pages: Dashboard, Library, Profiles, Automations, History and Settings](docs/images/tour.gif)

## Features

- Track and album gain, with clipping prevention
- Incremental and full scans, folder or track selection, CSV export
- Editable loudness profiles (ReplayGain 2.0, Spotify, Apple Music and more)
- Tag preview before writing, restore from history
- Daily, weekly or monthly automations
- Dashboard with loudness, coverage and library health

## How to install

Requires Docker Compose on Linux x86_64. You only need this file; it downloads a ready-made image.

```yaml
services:
  gainflow:
    image: ghcr.io/lostman-cc/gainflow:latest
    container_name: Gainflow
    # Starts as root only to set up appdata, then runs as PUID:PGID.
    user: "0:0"
    restart: unless-stopped
    labels:
      net.unraid.docker.icon: https://raw.githubusercontent.com/lostman-cc/gainflow/main/docs/images/icon.png
      net.unraid.docker.webui: http://[IP]:[PORT:8472]/
    environment:
      PUID: 99
      PGID: 100
      TZ: Europe/Rome
      LOGIN_USER: admin
      LOGIN_PASSWORD: "change-me" # required: replace with your own
    ports:
      - "8472:8472"
    volumes:
      - type: bind
        source: /mnt/user/music # your music folder
        target: /music
        bind:
          create_host_path: false
      - /mnt/user/appdata/gainflow:/config
      - /etc/localtime:/etc/localtime:ro
```

Adjust these values if needed:

- **Music folder:** change only `source` and use the exact name, including capital letters. Leave `target: /music` unchanged. The folder must already exist, otherwise the stack does not start.
- **Sign in:** `LOGIN_USER` and `LOGIN_PASSWORD`. The web interface stays locked until you replace `change-me`. Keep the quotes and write `$` as `$$`. Without HTTPS the password crosses your network unencrypted, so do not reuse an important one.
- **Time zone:** `TZ`, used by automations.
- **User:** `PUID` and `PGID`; `99:100` is the Unraid default. Elsewhere, use your own UID and GID.
- **Port:** `8472:8472` listens on all interfaces; `127.0.0.1:8472:8472` limits access to this computer.

> [!IMPORTANT]
> The application user (`99:100`, `nobody:users` on Unraid) needs **read and write** permission on the music folder and on the settings folder in appdata.

> [!WARNING]
> Keep the settings folder on a local disk: the database is not supported on NFS or SMB. Music on a network share has not been tested.

### Unraid

1. From **Apps**, install **Compose Manager Plus**.
2. Open **Docker → Compose** and click **Add New Stack** at the bottom.
3. Name the stack `Gainflow`. Under **Compose Source**, keep **Project folder** (the default). Leave the other settings unchanged and create the stack.
4. In the editor, open the **Compose** tab. If the editor is not open, click the stack icon and choose **Edit Files**.
5. Replace its content with the file above, adjust the values and save (**Ctrl+S**). The `.env` and **Labels** tabs need no changes.
6. Close the editor, click the stack icon and choose **Compose Up**. Wait for the download to finish.
7. Open `http://<server-ip>:8472`.

Optionally, in the stack editor open **Settings** and set **Icon URL / Path** to the icon address above and **WebUI URL** to `http://[IP]:[PORT:8472]/`.

To start Gainflow with the server, turn on the stack's **Autostart** switch.

To update, back up the appdata folder, then choose **Update Stack** from the stack menu.

## How to use

![Library](docs/images/library.png)

1. In **Library**, select folders or tracks and pick a profile.
2. **Analyze** measures without writing. Use **Tag preview** to compare values.
3. **Apply gain** or **Analyze & Apply** writes the tags after confirmation. For folders, **Analyze & Apply** lists and reads the files only after you confirm. **Remove gain** deletes them.
4. Check **History** for results and restore.

**Automations** repeat scans on a schedule and write tags only if you enable it. **Settings** controls formats and analysis threads.

## Supported formats

| Format | Analyze | Write tags |
|---|:---:|:---:|
| FLAC ¹ | ✅ | ✅ |
| MP2, MP3, WAV (PCM), AIFF ² | ✅ | ✅ |
| Ogg Vorbis, WavPack, WMA v2, M4A/MP4 (AAC-LC, ALAC) | ✅ | ❌ |
| Opus (in any container) | ❌ | ❌ |

¹ With enough tag padding. A leading ID3 tag is left untouched. ² Existing ID3v2.3/2.4 tag with enough padding.

Reference loudness and range tags written by other programs are left untouched, so they may no longer match the new gain values.

Non-audio files and macOS `._*` files are ignored. Links are never followed; a link named like an audio file prevents album gain for that folder.

Changes are detected by file size and modification date. If an edit changes neither, Gainflow does not notice it; use **Full scan** to measure the file again.

Some files or layouts may be skipped for safety. Check the job results.

## Analysis errors

An error affects a single file. Gainflow leaves that file unchanged and continues with the rest of the job. To find the affected files, use the **Error** status filter in **Library** and read the full message in the **Status** column.

Gainflow decodes audio with a build of rsgain that has stricter checks, so a damaged file is reported instead of getting a wrong gain. Standard rsgain may accept a file that Gainflow rejects.

| Message | Likely cause | What to do |
|---|---|---|
| `Audio decode failed` | Damaged audio, or extra data that is not audio. | Play the file to the end. If it skips or stops, replace it with a good copy. |
| `Audio decode failed`, with "an APE tag" or "a Lyrics3 tag" | An old-style tag at the end of an MP3 or MP2. The music itself may be fine. | Remove that tag with a tag editor, after checking that the ID3 tag holds the information you need. |
| `Corrupt audio packet` | Damaged audio data, for example from a faulty copy or disk. | Replace the file. If many files are affected, check the disk. |
| `Incomplete audio stream` | The audio ends early or its declared length is wrong, often after an interrupted download or copy. | Copy, download or rip the file again. For FLAC, `flac -t file.flac` checks it. |
| `Unsupported or ambiguous audio stream` | The file contains Opus or more than one audio stream. | Use a file with a single stream in a supported format. |
| `Unreadable, corrupt or unsafe file (…)` | The file could not be opened or its header is invalid. `PermissionError` in brackets means missing permissions; other names usually mean damage or a wrong extension. | Check the permissions of `PUID:PGID`, then the file and its extension. |
| `File or engine unavailable` | The file was moved, deleted or became unreadable during the scan, or rsgain could not start. | Check that the file and disk are available. If every file fails, restart the container. |
| `Incomplete folder listing` | The folder could not be read completely. | Check the folder permissions and the disk. |
| `Changed before measurement`, `Changed during measurement` | Another program modified the file during the scan. | Wait until it has finished. |
| `rsgain timeout` | The measurement took more than 30 minutes, usually because of a slow or busy disk. | Try again when the disk is less busy. |

After fixing the cause, run **Analyze** again on the affected files. Any other message comes from rsgain or from the check on its output; if it persists, treat the file as damaged.

**Skipped** and **Unsupported** are not errors: the file has a format, codec or name that Gainflow does not handle, or is a link. **Album gain skipped** means that the album could not be measured as a whole, for example because one of its tracks has an error; the other tracks still get track gain.

## Recovery

- **History** restores previous tag values, newest change first. Deleting history removes this option.
- Cancelling a job keeps the writes already completed. After an interruption, check the results and rescan.
- Album tags are restored together. Tracks added or deleted later do not prevent it, but an external edit to one track blocks the whole album; **History** names the file.
- Restore is not a backup.
- To switch to another music collection, use **Settings → Replace library**. Earlier jobs can no longer be restored.

## Possible future features

- Audio processing and normalization with FFmpeg
- Lower RAM use of the running container, especially after large scans
- Manual gain for single tracks, remembered so that later scans and automations keep it

## Disclaimer

Gainflow is a tool for managing files you already have. It provides no music, downloads or streaming. You are solely responsible for your library, including having the legal right to use every file in it. The author does not check, endorse or accept any liability for users' content, including unlicensed or infringing material.

This is a personal project, created with the help of AI. I do not plan to update it unless particular problems come up.

It is provided as is, without warranty, support or promised updates. Use at your own risk: to the extent permitted by law, no liability is accepted for data loss, corrupted audio or metadata, or downtime.


## License

[GPL-3.0-only](LICENSE). Third-party components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

