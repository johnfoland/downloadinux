# Decisions

Settled questions, so they aren't reopened by accident. Each entry says what
was decided and why, and is cited from the docs and the code as `(DEC-n)`.

- An entry is a choice that had real alternatives and that the maintainer
  ruled on. Implementation details (wording, layout, internal structure) are
  not entries: the code and its tests record them.
- Add new entries at the end, numbered one past the greatest existing ID,
  with the month they were settled.
- To change one, discuss it first, then edit the entry in place (don't delete
  it) and add one line: "Changed YYYY-MM: … because …". Update every doc and
  code site that cites it. Never give a changed decision a new ID, and never
  append "clarified" paragraphs: if the wording was unclear, fix the wording.

Each entry has this shape:

```markdown
## DEC-1: <short title> (YYYY-MM)

What was decided and why, in a paragraph or two: the alternatives it rules
out and the reason they lost.

*Where:* the docs that carry the rule, if any.
```

DEC-1 to DEC-6 are the agreed decisions from the 2026-09 architecture review.

## DEC-1: macOS and Linux hosts, downloads run in Docker (2026-09)

Support both macOS and Linux hosts, and keep download execution (yt-dlp,
gallery-dl, media tools, VPN) inside Docker. Native downloader execution on the
host and a remote-server control protocol are out of scope.

*Where:* [target design](target-design.md), *Boundaries*.

## DEC-2: Host specifics stay out of operational logic (2026-09)

Host-specific setup and file locations (home directories, usernames, browser
paths, OS tooling) are resolved once at the boundary, not threaded through
operational code. The worker does not need to know the host username or
mirror the host home directory.

*Where:* [target design](target-design.md), *Configuration and paths*.

## DEC-3: Named cookie sources, selectable per job (2026-09)

Cookies come from named sources, each backed by a browser/profile export or an
imported Netscape file, and a job selects one, or runs anonymously as an
explicit choice. This replaces the single shared `cookies/cookies.txt`.

*Where:* [target design](target-design.md), *Named cookie sources*.

## DEC-4: Remove tmux entirely (2026-09)

tmux is not part of the worker or TUI architecture. Jobs outlive the UI
through persisted worker state, not a terminal multiplexer, and the TUI never
attaches to a terminal session.

*Where:* [target design](target-design.md), *Persistent worker and jobs* §7.

## DEC-5: The TUI is Python + Textual (2026-09)

The terminal UI is built in Python with Textual. Its package, dependency, and
launch are DEC-58's, its threads and child processes DEC-59's, and its views
DEC-60's.

*Where:* [target design](target-design.md), *Python + Textual TUI*.

## DEC-6: Existing download behavior is preserved as presets (2026-09)

The current `dlmp4` and `dlgal` naming, quality, metadata, archive, and
throttling choices carry over as explicit named presets and migration
defaults, rather than being redesigned.

*Where:* [target design](target-design.md), *Presets*.

## DEC-7: The host application is one Python package, installed editable (2026-10)

The shared operations layer, its CLI, and later the TUI (DEC-5) are one Python
package, `downloadinux`, in `src/downloadinux/`, managed with uv. It installs
with `uv tool install --editable .` from the checkout, so the command works
from any directory while install assets (Dockerfile, compose files, presets,
container scripts) are read from the checkout the package lives in. Two entry
points, `downloadinux` and `dlx`, call the same function: subcommands are the
CLI, and bare invocation opens the TUI on a terminal and prints help elsewhere
(DEC-58).
The CLI uses the standard library's `argparse`, not a CLI framework.

A self-contained package that bundles the install assets and works without a
checkout was considered and deferred: it moves the build context into the
package before anything depends on that. Running only through `uv run` in the
checkout was rejected because it leaves invocation outside the checkout
unsupported. One command name for both CLI and TUI keeps one thing to install
and type; `dlx` exists because it is typed daily.

*Where:* [target design](target-design.md), *Host application*. Added during
project P0001.

## DEC-8: TOML configuration at XDG locations, with flag > file > default precedence (2026-10)

User configuration is one TOML file, by default
`$XDG_CONFIG_HOME/downloadinux/config.toml` (`~/.config/…`), on macOS and
Linux alike. `--config PATH`, then `DOWNLOADINUX_CONFIG`, select another file.
Credentials live apart from settings, in `credentials.toml` beside it (mode
0600). Managed cookie material lives under
`$XDG_DATA_HOME/downloadinux/cookies` and mutable state under
`$XDG_STATE_HOME/downloadinux`. Effective settings resolve as: invocation
overrides (`--set key=value`), then the config file, then built-in defaults.
No other environment variable sets a setting, and `.env` is read only by the
migration import (DEC-13).

Platform-native macOS locations (`~/Library/Application Support`) were
rejected for one layout on both hosts, matching the user's other tools. An
environment-variable settings layer was rejected so a setting has exactly one
place to come from besides the command line.

*Where:* [target design](target-design.md), *Configuration and paths*. Added
during project P0001.

## DEC-9: Container mount contract and runtime identity (2026-10)

