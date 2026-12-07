# Target design

The design downloadinux is built to: the contracts that code, stored data, and
users rely on, and the reasoning behind them. All of it is implemented. Exact
wording, screen layouts, and internal structure are recorded by the code and
its tests; [README.md](../README.md) and the [reference](reference.md) say how
to use the tool; the [decision log](decisions.md) holds the choices behind it.
Section names and numbers are cited from the code, so keep them.

## Boundaries

```mermaid
flowchart LR
    TUI[Host: Python + Textual TUI] --> Core[Shared application operations]
    CLI[Host: CLI] --> Core
    Core --> Cookies[Host: named cookie sources]
    Cookies --> Browser[Browser and profile export]
    Cookies --> Import[Imported Netscape file]
    Core --> Worker[Docker: persistent worker]
    Worker --> Tools[yt-dlp / gallery-dl / media tools]
    Worker --> State[Persistent jobs and logs]
    Tools --> Downloads[Mounted output directory]
```

The host owns browser access, user configuration, cookie export and import, and
both front ends. Docker owns download execution, media processing, and the VPN.
macOS and Linux hosts are supported; running downloaders natively on the host
and controlling a remote server are out of scope (DEC-1, DEC-2).

The CLI and the TUI call the same operations, and neither depends on
interactive shell startup or scrapes the other's output. The worker outlives
both: recovery comes from persisted job state, not a terminal multiplexer
(DEC-4). There is no network API (DEC-41).