The container sees four host locations, always at the same paths:
`/downloads` (read-write output root), `/config` (read-only shipped presets),
`/state` (read-write state), and `/cookies` (read-write managed cookies).
Binds use Compose's long syntax so host paths may contain spaces or colons.
The container user is always `dl`; its UID and GID are applied when the
container starts, from values the CLI resolves (by default the host user's),
not baked in at build. The entrypoint creates any directory it needs under a
mount as that user. Compose has no fixed `container_name`; the project name
is a setting (default `downloadinux`).

This replaces `/home/<user>/Downloads` mirroring, build-time UID/GID, and the
fixed container name, which coupled the image to one host identity and
allowed only one instance. Build-time identity was rejected because moving
host identity required a rebuild.

*Where:* [target design](target-design.md), *Container contract*. Added during
project P0001.

## DEC-10: Presets carry media behavior only (2026-10)

Shipped preset files hold naming, quality, metadata, and throttling choices
(DEC-6) and nothing host- or credential-specific: no output root, cookie path,
or user-agent. The operations layer supplies those at invocation, from
application configuration, by arguments or a generated file under the state
directory. Shipped preset files are mounted read-only and never written by
routine operation. The user-agent is a setting in the user config; refreshing
it writes that file, not a tracked one.

Rewriting tracked configs in place (the current `just useragent`) was rejected
because it dirties the checkout and mixes credential policy into media
behavior.

*Where:* [target design](target-design.md), *Presets*. Added during project
P0001.

## DEC-11: VPN is a per-config switch, off for a fresh config (2026-10)

`vpn.enabled` decides whether the container runs with NordVPN. When it is off,
the CLI starts Compose without the VPN overlay file (no `NET_ADMIN`/`NET_RAW`,
no `/dev/net/tun`, no `systempaths=unconfined`, no NordVPN variables) and the
entrypoint does not start `nordvpnd`. A freshly initialized config has the VPN
off; a config imported from an existing `.env` has it on, so the existing
setup is unchanged. The image still contains NordVPN either way; whether VPN
belongs in a separate service stays open.

*Where:* [target design](target-design.md), *VPN mode*. Added during project
P0001.

## DEC-12: Health checks return a structured result (2026-10)

`downloadinux doctor` produces an ordered list of checks, each with a stable
`id`, a `status` of `ok`, `warn`, `fail`, or `skip`, a one-line `summary`, and
an optional `fix`. `--json` prints that list as JSON; the human view renders
the same data. The command exits 1 when any check fails, else 0. Mount checks
report, per mount, whether the path is a mount point and whether the
container user can write to it, as separate checks, so an existing directory
is never mistaken for a working mount. No check prints a secret, and cookie
checks say a session cookie is *present*, never that a login is valid.

*Where:* [target design](target-design.md), *Health checks*. Added during
project P0001.

## DEC-13: Stage 1 migration: import `.env`, keep `just` as wrappers (2026-10)

`downloadinux config import-env` turns an existing `.env` into a config file
and credentials file (VPN on, DEC-11) and copies `cookies/cookies.txt` into
the managed cookies directory, leaving both originals in place and printing no
secret. It refuses to overwrite an existing config without `--force`. The
`just` recipes keep their names and become thin wrappers over the CLI. Batch
runs kept tmux and the zsh loop until DEC-44 replaced them. The gallery archive
stays at its host location (DEC-44).

*Where:* [target design](target-design.md), *Migration*. Added during
project P0001.

## DEC-14: `.env` lines the import rules leave open (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.

## DEC-15: Old in-container paths stay linked from D2 until D3 (2026-10)

Retired 2026-12: a temporary measure that has ended.

## DEC-16: VPN helpers with the VPN off, and the login on `set-token` (2026-10)

With `vpn.enabled` false the container runs no `nordvpnd` (DEC-11), so
`dlx vpn` refuses, exit 1, naming the setting, rather than passing the
command to a `nordvpn` client that can only fail with a socket error.
`dlx servers` still runs: it is an HTTPS request to Nord's API, useful for
choosing `vpn.server` before turning the VPN on.

`config set-token` stores the token first and logs the daemon in only when
the VPN is enabled and the container is running, passing the token through
the `docker compose exec` process's environment (`-e NORDVPN_TOKEN`), never
an argument. A refused login exits 1 even though the token was stored: the
user asked for a working login, and the old recipe's exit 0 after "Login
failed" hid exactly the revoked-token case `doctor` warns about. A failed
autoconnect afterwards stays a warning, since the login itself worked.
Logging out an already-logged-in daemon automatically was rejected: it drops
the tunnel, and with the killswitch on blocks all traffic, as a side effect
of storing a credential.

*Where:* [target design](target-design.md), *Host application* ("Commands in
the container"). Added during project P0001.

## DEC-17: Captured commands keep standard error on the terminal (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.

## DEC-18: A JSON body that is not the server list fails like a non-JSON one (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.

## DEC-19: The refused-login hint keeps the daemon's token valid (2026-10)

When `config set-token`'s login is refused, the message points at
`dlx vpn logout --persist-token`, not a plain `dlx vpn logout`. A NordVPN
daemon that is already logged in refuses every login, even with the token
it already holds, and NordVPN 5.4's `logout` revokes that token unless
`--persist-token` is given. Re-running `just token` with the working token
(after `just up` logged in at start, say) and following a plain-logout hint
therefore revoked the token being stored, and the next login was refused
again.

Checking `nordvpn account` first and treating "already logged in" as its
own outcome was rejected: the daemon cannot say whether its token is the
one being stored, so that outcome would still need the same hint, and
DEC-16's exit 1 for a refused login stands. The cost of the persisting
logout is that a rotated-away token stays valid until it expires or is
revoked in the Nord dashboard, which README already tells the user to do.

*Where:* [target design](target-design.md), *Host application* ("Commands in
the container"). Added during project P0001 (issue #17).

## DEC-20: Preset overrides are downloader arguments (2026-10)

The operations layer gives a preset its output root, cookie jar, user-agent,
and (for `gallery`) the archive as downloader arguments on every invocation
(`--paths`, `--cookies`, `--add-headers` for yt-dlp; `-o key=value` for
gallery-dl), never as a generated file under `/state`. The argument list is
then the whole contract, testable without a container and fresh on every run,
with no file to go stale between a settings change and the next download. The
archive location is an argument too, since it is a path under the output root
and DEC-10 keeps paths out of presets.

Changed 2026-10: the container shell's download helpers, and the environment
variable that gave them the user-agent, are gone, because downloads start only
from the host (DEC-33).

*Where:* [target design](target-design.md), *Presets*.

## DEC-21: `config user-agent` without a readable Chrome, or without a settings file (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.

## DEC-22: `doctor`'s check list, and what it does when something is broken (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Health checks*.

## DEC-23: `just setup` asks about the VPN only when there is nothing to import (2026-10)

`setup` keeps an existing settings file, imports an existing `.env` (VPN on,
DEC-11), and otherwise writes a fresh file with `init`, first asking
`Route downloads through NordVPN? [y/N]`. The question comes only on that
last branch, the one place where no earlier choice exists: an imported
setup already had the VPN, and an existing settings file already says. The
default stays no, as DEC-11 has it for a fresh config, so pressing Enter or
running setup without a terminal gives a working VPN-off setup. With the VPN
off, setup skips the token prompt, since a token would do nothing until the
VPN is enabled. Not asking at all was rejected: the tool's main use is behind
the VPN, and a user would otherwise have to find and edit `vpn.enabled`
before their first download.

`.env` becomes the legacy import format only. Setup no longer writes it, but
`.env.example` and `just env` stay (recipe names are preserved during Stage 1)
for an install that still wants to import one.

*Where:* [target design](target-design.md), *Migration*. Added
during project P0001, with the maintainer's choice of the question.

## DEC-24: No-clobber writes fall back to an exclusive reservation (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Host application*.

## DEC-25: Cookie export success is independent of the probe (2026-10)

Retired 2026-12: a temporary measure that has ended.

## DEC-26: The runtime user owns application home directories (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Container contract*.

## DEC-27: Reservation cleanup requires verifiable identity and working OS calls (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Host application*.

## DEC-28: Cookie sources use an atomic registry and immutable managed revisions (2026-10)

Named sources live in the effective `paths.cookies`, with one versioned JSON
registry holding their origins, current revision, refresh timestamp, and nullable
application default. The name is the stable ID. Canonical Netscape material is
an immutable managed copy under a random revision ID. A host writer lock and
one atomic registry publication commit a successful change together; readers
use retained immutable revisions without relying on advisory locks crossing
Docker's host boundary. Imported files remain external origins for explicit
refresh, never linked working credentials. New stores default to anonymous;
registration alone never switches accounts. Site defaults, renaming/deleting
sources, and canonical revision pruning are outside Stage 2.

Separate mutable metadata and jar publication was rejected because interruption
could expose a new jar with an old revision or origin. Linked imports were
rejected because external edits could change credentials without refresh.
Revisions derived from cookie contents were rejected in favor of opaque random
identities, keeping credential-derived data out of ordinary metadata.

*Where:* [target design](target-design.md), *Named cookie sources / Source store
and publication*. Added during project P0003 (issue #34).

## DEC-29: Browser export uses a host adapter without a live-site probe (2026-10)

Stage 2 supports Firefox, Chrome, and Chromium on macOS and Linux through an
injectable adapter around a locked host Python yt-dlp dependency. It extracts
and serializes cookies directly without submitting a URL. Browser profiles,
Firefox containers, and supported Linux Chromium keyrings are explicit
selectors; unsupported combinations fail. A reported extraction warning/error
fails conservatively, preserving the existing source rather than publishing a
partial export. Clean empty exports are allowed. Netscape imports use managed
copies, and refresh explicitly re-reads the stored origin. Registration exports
before publishing; replacement requires `--replace`. Selection is a separate
operation except for the explicit `just cookies` compatibility account switch.

A subprocess running a simulated download was rejected because it restores the
probe coupling Stage 2 removes. Implementing browser database/decryption logic
ourselves was rejected because yt-dlp maintains that platform-specific work.
Supporting every browser in its adapter immediately was deferred to keep the
first support and validation matrix bounded. Linux keyring prerequisites must
be documented rather than assuming an installed browser is sufficient.

*Where:* [target design](target-design.md), *Named cookie sources / Registration,
refresh, and parsing*. Added during project P0003 (issue #34).

## DEC-30: Cookie parsing and inspection share a strict, secret-free contract (2026-10)

Imports, exports, migration, inspection, and health use the same Netscape parser,
retaining session and expired records, HttpOnly, secure, and domain semantics.
A header-only jar is valid. Invalid rows, duplicate domain/path/name keys, bad
UTF-8, flags, or expiry fail with the path, line, and field, never the offending
content. Inspection exposes source metadata, domain counts, expiry partitions,
and recognized session-cookie presence; it emits no cookie values or individual
cookie names and never asserts that authentication is valid. Time is injectable.

Header/text matching was rejected because it accepts malformed credentials and
loses expiry semantics. Silently dropping bad rows or choosing among duplicate
credentials was rejected because consumers could disagree about the account.
Live authentication tests were rejected as part of inspection: presence and
expiry can be established locally without revealing cookies or depending on a
site's current behavior.

*Where:* [target design](target-design.md), *Named cookie sources / Registration,
refresh, and parsing* and *Compatibility and migration* (health checks). Added
during project P0003 (issue #34).

## DEC-31: Pin source identity and revision at submission; copy at startup (2026-10)

Explicit named selection wins over the application default; explicit anonymous
bypasses the source store entirely. At submission, the default is resolved to a
source and that source's immutable current revision is pinned. Both IDs are
stored, never cookie contents, and the revision stays available until
execution. An unknown source or unavailable pinned revision fails rather than
changing account or substituting newer cookies.

A job is one URL. Each attempt gets its own private copy of the pinned
revision, made by the container runner immediately before execution; the runner
never resolves a default or current revision itself. It holds a lease that the
cookie-consuming processes inherit, and removes the copy when they have ended.
Cleanup runs in the Docker Linux environment and removes only directories whose
lease is free, never by age or by guessing from host process IDs.

Creating working jars at submission was rejected as unnecessary: immutable
revisions already preserve the selected material. Refreshing cookies between
the URLs of a batch was rejected because it changes an active selection.
Cleaning up when the host command returns was rejected because jobs outlive it.

Changed 2026-10: the revision is pinned at submission, not read at startup,
because submitted work should keep the credentials chosen for it (maintainer).
Changed 2026-10: a jar belongs to one job attempt, not a whole invocation or
batch, because the worker runs one URL per job (DEC-42, DEC-43).

*Where:* [target design](target-design.md), *Named cookie sources* §1 and §3.
Added during project P0003 (issue #34), with the maintainer's choice.

## DEC-32: Cookie operations do not set or infer the user-agent (2026-10)

Keep `downloads.user_agent` and the static explicit Chrome default, with a
non-persistent literal override on `dl` and `batch`. Add an explicit-literal
form of `config user-agent`; the no-argument DEC-21 lookup remains optional
compatibility. Refresh, setup, and source selection never run that lookup or
change the setting. Stage 2 doctor checks that a literal is present and suitable
for a header, without accessing a browser or enforcing historical quality
claims. Source metadata contains no user-agent policy.

Automatically matching the source's browser was rejected because Firefox
cookies and an explicit Chrome literal are an intentional existing workflow.
Requiring local Chrome discovery was rejected because imports and anonymous
execution must work on Linux and without a browser. DEC-21's existing optional
command behavior is preserved; its use in the Stage 1 required recipe chain
ends with Stage 2 rather than reopening that bounded Stage 1 decision.

*Where:* [target design](target-design.md), *Named cookie sources / User-agent
policy*, *Compatibility and migration*, and *Presets*. Added during project
P0003 (issue #34).

## DEC-33: Migrate the Stage 1 jar once and keep host download commands (2026-10)

When there is no source registry, a cookie-aware host operation parses the
managed Stage 1 jar and registers a nonempty one as the file source `legacy`
and default. A missing or valid empty jar yields an anonymous store; invalid
material fails without changing it. Migration is locked and idempotent, leaves
both old jars in place, and never writes them from a downloader afterwards.
Explicit anonymous mode bypasses it. `config import-env` keeps DEC-13's copy
behavior; migration follows on the first source-store operation.

`just cookies [profile]` explicitly creates or replaces, exports, and selects
the Firefox source in one publication. Setup preserves a named default
regardless of Instagram cookies; with an anonymous default, it offers an
optional Firefox export, no by default or at end of input. Managed downloads
start from the host: the container's `dlmp4`, `dlgal`, `dlmp4_batch`, and
`dlgal_batch` shortcuts are retired, and the container runner never migrates,
chooses a default, or accesses a browser. `just shell` remains for diagnostics.

Manual-only migration was rejected because existing downloads would silently
become anonymous after upgrade. Reusing the old jar as a working jar was rejected
because it would retain cross-invocation writeback. Mandatory Firefox export was
rejected because imported and unattended setups must be usable independently.

Changed 2026-10: the container's download shortcuts are retired rather than
kept, because managed downloads begin from the host terminal (maintainer).

*Where:* [target design](target-design.md), *Named cookie sources / Compatibility
and migration*. Added during project P0003 (issue #34), with the maintainer's
choice.

## DEC-34: Snapshot metadata and interrupted staging have explicit formats (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Named cookie sources* §3.

## DEC-35: Snapshot locks are taken on a reopened descriptor (2026-10)

The allocation lock and each snapshot lease are created (or found) by one
open, then opened again without `O_CREAT`; the producer checks that both opens
name the same regular file and takes its lock only through the second
descriptor, which is the one a runner keeps and passes on. On Docker Desktop's
macOS file sharing, a `flock` held through the descriptor whose open created
the file does not exclude other opens of that file, while a lock held through
a descriptor that opened an existing file does. Locking the creating
descriptor therefore let cleanup acquire an active lease and delete a live
snapshot, and let cleanup run while a first allocation held a newly created
lock. Native Linux filesystems, named volumes and macOS host filesystems
enforce both, which is why host and CI tests could not show it.

Locking the creating descriptor was rejected because `/state` is a host bind
mount on macOS, the supported Docker Desktop case. Keeping snapshots off bind
mounts was rejected because the state root is a configured, shared host
directory (§3). A different lock primitive was not adopted: POSIX and OFD
locks behaved the same as `flock` in the probe, and `flock` keeps lease
inheritance by descriptor.

*Where:* [target design](target-design.md), *Named cookie sources* §3,
*Snapshots*. Added on 2026-10-10 in
PR #45, from its credential-free Docker Linux evidence
(`tools/snapshot_evidence.py`).

## DEC-36: The container runner is a standard-library entry point that waits on a lifetime pipe (2026-10)

The image ships the checkout's package at `/opt/downloadinux` and a
`downloadinux-runner` executable run by the system `/usr/bin/python3 -I`, with
`download` and `cleanup` subcommands taking explicit roots, an explicit
source/revision pair or `--anonymous`, the effective user-agent, and a canonical
preset. The runner builds the downloader's argument list itself from the shared preset table, so only it knows the private jar path. It
starts that child in a new process group with `/dev/null` input, forwards
`SIGINT`, `SIGTERM`, `SIGHUP`, and `SIGWINCH` to the group, and after the direct
child exits waits for end-of-file on a lifetime pipe whose write end travels
with the lease, before owner teardown. Exit statuses follow Named cookie
sources §3; `cleanup` prints `{"removed": N, "skipped": M}`.

Installing the package into `/opt/venv` was rejected because that interpreter
carries yt-dlp and other third-party packages the runner must not depend on.
Copying only the modules the runner imports was rejected because a new import
would fail only in the image; the import-blocking tests already prove the
standard-library boundary. A placeholder token in a host-built argument list
was rejected because it would make the host and the runner share an encoding
for the jar path. Waiting for the process group to empty was rejected because
the container's PID 1 (then `sleep`) never reaped orphans, and a zombie keeps a group
alive; making the runner a Linux child subreaper was rejected as Linux-only and
untestable on a macOS host, while the pipe tracks exactly the processes that
inherited the lease. Giving the child the terminal's foreground group was
rejected because the runner would then miss keyboard signals and have to
reclaim the terminal; `/dev/null` input keeps the background group from being
stopped by a terminal read, and the presets read no input.

Changed 2026-10: the `batch` subcommand is gone, because the worker runs
`download` once per job (DEC-44).

*Where:* [target design](target-design.md), *Named cookie sources* §3,
"Runner interface and process lifetime". Added on 2026-10-10 for issue #34,
after the snapshot library landed in PR #45; it specifies what DEC-31 left to
the runner and changes no decided behavior.

## DEC-37: The host cleanup and explicit user-agent fronts have fixed reports (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.

## DEC-38: The Firefox export and setup cookie step are `cookies` subcommands with fixed reports (2026-10)

`just cookies [profile]` runs a new `cookies firefox [PROFILE]` subcommand. It
creates or replaces the source `firefox`, whatever its kind, and selects it as
default in the same publication. It needs no `--replace` and takes no keyring
or container, and its success and errors are `add-browser`'s. Setup's cookie
step is `cookies setup`, with no operand. It keeps a named default and prints a
fixed line and that source's summary, or, with an anonymous default, prompts
`Export Firefox cookies now? [y/N] `: only `y`/`yes` (any case) exports, and a
failed export exits 1 so the recipe can report it and continue.

A `--default` flag on `add-browser` was rejected: it would make account
switching depend on remembering `--replace` as well, and blur §2's rule that
generic registration leaves the default alone. Folding the export into
`cookies setup --export` was rejected because the account switch is a
standing action, not part of setup. The maintainer chose the dedicated
subcommand.

*Where:* [target design](target-design.md), *Named cookie sources* §2 (command
table) and §5 (the `just cookies` and setup paragraphs). Added on 2026-10-10
for issue #34, before the cutover's preparation was cut; the maintainer chose
the command name.

## DEC-39: Host launch through the runner and doctor's Stage 2 rows are pinned exactly (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Named cookie sources* §3 to §5.

## DEC-40: The cutover's option errors, recipes, and setup step have fixed shapes (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.

## DEC-41: The worker runs in the download container and is reached through `compose exec` (2026-10)

Stage 3's worker is a standard-library program, packaged like the runner
(DEC-36), that runs as the download container's main process under Docker's
init. It shares the container's network, so the VPN covers it as it covers
downloads today. It listens on a Unix socket inside the container's own
filesystem, and the host reaches it only by running a client subcommand of the
same executable through `docker compose exec`, which prints JSON replies. The
worker is the only process that opens the job store, a SQLite database under
`/state/jobs/` with a rollback journal, and only one worker may use a state
root, enforced by a lock taken on a reopened descriptor (DEC-35).

A published port with an HTTP API was rejected: the design needs no network
API for local Docker, and a port is one more thing to secure and collide.
Letting the host open the database or a socket through the bind mount was
rejected because locks and shared memory do not cross Docker Desktop's file
sharing reliably (DEC-35's evidence), and WAL needs that shared memory. A
separate worker service was rejected because it would need the VPN's network
namespace and every mount anyway, and the open VPN-packaging question stays
separate. Running the worker beside `sleep infinity` from the entrypoint was
rejected because nothing would restart it or forward `docker stop` to it.

*Where:* [target design](target-design.md), *Persistent worker and jobs* §1
and §2, *Boundaries*, *Container contract*. Added on 2026-10-11 for
issue #64, with Stage 3's design.

## DEC-42: Jobs are per-URL records with explicit states, retried by hand (2026-10)

A job is one URL with one preset, an integer ID, the host-pinned cookie
selection and user-agent, a state (`queued`, `running`, `succeeded`, `failed`,
`cancelled`, `interrupted`), a wait reason while queued, an attempt count, and
one log per attempt. A queued or running job with the same preset and URL
blocks a duplicate; finished jobs never do. Jobs found running when the worker
starts, or still running when it stops, become `interrupted` and wait for a
deliberate retry; queued jobs carry on. A retry is a new submission of the
next attempt: the host re-pins the job's own source to its current revision,
keeps anonymous and the stored user-agent unless the retry overrides them, and
never follows a changed default. Records and logs are kept indefinitely
(retention is issue #65).

One job per invocation was rejected because a multi-URL `dl` or a whole queue
could then be retried, cancelled, or deduplicated only as a block. Random
32-character IDs were rejected for a CLI where IDs are typed. Re-queuing
interrupted jobs automatically was rejected with the maintainer: a restart
should leave explicit, recoverable state, not repeat work unasked. Retrying
with the originally pinned revision was rejected because the usual reason to
retry is a refreshed login; DEC-31's guarantee covers an attempt, and a retry
is a new one.

*Where:* [target design](target-design.md), *Persistent worker and jobs* §2
and §3. Added on 2026-10-11 for issue #64, with the maintainer's choice for
interrupted jobs.

## DEC-43: Batch lanes keep the throttle, `dl` starts at once, and jobs wait for the VPN (2026-10)

Each preset has one batch lane that runs its jobs one at a time, in the order
they were queued, at least 120 to 289 seconds apart (drawn whenever a lane
job that ran ends, stored so it survives a restart). Each `dl` is a queue of its own:
it starts at once, unthrottled, and runs its URLs one after another; both
lanes and any number of `dl` submissions run at the same time. With the VPN
enabled, the worker starts no job until `nordvpn status` reports a
connection, rechecking every 15 seconds, and shows the job as waiting for the
VPN. Cancelling sends `SIGTERM` to the job's runner, which forwards it to the
downloader's group (DEC-36); there is no `SIGKILL` escalation. Stopping the
worker signals every runner, waits up to 20 seconds, and records what is
still running as interrupted.

Putting `dl` jobs at the front of a lane, or one global lane, was rejected
with the maintainer: today a `dl` runs alongside both batches, and a long
video in a lane would hold it for hours. Running a multi-URL `dl`'s jobs in
parallel was rejected because one yt-dlp ran them in turn and sites throttle
bursts. Gating on the VPN only with the killswitch on was rejected: without
it, a disconnected VPN sends downloads out through the host's connection,
which `vpn.enabled` exists to prevent, and with it the download would hang.
Escalating to `SIGKILL` was deferred: the worker cannot reach the downloader's
group except through the runner, and the presets' downloaders exit on
`SIGTERM`.

*Where:* [target design](target-design.md), *Persistent worker and jobs* §4
and §5. Added on 2026-10-11 for issue #64, with the maintainer's choice of
immediate `dl` jobs.

## DEC-44: `dl` follows and detaches, `batch` consumes its queue file, and tmux goes (2026-10)

`dl` submits its URLs and follows their logs; Ctrl-C, a closed terminal, or
`SIGTERM` detaches and leaves the jobs running, and `--detach` skips following.
`batch` reads a queue file from any host path, submits its URLs to the
preset's lane in one all-or-nothing submission, then rewrites the file without
the URLs it queued or found already active, keeping comments and other lines.
`watch` follows a lane. New `jobs` commands list, show, print or follow logs,
cancel, retry, and export failed, cancelled, and interrupted URLs as a queue
file. `doctor` gains `worker.running`. At one cutover pull request, the image
drops tmux and the zsh batch loop, the runner's `batch` subcommand goes, every
job uses its preset's one argument list (the gallery batch's `-q` goes), and
the URL-only batch logs stop. The gallery archive and output layout stay where
they are.

Cancelling on Ctrl-C was rejected with the maintainer: it would make Ctrl-C
and a closed terminal disagree, and jobs are meant to outlive the CLI.
Leaving the queue file untouched or renaming it was rejected with the
maintainer: appending URLs and running `just batch` again should keep working
as it does today, with failures kept in job history rather than the file.
Keeping the queue under `paths.downloads` was rejected because the host now
reads it. Keeping `-q` for batch jobs was rejected because it quieted a shared
terminal, and each job now has its own log. Moving the archive into `/state`
was rejected: DEC-6 preserves it, and moving it would gain nothing.

*Where:* [target design](target-design.md), *Persistent worker and jobs* §6
to §8, *Host application*, *Health checks*. Added on 2026-10-11 for issue #64,
with the maintainer's choices for Ctrl-C and the queue file.

## DEC-45: The worker store has a versioned foundation and atomic submissions (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Persistent worker and jobs* §1 and §2.

## DEC-46: The job store owns lifecycle transitions; queued cancels draw no throttle, and retries never shadow active work (2026-10)

Cancelling a lane job while it is queued draws no throttle delay: the delay
spaces requests to a site, and a job that never ran made none. A job whose
runner could not be launched did enter `running` and still draws one, so a
broken launch cannot fail a whole lane at once.

Retrying a job whose preset and URL a queued or running job holds is refused
for that ID, naming the holder: a retry names a specific job, and reporting it
as a duplicate would leave that job terminal while the command appeared to
succeed.

Drawing a delay for a queued cancel and treating a shadowed retry as a
duplicate were both rejected by the maintainer.

*Where:* [target design](target-design.md), *Persistent worker and jobs* §3
and §4. Added on 2026-10-12 for issue #64.

## DEC-47: Scheduler passes commit before launch, show the first blocking gate, and retry VPN failures on monotonic time (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Persistent worker and jobs* §4.

## DEC-48: The worker runs each attempt into its own log, signals only runners, and bounds shutdown by one blocking wait (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Persistent worker and jobs* §4 and §5.

## DEC-49: Shutdown reports a signal error only after its wait and mark (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.

## DEC-50: The worker service serves one request per tick and logs store failures in its loop rather than exiting (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Persistent worker and jobs* §1.

## DEC-51: Worker clients print one versioned JSON object, and their exit status separates a refusal from an unreachable worker (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Persistent worker and jobs* §1.

## DEC-52: A stop drops the client being served, so the worker's stop fits the grace period (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Persistent worker and jobs* §5.

## DEC-53: Host worker calls share the client's reply rule and map every other status to a fixed failure (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Persistent worker and jobs* §1.

## DEC-54: Job clients filter in the worker, and `logs` reads chunks over short requests, ending when its standard input closes (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Persistent worker and jobs* §1.

## DEC-55: Host job commands check reply shapes, re-pin only retryable jobs, and detach by closing the follower's input (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Persistent worker and jobs* §1 and §6.

## DEC-56: Host submissions check URL correspondence; queue imports preserve retained bytes and report committed work on consumption failure (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Persistent worker and jobs* §6.

## DEC-57: Following polls through a client, preserves attempt boundaries, and separates notices from log bytes (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Persistent worker and jobs* §1 and §6.

## DEC-58: The TUI is a Textual subpackage behind bare invocation on a terminal, a front over the existing host operations (2026-10)

The TUI is `downloadinux.tui`, on `textual==8.2.8` as an exactly pinned
runtime dependency of the one package. Bare `dlx` opens it when standard input
and output are both terminals and prints help otherwise; only that path
imports Textual. It loads the settings once before the screen opens (a
configuration error exits 2 without a screen), passes the session's
`--config` and `--set` to every operation, and lets each operation reload the
file. It adds no worker client, socket request, store access, or host state:
every view is built from the CLI's host operations, and the shared human
renderers move from `cli.py` to `downloadinux.render` unchanged. Launching
starts nothing and quitting stops nothing.

An optional extra (`downloadinux[tui]`) was rejected: DEC-7 keeps one thing
to install, and a bare `dlx` that sometimes cannot open its UI would be a
second failure mode to explain. A separate `dlx tui` subcommand was rejected
because DEC-7 already reserves bare invocation; `just tui` is the recipe.
Opening the TUI whenever stdout alone is a terminal was rejected so that
`dlx < file` or a pipe never starts a screen. A TUI-side job cache or a
long-lived worker connection was rejected: the worker serves one short
request per tick (DEC-50, DEC-54), and job history is durable only in the
worker. Re-rendering the CLI's text in the TUI by calling `cli.py` was
rejected because the TUI would import the argument parser and its signal
handling; moving the renderers keeps one definition of each text. The
ExifTool helper stays a shell utility.

*Where:* [target design](target-design.md), *Python + Textual TUI* §1 and
the *Host application* note on bare invocation. Added on 2026-10-15 for
issue #98; clarifies DEC-5 and DEC-7.

## DEC-59: TUI calls run in thread workers with a serial action queue, and no child process touches the terminal (2026-10)

Every host operation the TUI calls runs in a Textual thread worker through one
backend object. Reads (listings, shows, logs, follows, cookie and config
reads, doctor) run alongside anything, one per pane and kind, the newer
superseding; actions (everything that changes state) run one at a time in the
order asked. The TUI injects its own runners: each child gets `/dev/null` or
its contract's pipe on standard input, captured standard output as before,
standard error in a temporary file recorded in Activity, and a new session.
The app leaves its own descriptor 2 alone, since Textual draws the screen
there; Python-level writes to standard output and error are taken from
Textual's print capture and recorded in Activity. A pane stops a stream by
closing the child's standard input, DEC-55's detach, and discards whatever
that stream reports afterwards. No signal handler is installed.

Running operations on the event loop was rejected: every one blocks on
Compose or the filesystem. Converting the host operations to asyncio was
rejected because the CLI and the gate's tests depend on their synchronous
generators and injectable runners, which threads reuse unchanged. Letting
actions run concurrently was rejected: two settings writes would race on one
file, and a submission beside a cookie refresh would pin whichever revision
won. Leaving standard error on the terminal (the CLI's DEC-17 rule) was
rejected because Compose's diagnostics would scribble over the screen;
discarding it was rejected because they explain failures. Closing a blocked
generator from the UI thread was rejected because Python refuses to close a
running generator; stopping the child through its lifetime pipe uses the
contract the worker client already honors. Reporting the error a stopped
stream raises was rejected: the user asked for it to stop.

Changed 2026-10: the app's own descriptor 2 is no longer redirected to a file
while the screen is up, because Textual draws the screen there, and keeping it
visible meant replacing a private attribute of Textual's driver (maintainer).

*Where:* [target design](target-design.md), *Python + Textual TUI* §2 and
§8. Added on 2026-10-15 for issue #98. DEC-17's rule for standard error is the
CLI's.

## DEC-60: The TUI has five views, refreshes on fixed rules, and renders logs as escaped text (2026-10)

The views are Jobs, Submit, Cookies, Status, and Activity. Job and VPN state
refresh on timers; `doctor`, settings, and cookies are read on demand and after
the actions that change them. Logs are shown as escaped text, following the
selected job or a lane, and only the last 10,000 lines are kept. Submit never
follows a job. Export writes only a new file. The TUI runs `up`, `down`, and
`restart`, edits settings (DEC-61), stores the token, and controls the VPN
(DEC-62); build, update, cleanup, and a per-job destination (#99) stay out of
it.

Running `doctor` on a timer was rejected because it makes several Docker calls
per run. Interpreting ANSI sequences in logs was rejected: logs can hold any
bytes, and the CLI's human output already escapes control characters. An
unbounded log pane was rejected because a long download's progress output would
grow without limit; the whole log stays one `dlx jobs logs` away. Following each
submission as `dl` does was rejected because the Jobs view already shows it.
Writing an export to an existing file was rejected because a mistyped path could
overwrite a live queue file. Build and update were left out at the maintainer's
choice because their output is long and they rarely run.

Changed 2026-10: VPN controls joined the TUI, because finding out why jobs wait
on the VPN and fixing it should not need a second terminal (maintainer; DEC-62).

*Where:* [target design](target-design.md), *Python + Textual TUI* §3 to §7.
Added on 2026-10-15 for issue #98; the maintainer chose the lifecycle scope and
the batch, export, lane, and token extras.

## DEC-61: `config set` and `config unset` write one setting with the file's validation and comments kept (2026-10)

`config set KEY VALUE` parses VALUE as `--set` does, validates it as a file
value (plus no CR, LF, or NUL in a string, and a nonempty user-agent), and
writes the untyped TOML value into the settings file with `tomlkit`, keeping
comments and permission bits and writing nothing when the file already holds
it; a missing file becomes `init`'s starter file with the value in it.
`config unset KEY` removes the key so it takes its default, writing nothing
when it is absent. Both are shared operations returning a `SettingWrite`, so
the TUI's settings editor and the CLI write identically, and both print fixed
texts, warning when a `--set` on the same invocation overrides the key. They
never touch the credentials file or the container.

A TUI-only settings writer was rejected at the maintainer's choice
(2026-10-15): the CLI would then have no way to make the same edit, against
the rule that the fronts share operations. Editing only the `paths.*`
settings was rejected for the same reason. Writing the typed (expanded) path
was rejected because it would replace a `~` the user wrote with their home
directory. Restarting the container after a write was rejected: a restart
interrupts running jobs, which must be the user's explicit choice. A
`config set` for the token was rejected because the token belongs in the
credentials file at mode 0600 and `config set-token` already validates it
without echo.

*Where:* [target design](target-design.md), *Configuration and paths*
("Settings writes") and the *Host application* command table. Added on
2026-10-15 for issue #98.

## DEC-62: The TUI connects and disconnects the VPN through shared host operations, refusing a switch or disconnect while a job runs (2026-10)

The TUI's header shows the VPN's state on every view, read every 10 seconds
and after each VPN, settings, token, or lifecycle action, through a new
`host_vpn.state` that reads `nordvpn status` as doctor and the worker's probe
do. In Status, `o` connects to a typed target (a country, city, group, or
server, filled with `vpn.server`) or one chosen from a picker over the
`servers` ranking, returned as data by `operations.server_choices`; `O`
disconnects. `host_vpn.connect` and `host_vpn.disconnect` refuse, running
nothing, when the VPN is connected and the default job listing shows a
running job: a switch or disconnect then would either stall those downloads
(killswitch on) or carry them on over the host's own connection (killswitch
off), which `vpn.enabled` rules out. A connect while disconnected checks
nothing. A connect is for the session only and never writes `vpn.server`.

A confirmation naming the running jobs, like `down`'s, was rejected at the
maintainer's choice (2026-10-15): the leak with the killswitch off is not
something a default-No question should allow. Confirming only when the
killswitch is off was rejected because the configured killswitch can differ
from the daemon's (doctor's `vpn.killswitch` warning). Text entry alone was
rejected because `servers`' ranking is what makes a server choice useful,
and a picker alone because a country or group is a common target. Saving the
chosen server, always or by offer, was rejected (maintainer, 2026-10-15): it
keeps `dlx vpn on`'s session-only meaning, and `vpn.server` is one edit away.
A VPN panel only in Status, or doctor's rows only, was rejected because jobs
waiting with `queued: vpn` show on Jobs, where the cause should be visible.
Running `dlx vpn`'s pass-through from the TUI was rejected: its uncaptured
`exec` and `nordvpn`'s free-form output fit a terminal, not a screen, and it
passes `vpn login` a token on the command line. Adding the running-job check
to `dlx vpn` was rejected: the CLI stays a plain pass-through the user can
always force. The check reads the listing just before the command, so a job
the worker starts in between is not caught; after a disconnect the worker's
own probe holds every further job.

*Where:* [target design](target-design.md), *Python + Textual TUI* §2, §3,
and §7. Added on 2026-10-15 for
issue #98; amends DEC-60's VPN exclusion.

## DEC-63: The TUI's action queue waits while the quit question is open (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.
The contract is in the [target design](target-design.md),
*Python + Textual TUI* §8.

## DEC-64: The TUI records captured Python-level writes by lines (2026-10)

Retired 2026-12: an implementation detail; the code and its tests record it.

## DEC-65: Until `rich-cli` is retired, "no Textual in the image" is checked as no TUI in the image (2026-10)

The image never installs the TUI: the system interpreter, which runs the
worker and runner, cannot import Textual, and the venv holds no
`downloadinux` distribution and no Textual requirer other than `rich-cli`.
The gate's TUI smoke checks both inside the built image. This is interim:
[issue #131](https://github.com/johnfoland/downloadinux/issues/131) retires
`exifmod`, `rich-cli`, and ExifTool, after which the venv holds no Textual,
the check becomes the literal one, and this entry is superseded.

*Python + Textual TUI* §1 said the image does not install Textual, but the
venv's `rich-cli`, which only `exifmod` uses, has always required its own
Textual (0.1.18 in the image built for #130), so a literal check failed on
the first run. The maintainer never wanted `exifmod` in the project; the
earlier planning docs kept it without asking (DEC-44, DEC-58). Removing it
inside #130 was rejected to keep that pull request to the Stage 4 launch;
the retirement is its own chunk. Until then the narrowed check still holds
what the rule protects: the worker and runner staying standard library
(DEC-36, DEC-41) and the TUI's dependency staying on the host (DEC-58).

*Where:* [target design](target-design.md), *Python + Textual TUI* §1
*Dependency*. Added on 2026-10-21 in #130; clarifies DEC-58.

## DEC-66: The README is a short TUI-first guide; the full reference is `docs/reference.md` (2026-10)

README.md covers what someone needs to start and use downloadinux day to
day: prerequisites, `just setup`, the terminal UI and its keys, where
downloads land, turning the VPN on, the tasks the TUI can't do yet, and
common problems. Everything else it used to hold (each setup step in
detail, settings, cookie sources, the command line, batch queues, the
container's internals, and the repository layout) moved unchanged to
`docs/reference.md`. Both describe current behavior and rank together in
the authority order, after `docs/target-design.md`.

The single README had grown to about 1,200 lines and mixed a quick start
with the CLI's full contract, which made it hard to find how to just use
the tool. The maintainer's goal is to do everything from the TUI, so the
README leads with it.

*Where:* README.md, `docs/reference.md`, AGENTS.md (*Workflow*, *Settings*),
[docs/README.md](README.md). Added on 2026-10-29.