Still open: whether the VPN moves from the download container to a service of
its own, and a self-contained install that needs no checkout
([#9](https://github.com/johnfoland/downloadinux/issues/9)).

## Host application

The operations, the CLI, and the TUI are one Python package, `downloadinux`,
installed from the checkout with `uv tool install --editable .` (DEC-7).
`downloadinux` and `dlx` are the same entry point. Subcommands are the CLI
(`argparse`); bare invocation opens the TUI on a terminal and prints help
elsewhere. Install assets (Dockerfile, Compose files, presets, container
scripts) are read from the checkout that holds the package, and a missing one
is an error naming it.

*Package details.* Python 3.11 or later. Settings are read with `tomllib` and
written with `tomlkit`, so comments survive. Every string written is TOML 1.0,
the version `tomllib` reads: `tomlkit` can emit TOML 1.1's `\e` and `\xHH`,
which would leave a file the next command refuses (#53). `yt-dlp` is a pinned
host dependency used only to read browser cookies, and Textual only by the TUI.

*Exit status.* 0 on success; 1 when an operation fails, including any failure
the operating system reports; 2 for a usage error or invalid configuration.
Errors go to stderr as `downloadinux: error: …`, naming the path, or the file
and key, and are never a traceback.

*Writes* of settings and credentials go through a synced temporary file in the
same directory, created with its final mode, then an atomic rename. A
no-clobber write never replaces an existing file: it publishes by hard link,
and where the filesystem has no hard links (exFAT, some FUSE) it reserves the
name with an exclusive mode-000 file and renames over that. Cleanup removes a
reservation only while it can prove the file is still its own, so a killed
process may leave one, which later writes refuse as an existing file.

*Docker invocation.* Every Docker call goes through the CLI's computed
`docker compose --project-name … --project-directory … --file …`, as an
argument list, never a shell string. Its environment drops every inherited
`DOWNLOADINUX_*` variable except `DOWNLOADINUX_CONFIG` and
`DOWNLOADINUX_IMAGE` (a test seam), then sets *Container contract*'s variables
from the effective settings. The prefix also keeps a legacy `.env` in the
checkout from supplying any of them. With the VPN off, the token appears
nowhere in the command or its environment.

*Lifecycle.* `up`, `restart`, and `update` refuse when `paths.downloads` does
not exist, since a missing one usually means an unmounted drive, and create
`paths.state` and `paths.cookies`.

*Commands in the container* run as `dl` through `exec -u dl downloadinux`,
with `-T` whenever the output is captured. In the CLI, Compose's standard error
stays on the terminal, so its own failures are visible.

- `vpn` refuses while `vpn.enabled` is false; `servers` runs either way (DEC-16).
- `config set-token` stores the token, then logs the daemon in when the VPN is
  enabled and the container is running. The token travels only in that
  process's environment, never an argument. A refused login exits 1 with the
  token stored; a failed connect afterwards is a warning.
- A NordVPN daemon that is already logged in refuses every login, and a plain
  `nordvpn logout` revokes its token, so the hint is
  `dlx vpn logout --persist-token` (DEC-19).
- `config user-agent` with no value reads the macOS Chrome version; when it
  cannot, it warns, writes nothing, and exits 0.

The commands themselves are listed in the
[reference](reference.md#command-reference).

## Configuration and paths

Install files, user configuration, credentials, and mutable state are separate,
and routine operation never rewrites a tracked file (DEC-8).

| What | Default host location |
| --- | --- |
| Settings | `$XDG_CONFIG_HOME/downloadinux/config.toml` |
| Credentials (NordVPN token) | `credentials.toml` beside the settings file, mode 0600 |
| Managed cookies | `$XDG_DATA_HOME/downloadinux/cookies/`, mode 0700 |
| State | `$XDG_STATE_HOME/downloadinux/` |

An unset, empty, or relative `XDG_*` variable falls back to `~/.config`,
`~/.local/share`, or `~/.local/state`, on macOS and Linux alike. The settings
file is `--config PATH`, then `DOWNLOADINUX_CONFIG`, then the default. A
missing one is not an error: every setting has a default.

Precedence, highest first: `--set key=value` (repeatable, on any command), the
settings file, built-in defaults. No other environment variable sets a setting.

```toml
[paths]
downloads = "~/Downloads"   # host output root; must exist
# state   = default from XDG_STATE_HOME
# cookies = default from XDG_DATA_HOME

[container]
project  = "downloadinux"   # Compose project name
# uid, gid = the invoking host user's
# timezone = the host's zone (from /etc/localtime), else "UTC"

[downloads]
user_agent = "Mozilla/5.0 (Macintosh; …) Chrome/151.0.0.0 Safari/537.36"

[vpn]
enabled     = false
server      = ""          # passed to `nordvpn connect`; empty = fastest
technology  = "openvpn"   # or "nordlynx"
killswitch  = false
autoconnect = false
```

- An unknown table or key, or a value of the wrong type, is a configuration
  error naming the key and file. Paths expand a leading `~` and must then be
  absolute; links are not resolved, so a symlinked drive keeps its spelling.
- A `--set` value is parsed as TOML and validated like a file value; for a
  string or path setting, unquoted text is taken as it stands.
- Credentials are TOML, `[nordvpn] token`, 64 lowercase hex characters. A
  malformed token is not a load error: `config show` reports it and `doctor`
  fails it. No command prints the token.
- Loading settings never checks that `paths.downloads` exists.

`config show --json` prints `config_file` and `credentials_file` (`path`,
`exists`), `settings` (an array of `key`, `value`, and `source`: `default`,
`file`, or `override`), `token` (`set`, `unset`, or `malformed`), and `mounts`
(`container`, `host`, `access`, `exists`).

*Settings writes* (DEC-61). `config set KEY VALUE` and `config unset KEY`
validate before writing, keep comments and permission bits, write nothing when
nothing changes, and create a missing file as `init` would. They write the
value as the user typed it, so a `~` stays, and refuse CR, LF, and NUL. They
never touch the credentials or the container: a changed `paths.*`,
`container.*`, or `vpn.*` setting applies at the next `dlx restart`, and a
changed `container.project` points later commands at another Compose project.

## Container contract

The container sees four host locations, always at the same paths (DEC-9):

| Container | Host source | Access | Holds |
| --- | --- | --- | --- |
| `/downloads` | `paths.downloads` | read-write | Output, queue files, the gallery archive |
| `/config` | the checkout's `presets/` | read-only | Shipped presets |
| `/state` | `paths.state` | read-write | Jobs, logs, private cookie snapshots |
| `/cookies` | `paths.cookies` | read-write | Managed cookie sources |

Binds use Compose's long syntax, so host paths may hold spaces or colons. The
NordVPN login (`nordvpn-data`) and shell history (`zsh-history`) are named
volumes. There is no `container_name`: `container.project` names the project,
so two configurations run side by side. The base Compose file interpolates only
the image name and these variables:

| Compose variable | From | In the container |
| --- | --- | --- |
| `DOWNLOADINUX_DOWNLOADS`, `_PRESETS`, `_STATE`, `_COOKIES` | the four sources above | bind sources |
| `DOWNLOADINUX_UID`, `DOWNLOADINUX_GID` | `container.uid`, `container.gid` | `DL_UID`, `DL_GID` |
| `DOWNLOADINUX_TZ` | `container.timezone` | `TZ` |

The container user is always `dl`. The entrypoint, as root, applies the UID and
GID at start (reusing an existing group; a UID another account holds stops the
container), creates what it needs under the mounts as `dl`, and drops to it. It
never changes ownership recursively or on a mount, and never follows a link; a
mount `dl` cannot write is a warning, so `doctor` can report it. It also gives
`dl` the directories Docker creates in its home for the history volume.

Docker's init is PID 1 (`init: true`), the worker is the image's command, and
`stop_grace_period` is 30 seconds (*Persistent worker and jobs* §5).

## Presets

`presets/` holds one directory per preset, carrying media behavior only
(DEC-6, DEC-10). `video` (alias `v`) is yt-dlp; `gallery` (`gal`, `g`) is
gallery-dl. No preset names an output root, a cookie file, or a user-agent, and
nothing writes a preset file. The runner adds the rest as arguments, one list
element each, with the URL last (DEC-20):

```
yt-dlp --config-locations /config/video/yt-dlp.conf
  --paths /downloads/dlmp4 --cookies <jar> --add-headers User-Agent:<ua>

gallery-dl --config /config/gallery/config.json
  -o extractor.archive=/downloads/dlgal/gallery-dl-archive.sqlite3
  -o extractor.user-agent=<ua> -o extractor.instagram.user-agent=<ua>
  -o extractor.instagram.base-directory=/downloads/dlgal
  -o extractor.instagram.cookies=<jar>
```

`<jar>` is the job's private jar; an anonymous job has no cookie argument. The
gallery's cookies and output root apply to Instagram only; its user-agent is
given twice because the Instagram extractor ignores the global one.

Behavior the presets preserve (DEC-6):

- *Video:* files under `dlmp4/` by site, then uploader handle (per-site rules
  for Instagram, YouTube, and TikTok), named by upload date, video ID, and
  handle; best video plus best audio, merged to MP4; metadata, thumbnail, and
  chapters embedded; sponsor segments removed; no download archive.
- *Gallery:* Instagram under `dlgal/` by username and post shortcode, with
  numbered files named by date, shortcode, and username. The archive covers
  every site and stays where it is; it, not job history, prevents redownloads.
  Other sites use gallery-dl's own default, `gallery-dl/` in `/downloads`.

## VPN mode

`vpn.enabled` decides whether the container runs with NordVPN (DEC-11). Off,
Compose uses the base file alone: no added capabilities, no `/dev/net/tun`, no
NordVPN variables, and no `nordvpnd`. On, `compose/vpn.yaml` adds `NET_ADMIN`
and `NET_RAW`, `/dev/net/tun`, the `src_valid_mark` sysctl,
`systempaths=unconfined`, and:

| Compose variable | From | In the container |
| --- | --- | --- |
| (none) | | `DL_VPN=on` |
| `DOWNLOADINUX_NORDVPN_TOKEN` | the credentials' token; empty when unset or malformed | `NORDVPN_TOKEN` |
| `DOWNLOADINUX_NORDVPN_SERVER`, `_TECHNOLOGY`, `_KILLSWITCH`, `_AUTOCONNECT` | the `vpn.*` settings | `NORDVPN_…` |

The token reaches Compose only through that process's environment, and is never
written into the checkout. While the VPN is enabled, no job starts without a
connection, whatever the killswitch says (*Persistent worker and jobs* §4).

## Health checks

`doctor` runs an ordered list of checks (DEC-12). `--json` prints:

```json
{"ok": false, "checks": [
  {"id": "mount.downloads.mounted", "status": "ok", "summary": "/downloads is a mount point"},
  {"id": "mount.downloads.writable", "status": "fail", "summary": "dl (uid 1000) cannot write /downloads",
   "fix": "make the host directory writable by uid 1000"}
]}
```

`status` is `ok`, `warn`, `fail`, or `skip`; `fix` is present only when there
is one. `ok` is false, and the exit status 1, exactly when a check failed. An
invalid settings or credentials file is a configuration error, not a check; a
missing `docker` is a failed check, so the rest of the report still runs.

The IDs are stable:

| Group | IDs |
| --- | --- |
| Host files | `config.file`, `credentials.file`, `credentials.token`, `paths.downloads` |
| Cookies | `cookies.jar`, `cookies.instagram`, `cookies.youtube`, `downloads.user_agent` |
| Docker | `docker.daemon`, `container.running`, `worker.running` |
| Mounts | `mount.<m>.mounted` for `downloads`, `config`, `state`, and `cookies`; `mount.<m>.writable`, except `mount.config.readonly` |
| Tools | `tools.yt-dlp`, `tools.gallery-dl` |
| VPN | `vpn.login`, `vpn.connected`, `vpn.killswitch`, `vpn.exit_ip` |

- A check is skipped when what it depends on failed, so nothing passes for the
  wrong reason: VPN checks with the VPN off, container checks with no
  container, and a mount's write check when the path is not a mount (a write
  would land in the container's own filesystem).
- No check prints a secret or a cookie value, or claims that a login is valid:
  cookie checks say a session cookie is *present*, or expired.
- `nordvpn`'s output is read only from a run that exits 0, split on CR as well
  as LF, since its spinner writes carriage returns. The worker's VPN gate and
  the TUI read it the same way.

## Migration

`config import-env` turns a legacy `.env` into settings (VPN on) and
credentials, and copies `cookies/cookies.txt` into the managed cookies (DEC-13).
It leaves the originals in place, never prints the token, and refuses to
overwrite settings without `--force`; it never replaces a managed jar. A bad
value is a configuration error and writes nothing; a malformed token is a
warning and is not imported. Nothing else reads `.env`.

`just setup` keeps an existing settings file, else imports a `.env`, else asks
whether to use the VPN, defaulting to no (DEC-23). With the VPN off it asks for
no token. Every prompt treats end of input as an empty answer. A failed cookie
step is reported and setup goes on. The `just` recipes are wrappers over the
CLI, and forward their words unchanged.

The automatic move of the old shared cookie jar is *Named cookie sources* §5.

## Validation

Tests depend on no live site, VPN connection, or real credential; those checks
stay separate and explicit. Worker and runner tests use controlled
subprocesses. The gate (`just check`) also drives the built image with the VPN
off, through the CLI and the TUI. Docker Desktop's file locking (DEC-35) shows
only there, so `tools/` holds evidence scripts for it, run by hand.

## Named cookie sources

Cookies come from named sources, each a browser export or an imported Netscape
file. A job uses one, or runs anonymously as an explicit choice (DEC-3).

### 1. Source store and publication

A source's name is its ID: `[a-z0-9][a-z0-9_-]{0,63}`. Sources belong to the
effective `paths.cookies`, so configurations sharing that directory share
sources and the default. The host owns the version-1 registry,
`paths.cookies/sources.json` (DEC-28):

```json
{"version": 1, "default": "personal-firefox", "sources": {
  "personal-firefox": {"kind": "browser", "browser": "firefox",
    "profile": null, "keyring": null, "container": null,
    "revision": "0123456789abcdef0123456789abcdef",
    "refreshed_at": "2026-10-09T12:00:00Z"},
  "imported": {"kind": "file", "path": "/home/u/export.txt",
    "revision": "abcdef0123456789abcdef0123456789",
    "refreshed_at": "2026-10-09T12:00:00Z"}}}
```

`default` is a registered name or null, for anonymous. A revision is a random
32-character lowercase hex ID, never derived from cookie contents, and each
publication gets a new one. The cookies are an immutable copy at
`paths.cookies/sources/<name>/<revision>.txt`, never a link to the original and
never handed to a downloader. The original is read again only by an explicit
refresh, and losing it does not invalidate the copy. Old revisions are kept,
since a queued job may still need one; pruning them and deleting sources are
undesigned ([#35](https://github.com/johnfoland/downloadinux/issues/35)).

Directories are 0700 and files 0600. Readers are strict: an unknown version or
field, a wrong type, or a missing revision is an error naming the path, never a
silent reset to anonymous.

Host writers take one exclusive lock, `paths.cookies/.lock`, and re-read the
registry under it. A writer whose source changed since it began refuses, rather
than overwriting the other change. The new revision is written and synced
first; replacing the registry is the commit point for origin, revision, time,
and default together. A failure leaves the previous registry and cookies
usable. Readers take no lock, so none has to work across Docker's host
boundary.

### 2. Registration, refresh, and parsing

Registering a source includes its first export or import, so a failure creates
nothing. An existing name needs `--replace`. Registering or refreshing never
changes the default (DEC-29), with one deliberate exception: `cookies firefox`,
which `just cookies` runs, replaces the source `firefox` and selects it, in one
publication (DEC-38).

*Browsers.* Firefox, Chrome, and Chromium on macOS and Linux, through the
pinned yt-dlp's cookie extraction: no URL, no network request, no simulated
download. Importing a file needs no browser. Any extraction or decryption
warning fails the export, rather than publishing part of a jar; a clean export
with no cookies is allowed. yt-dlp's own diagnostics are never shown, since
they could hold cookie data.
[browser-adapter.md](browser-adapter.md) records what that version was checked
for, and must be revalidated when it changes.

*Parsing* (DEC-30). One strict Netscape parser serves import, refresh,
inspection, migration, and health checks. It keeps session, expired, HttpOnly,
secure, and subdomain semantics, and accepts a header-only jar. It refuses a
malformed row, undecodable bytes, or a repeated domain, path, and name,
reporting path, line, and field but never the content.

*Inspection* shows metadata, counts by domain, and whether an Instagram or
YouTube session cookie is present. It never shows a cookie's name or value, and
never contacts a site. `inspect --json` has `source`, `total`, `session`,
`expired`, `unexpired`, and `domains`; `list --json` has `default` and
`sources`; `browsers --json` has `platform` and `browsers`.

### 3. Selection, private working jars, and lifetime

`--cookie-source NAME` wins, then the registry's default, then anonymous.
`--anonymous` reads no cookie store at all. A missing source fails; it never
falls back to another account. The source and its current revision are pinned
at submission, so a later refresh, replacement, or change of default cannot
alter submitted work (DEC-31). Only the two identifiers are stored.

Each attempt gets its own private copy, made by the container runner just
before the downloader starts. yt-dlp writes its jar back, and that write stays
in the copy. The runner uses exactly the pinned revision; a missing or invalid
one fails the attempt, rather than using newer cookies.

*Snapshots* live in `/state/cookie-invocations/<id>/` (0700), with
`cookies.txt`, `metadata.json`, and `lease` (0600). The jar is a byte-for-byte
copy of the validated revision. The metadata is version 1, diagnostic only:

```json
{"version": 1, "invocation_id": "0123456789abcdef0123456789abcdef",
 "source": "personal-firefox", "revision": "abcdef0123456789abcdef0123456789",
 "created_at": "2026-10-10T12:00:00Z", "user_agent": "explicit literal"}
```

- Under the lock `/state/cookie-invocations/.lock`, the runner creates
  `.staging-<id>`, locks its lease, writes everything, and renames it into
  place. The downloader and its children inherit the lease, so killing the
  runner cannot unlock a jar still in use.
- Locks are taken on a descriptor that opened an existing file, never the one
  that created it: Docker Desktop's file sharing ignores the latter, and
  cleanup once could delete a live jar (DEC-35).
- `cookies cleanup` runs in the container and removes only directories of the
  expected shape whose lease it can take. It never judges by age or process ID,
  follows a link, or touches a source. Anything it cannot prove abandoned is
  kept and counted as skipped. Nothing runs it automatically.

*Runner interface and process lifetime* (DEC-36). The runner is standard
library only, run by the system Python:

```
downloadinux-runner download --cookies DIR --state DIR SELECTION --user-agent UA PRESET URL...
downloadinux-runner cleanup --state DIR
```

`SELECTION` is `--source NAME --revision REVISION` or `--anonymous`. The runner
starts the downloader in its own process group with `/dev/null` as input,
forwards termination signals to that group, and waits for end of file on a pipe
that every process holding the lease inherits. That works whatever reaps
orphans, since a zombie holds no descriptors. Only then does it remove the jar.

It exits with the downloader's status, 128 plus N for signal N, or 1 when the
jar cannot be made or removed, even if the download succeeded. When it cannot
tell whether the jar is still in use, it keeps it and says so. `cleanup` prints
`{"removed": N, "skipped": M}`.

### 4. User-agent policy

The user-agent is `downloads.user_agent`, or `--user-agent` for one invocation.
It is never inferred from a browser or tied to a source (DEC-32): Firefox
cookies with a Chrome user-agent is a deliberate combination. No cookie
operation changes it. `--user-agent` must be nonempty, and a user-agent holding
CR or LF refuses the download.

### 5. Compatibility and migration

When there is no registry, the first operation that needs one parses the old
shared jar, `paths.cookies/cookies.txt`. A jar with cookies becomes the file
source `legacy` and the default; a missing or empty one gives an anonymous
store; an invalid one fails and changes nothing (DEC-33). The old jar stays,
and no downloader writes it again. Anonymous downloads, `cookies browsers`,
`cookies cleanup`, and commands unrelated to cookies never trigger this.

`cookies setup`, setup's cookie step, keeps a named default, or else offers a
Firefox export, no by default. Downloads start only from the host: the container's
shell has no download shortcuts and no source selection.

## Persistent worker and jobs

### 1. Worker placement and interface

The worker is a standard-library program, the download container's command, so
the VPN covers it as it covers the downloads (DEC-41). It and everything it
imports avoid the settings, the cookie writer, third-party packages, and the
image's virtual environment.

It listens on a Unix socket in the container's own filesystem,
`/run/downloadinux/worker.sock`. The host never opens the socket, the job
store, or a log: it runs a client subcommand of the same executable through
`docker compose exec -T -u dl`. No lock or database crosses Docker's file
sharing, which supports neither reliably.

*One worker per state root.* The worker holds an exclusive lock on
`/state/jobs/.worker.lock`, taken as DEC-35 says. A second worker waits,
logging once a minute, without opening the store or the socket.

*Service.* One thread does everything. Each loop waits at most half a second,
serves at most one request, records runners that have exited, and runs one
scheduling pass. A store failure there is logged and retried, rather than
ending the worker and interrupting every running job: a backward clock step
alone can make the store refuse a start (#74). An unexpected exception stops
the worker in order, and Docker restarts it.

*Client subcommands and replies.* One request per connection,
`{"version":1,"op":OP,"args":ARGS}`, and one reply, `{"version":1,…}` or
`{"version":1,"error":REASON}`, each at most 32 MiB. A request whose reply
could exceed that is refused before anything commits. An unknown version is
refused as such, whatever its shape. A client prints its reply as one line of
JSON, and exits 0 for success, 1 for an error reply, 2 for a usage error, and 3
when the worker cannot be reached or replies badly.

| Subcommand | Input | Success reply, after `version` |
| --- | --- | --- |
| `status` | | `running`, `queued`: counts |
| `submit` | stdin: `preset`, `lane`, `source`, `revision`, `user_agent`, `urls` | `submission`, `created`, `duplicates` (each `id`, `url`) |
| `show ID` | | `job`: the record (§2) |
| `list` | stdin: `ids`, `states`, `preset`, each a filter or null | `jobs`, in ID order |
| `cancel ID…` | | `outcomes`: `id`, `outcome` (`cancelled`, `requested`, `refused`, `unknown`), `state` |
| `retry` | stdin: `jobs` (each `id`, `source`, `revision`, `user_agent`) | `submission` or null; `outcomes`: `id`, `outcome` (`requeued`, `refused`, `shadowed`, `unknown`), `state`, `holder` |
| `logs ID [--attempt N] [--follow]` | | one line per chunk: `attempt`, `ended`, `offset`, `data` (base64) |
| `follow ID…`, `follow --lane PRESET` | | one line per event, below |

`submit` and the others that read standard input do so because a large batch
would not fit in an argument list. `logs` and `follow` send a short request per
chunk and hold no connection open, so scheduling carries on between them.

`follow` takes each job in turn (for a lane, the running job, else the head of
the queue) and prints `job`, `wait`, `log`, and `end` events, then `done` once
every job has ended or the lane is idle. It reads an attempt from its first
byte, and ends it only once the job is finished and its log drained. A job
retried while it is followed is an error: two attempts are never spliced.

*Host invocation and reply handling.* The host checks that the container is
running, then maps the client's exit status: 126 or 127 means the image
predates the worker, and 3 that the worker is not answering. Each operation
checks its reply's exact shape, and treats a mismatch as a failure, not data.

*Streaming.* An interrupted `docker compose exec -T` leaves the process in the
container running, but closes its standard input. So a follower ends when its
input reaches end of file, and the host detaches by closing the pipe it holds
there, then stopping Compose. Compose runs in its own process group, so Ctrl-C
reaches only the CLI. A signal that arrives during this ending does not cut it
short.

### 2. Job store and records

The store is `/state/jobs/` (`paths.state/jobs/` on the host): `jobs.sqlite3`,
the lock, and `logs/`, all private to `dl`. SQLite uses a rollback journal and
full synchronous writes, never WAL, whose shared memory a Docker Desktop bind
mount does not support reliably. Every change commits before it is acted on or
reported. The schema version is `PRAGMA user_version`, now 1; an unknown or
damaged store is an error, never repaired or reset.

A job is one URL with one preset (DEC-42). Its record:

| Field | Meaning |
| --- | --- |
| `id`, `submission` | Increasing integers, never reused; the jobs of one `dl`, `batch`, or retry share a submission |
| `preset`, `url` | `video` or `gallery`; any nonempty string without CR, LF, or NUL, never normalized |
| `lane` | The preset for a batch job, null for an immediate one |
| `source`, `revision`, `user_agent` | What the host pinned; both identifiers null for anonymous |
| `state`, `wait` | §3; null, `{"reason":"throttle","until":T}`, or `{"reason":"vpn"}` while queued |
| `attempt`, `cancel_requested` | From 1; whether a cancel was asked for |
| `created_at`, `queued_at`, `started_at`, `finished_at` | UTC, `YYYY-MM-DDTHH:MM:SSZ`, null until reached |
| `exit_status`, `error` | The runner's status; the worker's reason, such as a failed launch |

Queue order is a stored counter, not a timestamp, so ties and clock changes
cannot reorder jobs.

Each attempt's log is `logs/<id>-<attempt>.log`: the runner's output as raw
bytes, to which the worker adds nothing. Earlier attempts' logs stay. Records
and logs are kept indefinitely
([#65](https://github.com/johnfoland/downloadinux/issues/65)).

*Duplicates.* A URL whose preset and exact text match a queued or running job
creates no job; the reply names that one, which keeps its own queue and
cookies. A finished job never blocks a resubmission. A submission is recorded
whole or not at all.

### 3. States and transitions

| From | Event | To |
| --- | --- | --- |
| `queued` | the scheduler starts it | `running` |
| `queued` | cancel | `cancelled` |
| `running` | the runner exits 0 | `succeeded` |
| `running` | it exits non-zero after a cancel request | `cancelled` |
| `running` | it exits non-zero while the worker is stopping | `interrupted` |
| `running` | it exits non-zero otherwise, or cannot be started | `failed` |
| `running` | the worker finds it running when it starts | `interrupted` |
| `failed`, `cancelled`, `interrupted` | retry | `queued`, `attempt` + 1 |

The first matching row applies. A retry is always deliberate. It re-pins the
job's own source to that source's current revision, so refreshing a login and
retrying works. It keeps anonymous and the stored user-agent unless told
otherwise, and does not follow a changed default. A retried job joins the back
of its queue. Retrying one whose preset and URL an active job holds is refused,
naming that job (DEC-46).

### 4. Scheduling, throttling, and VPN readiness

Each preset has one batch lane, and each `dl` (or retry of `dl` jobs) is a
queue of its own (DEC-43). A queue runs one job at a time, in order; different
queues run at the same time. The store itself refuses a start that breaks queue
order or the throttle, so a scheduler fault cannot.

*Throttle.* When a lane job that ran ends, for any reason, the lane waits 120
to 289 seconds, drawn at random. The deadline is stored in the same transaction
as the end, so it survives a crash or restart. A job cancelled while queued
draws none (DEC-46). `dl` is never throttled.
`DOWNLOADINUX_TEST_THROTTLE_SECONDS`, set only inside the gate's container,
shortens the wait.

*VPN readiness.* With the VPN enabled, the worker checks `nordvpn status`
before every start. Unless it reports a connection, the job stays queued, and
no job is tried again for 15 seconds. This holds whatever the killswitch says:
with it on, the download would hang; with it off, it would leave through the
host's own connection. A success is not cached, and running jobs are not
stopped when a later check fails.

*Execution.* The start commits first. The worker then runs
`downloadinux-runner download` in `/downloads`, in its own process group, with
its output appended to the attempt's log. A failed launch fails that job and no
other.

### 5. Cancellation, shutdown, and reconciliation

*Cancel.* A queued job is cancelled at once. For a running one the worker
commits the request and sends `SIGTERM` to the runner, which passes it on and
removes the jar once nothing uses it. There is no `SIGKILL`: a downloader that
ignores `SIGTERM` runs until it exits or the container restarts.

*Shutdown.* On `SIGTERM` or `SIGINT` the worker drops the client it is serving,
closes its socket, starts nothing more, signals every runner, and waits up to
20 seconds. Whatever still runs becomes `interrupted`. This fits Docker's
30-second grace period, so a stop is recorded as one rather than cut off. A
submission that had committed stays queued.

*Reconciliation.* At start, before opening its socket, the worker marks every
job still `running` as `interrupted`. Queued jobs keep their places, and
nothing resumes by itself.

### 6. Host commands

`dl` submits and follows; `batch` imports a queue file into the preset's lane;
`watch` follows a lane until it is idle; `jobs` lists, shows, prints logs,
cancels, retries, and exports (DEC-44).

- *Order.* Input and user-agent are checked first, then cookies are pinned
  once, then one submission is sent. A refused command neither migrates cookies
  nor submits. The host never resends a submission whose reply was lost: it may
  have committed.
- *Following.* Logs go to standard output as raw bytes; notices go to standard
  error. Ctrl-C, a closed terminal, or `SIGTERM` detaches: the jobs carry on,
  the CLI says how to follow or cancel them, and exits 128 plus the signal.
- *Exit status.* `dl` exits 0 when every job succeeded, with the runner's
  status when its only job did not, and otherwise 1. `watch` exits 0 once the
  lane is idle, even if a job failed. `jobs cancel` and `jobs retry` act on
  every ID they can, and exit 1 if any was refused or unknown.
- *Retry.* Every job is pinned before any is retried; a source that cannot be
  pinned fails the whole command.
- *Output.* Human output escapes control characters in anything that came from
  outside, since a queue file can carry terminal escapes. JSON, logs, and
  exports are unchanged. `jobs list --json` is `{"jobs":[…]}`; `jobs show
  --json` is `{"job":…,"logs":[{"attempt":N,"path":P}]}`.

*Queue files.* UTF-8, one URL per line; blank lines and lines starting `#` are
skipped. The file may be anywhere on the host, and defaults to `dlmp4_queue` or
`dlgal_queue` in `paths.downloads`. After the worker has accounted for every
URL, the host reads the file again and atomically replaces it without the URLs
that were queued or already active. Every other byte stays, including comments
and URLs added meanwhile; a symlink's target is edited and the link kept. A URL
appended during the replacement itself can be lost. If the rewrite fails, the
command says the jobs were queued; they are not cancelled.

### 7. Compatibility and retirement

tmux, the zsh batch loop, and the URL-only batch logs are gone (DEC-4, DEC-44);
old log files are left alone. Text queues are an import and export format, not
the record of work. The gallery archive and the output layout did not move.
Recreating the container (`restart`, `update`, or an `up` that changes it)
interrupts running jobs; queued ones carry on.

### 8. Health check

`doctor`'s `worker.running` is `ok` when the worker answers `status`, and
otherwise tells an image without the worker from one that is not answering.

## Python + Textual TUI

The TUI is a second front over the CLI's host operations. It has no worker
client, store access, or saved state of its own, so closing it leaves every job
running and reopening it shows the same history.

### 1. Placement, launch, and dependency (DEC-58)

The TUI is `downloadinux.tui`, on an exactly pinned Textual. *Launch:* bare
`dlx` opens it only when standard input and output are both terminals, so a
script or pipe never starts a screen; no subcommand imports Textual. Settings
load once before the screen opens, and a configuration error exits 2 without
one. Every operation then reloads the file, with the session's `--config` and
`--set`.

Launching starts nothing, and quitting stops nothing. *Entry point:* `run`
builds the app with `build_app`, as the gate's TUI smoke does, so the smoke
drives what users launch. The image does not install the TUI (DEC-65 covers
`rich-cli`'s own Textual until #131). Text the CLI and the TUI both show comes
from `downloadinux.render`.

### 2. Running operations off the UI thread (DEC-59)

The app reaches the host only through one `Backend`, each of whose methods calls
one existing operation and adds no rule. Every call runs in a thread and hands
its result back by posting a message.

- *Reads* run alongside anything; a newer one for the same place supersedes the
  older, whose result is dropped.
- *Actions*, which change something, run one at a time in the order asked, so
  two settings writes, or a cookie refresh and a submission, never interleave.
  The views an action affects re-read when it ends, whether or not it worked.

*Processes.* No child the TUI starts reads the terminal, writes to it, or gets
its signals. Standard error is captured and shown in Activity; results and
failure texts stay the CLI's. The TUI leaves its own descriptor 2 alone, since
Textual draws the screen there; Python-level writes are captured through
Textual instead. A stream is stopped by closing its process's standard input
(*Persistent worker and jobs* §1), and whatever it reports afterwards is
dropped. The TUI installs no signal handlers.

### 3. Layout, navigation, and keys (DEC-60)

Five views: Jobs, Submit, Cookies, Status, and Activity. Job and VPN state
refresh on timers, shown in the header on every view. `doctor` never runs on
one, since it makes several Docker calls. Every view is usable at 80×24, color
never carries meaning alone, and text from outside is shown as plain text,
never as markup.

It asks before cancelling a running job, before stopping or restarting the
container, and before quitting while an action runs.

### 4. Jobs view

Shows the worker's listing, the selected job, and its log, live or from an
earlier attempt, or a whole lane's. It reports a job's recorded state and error
and infers nothing, such as a failed login. A failed refresh keeps the last
listing, marked stale.

*Log text.* Escape sequences are shown, never interpreted; a bare carriage
return replaces the line, so progress meters read correctly; only the last
10,000 lines are kept. New lines stay in view unless the user has scrolled up.

Export writes a new file and never overwrites one, since a mistyped path could
be a live queue.

### 5. Submit view

Submits URLs as `dl` does, or a queue file as `batch` does, and never follows:
Jobs shows the result. *Default* cookies sends no source, so the default that
stands when the action runs is the one pinned. Choosing a destination per job is
[#99](https://github.com/johnfoland/downloadinux/issues/99).

### 6. Cookies view

Lists and inspects sources, adds, imports, and refreshes them, and sets the
default, which nothing else in the TUI changes. No cookie name or value reaches
the TUI (DEC-30). A browser export runs yt-dlp's own keyring helpers, which the
TUI does not start; they write nothing to the screen.

### 7. Status and settings view

Shows `doctor` and `config show`, edits settings as `config set` does, stores
the token, starts, stops, and restarts the container, and controls the VPN.
`build` and `update` stay in the CLI. The token appears only in its masked
field.

*VPN* (DEC-62). Switching servers or disconnecting is refused while any job is
running: with the killswitch off, the download would carry on over the host's
own connection. Connecting while disconnected is always allowed. The check
narrows the window rather than closing it, but after a disconnect the worker
starts nothing until the VPN is back. A connect never changes `vpn.server`.
`dlx vpn` has no such check.

### 8. Errors, Activity, and quitting

*Errors.* An operation's error shows the CLI's text. An unexpected exception is
recorded in Activity and does not end the app. *Activity* is the session's log,
and is not saved.

*Quitting* waits for a running action, after asking, and drops the queued ones;
none starts while the question is open. It never cancels a job or touches the
container.
