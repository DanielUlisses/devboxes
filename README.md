# devboxes

One dev VM per client, each described by a small YAML file. The code,
defaults and template are here; the client files themselves live in a
private repo, `DanielUlisses/devbox-clients`, so client names, orgs and repo
names stay out of this public one.

## Layout

```
defaults.yaml          defaults every client inherits (resources, base skills)
clients/_template.yaml documented template; every field explained (the only file in clients/)
bin/devbox-config      prints a client's resolved config, or fails naming the bad field
bin/devbox-create      creates, starts and bootstraps a client's container on the Proxmox host
bin/devbox-sync        syncs a client's box to this checkout's config, from your machine
bin/devbox-destroy     stops and destroys it
bin/devbox-tmp-disk    moves an existing box's /tmp onto its own volume, restarting the box
bin/devbox-host        this machine's side of the boxes: ssh config entries, herdr machines, host keys
bin/devbox             runs inside a box: `devbox bootstrap`, `sync`, `login`, `finish`, `update`, `upgrade`, `maintenance`, `logout`, `rc`
bin/devbox-agent-instructions  prints a box's agent instructions (~/.claude/CLAUDE.md, ~/AGENTS.md) from a resolved config
bin/devbox-browser     $BROWSER in a box: prints URLs instead of opening them
bin/devbox-claude-desktop  a box's Claude Desktop, in an xpra session (claude_desktop: true)
bin/devbox-desktop     shows that app's windows on your machine, over ssh
bin/devbox-run         the runner: detached Claude Code sessions in tmux (start, status, log, say, resume)
bin/devbox-runner-dispatch  a runner box's dispatcher: one just-in-time Actions runner per queued job
bin/devbox-runner-job  what a job's sandbox runs: its own /etc, dockerd and copy of the runner
bin/devbox-runner-hook  a deploy box's job-started hook: fails any job but a trusted deploy
bin/devbox-hub-deploy  a hub (or gateway) box's deploy user's shell: only push /opt/ticket-board and reinstall it
bootstrap.sh           first thing a new box runs: clones this repo, hands over to devbox
dotfiles/              bash, git, tmux, gh and nvim config stowed into every box (no identity, no secrets)
packages/claude-desktop/  Anthropic's Claude Desktop .deb as a pacman package, and the key it is checked with
lib/pve.sh             the one way bin/ scripts talk to the host
lib/host-name.sh       what a Proxmox host's ssh name may be, for devbox-config and the bash scripts
host/setup.sh          prepares the dedicated Proxmox host (run on the host)
host/tailscale-only.sh no-subscription repo + tailnet for a shared Proxmox host, no firewall
.githooks/pre-commit   refuses commits that fail the checks or leak secrets
```

## Pre-commit checks

Once per clone:

```
git config core.hooksPath .githooks
```

The hook checks the staged content (not the working tree) and refuses the
commit, naming the file and the reason, when:

- `shellcheck` fails on a staged shell file (`bin/*`, `lib/*.sh`,
  `bootstrap.sh`, `host/*.sh`, `.githooks/*`, `dotfiles/bash/*`);
- `bin/devbox-config` rejects a staged client file or `_template` (a staged
  `defaults.yaml` checks every client);
- a staged file holds an email address (other than `users.noreply.github.com`,
  or a `git@<host>` SSH remote),
  a private key block, a 1Password token (`ops_…`), a GitHub token (`ghp_`,
  `gho_`, `github_pat_`), or a host name listed in `.git/devbox-deny-hosts`.

The deny-list is local and untracked, one host name per line (`#` comments
allowed), so the names it blocks never have to be written into this repo.
`DEVBOX_DENY_HOSTS` points the hook at another file. `shellcheck` comes from
PATH (every devbox has it, from mise's system config); `yq` and `jq` come from
PATH or, failing that, `mise exec`. A missing tool refuses the commit rather
than skipping the check.

## Client files: the devbox-clients repo

Client files are `clients/<client>.yaml` in the private
`DanielUlisses/devbox-clients` repo, checked out next to this one:

```
devboxes/           this repo
devbox-clients/     clients/<client>.yaml, one per client
```

`bin/devbox-config`, `devbox-create`, `devbox-sync` and `devbox-destroy` read
clients from `$DEVBOX_CLIENTS`, by default `../devbox-clients` next to this
checkout; `_template` still resolves from this repo. A client file in this
repo's `clients/` is ignored by git, and `devbox-config` refuses it.

Creating the private repo (once; already done):

```
gh repo create DanielUlisses/devbox-clients --private --clone
mkdir devbox-clients/clients
```

then add the first client (below) and push: a box that syncs from the repo
needs at least one commit on it.

Run it in the directory holding this checkout. On another machine, clone it
there with `gh repo clone DanielUlisses/devbox-clients`, or point
`DEVBOX_CLIENTS` at wherever it is.

## Adding a client

From this checkout:

1. `cp clients/_template.yaml ../devbox-clients/clients/<client>.yaml` (name: lowercase letters, digits, dashes).
2. Edit it. Delete anything you don't need; it falls back to `defaults.yaml`.
3. `bin/devbox-config <client>` and check the output.
4. Commit and push it in `devbox-clients`.

## devbox-config

```
bin/devbox-config [--json] <client>
```

Prints `defaults.yaml` merged with the client's file
(`$DEVBOX_CLIENTS/clients/<client>.yaml`), as YAML (or JSON with
`--json`). Mappings merge key by key, lists replace, except `skills`, which
appends the client's extras to the base list (duplicates dropped). `hostname` defaults to
`dev-<client>`. `role` is `devbox` (the default), `runner` (see [Runner
boxes](#runner-boxes)), `hub` (see [Hub box](#hub-box)) or `gateway` (see
[Gateway box](#gateway-box)); `claude_account`
is required only for a devbox, a runner starts from `runner_resources`
instead of `resources`, a hub from `hub_resources` and a gateway from
`gateway_resources`. A hub or gateway may not set
`claude_account`, `git_name`, `git_email`, `tools`, `skills`, `plugins` or
`repos` (`<field>: not allowed when role is hub`). `runners`
(`org`, `labels`, `max_jobs`) is allowed only on a runner, where `org` and a
non-empty `labels` are required; only a runner's resolved config has it. `host`, the ssh name of the Proxmox host the box runs on
(as in `ssh root@<host>`), defaults to empty, meaning `$DEVBOX_HOST`; it is
a label like `claude_account`, and like every client value it lives only in
the private `devbox-clients` files.

On an invalid file it prints one line per problem, each naming the field, and
exits 1:

```
devbox-clients/clients/acme.yaml: resources.cores: must be an integer >= 1 (got 2.5)
devbox-clients/clients/acme.yaml: tools[0]: must be <tool>@<version> (got "terraform")
```

Needs `jq` and [mikefarah/yq](https://github.com/mikefarah/yq) v4
(`pacman -S jq go-yq`; Arch's plain `yq` package is a different tool).

## devbox-create / devbox-destroy

```
bin/devbox-create [--light] [--dry-run] [--allow-unpushed] <client>
bin/devbox-destroy [--skip-logout] <client>
```

Both run `ssh root@<host> pct ...`, where `<host>` is the client's `host`
or, when its file sets none, `$DEVBOX_HOST`; so does `devbox-sync`, and the
first line each prints names the host it targets. `DEVBOX_HOST` has no
default: a client without `host` needs it exported (host names stay out of
this public repo), and the scripts stop before any host call when neither is
set. `devbox-create` makes an unprivileged Arch container
with `nesting=1,keyctl=1` (what Docker needs, see [Docker](#docker)) and `/dev/net/tun`, hostname from the config, tag `devbox`,
the first free VMID in 2000-2099, sized from `resources` (memory, swap,
cores, disk and `cpuunits`, its CPU weight against the host's other guests;
100 is Proxmox's default), then starts it.
`--light` caps it at 1 GB memory, 512 MB swap, 1 core and an 8 GB disk; `--dry-run` runs
every check and prints the `pct create` and `pct exec` commands, and the
backup job's `pvesh` command (see [Backups](#backups)), instead of running them.

Once started, the box bootstraps itself: `devbox-create` looks up the pushed
head of the repo's `main` on GitHub (`DEVBOX_BRANCH` picks another branch)
and `pct exec`s a fetch of `bootstrap.sh` at that commit, handing it the
client's resolved config (`devbox-config --json`, from your machine). The box
clones this public repo anonymously, so script changes must be pushed first;
the client file only needs pushing to `devbox-clients` before a sync inside
the box after `devbox login`, as the box never reads the private repo before
that. Since the box runs the pushed `bootstrap.sh` while your machine runs
its local scripts, `devbox-create` refuses when this checkout's HEAD is not
that pushed commit; `--allow-unpushed` creates anyway.

The test host is shared, so the scripts never change the host itself:
`lib/pve.sh` only lets through `pct create/start/stop/destroy/exec/list`
and read-only queries (`pct config/status`, `pvesh get /cluster/resources`
and `/cluster/backup`, `pveam list`, `/proc/meminfo`), and refuses any `pct`
call on a VMID outside 2000-2099. The one exception is a box's backup job,
which `lib/pve.sh` only creates, changes or deletes on a dedicated host
(below). `devbox-create` refuses when the host has under 1 GB memory
available, or when the hostname is already taken. `devbox-destroy` only
touches a container tagged `devbox`, in range, with the client's hostname,
re-read from its live config just before; with no such container it exits 0.
Before stopping it, `devbox-destroy` runs `devbox logout` inside the box
(starting it first if it is stopped), which deletes the box's SSH keys from
GitHub and logs it out of tailscale; if that fails it stops, and
`--skip-logout` destroys anyway (then delete the keys titled with its
hostname on GitHub by hand).

The Arch template must already be on the host (downloading it is a host
change, left to a person): `pveam download local archlinux-base_<date>_amd64.tar.zst`.
Once a box is created, `devbox-create` runs `bin/devbox-host add` for it;
`devbox-destroy` runs `bin/devbox-host remove` once the box is gone (or when
there was none), so a box recreated under the same name starts clean. See
[devbox-host](#devbox-host).

Overrides: `DEVBOX_HOST`, `DEVBOX_BRANCH` (default `main`), `DEVBOX_STORAGE` (rootfs, default `local-lvm`),
`DEVBOX_TEMPLATE_STORAGE` (default `local`), `DEVBOX_BRIDGE` (default `vmbr0`),
`DEVBOX_BACKUP_STORAGE` (backups, default `pve-usb-backup`).

### Backups

With `backup: true` in the client file, `devbox-create` adds a Proxmox
backup job for the box: vzdump of its VMID in snapshot mode, zstd, to
`$DEVBOX_BACKUP_STORAGE` (default `pve-usb-backup`, an NFS storage on the
box's host that is another host's backup drive), on `backup_schedule` (a Proxmox
calendar event, default `02:00`, daily), keeping the last `backup_keep`
(default 7). The job's id is `devbox-<hostname>` and its comment starts with
`devbox <hostname>`; the scripts touch no other job.

- `bin/devbox-sync` adds the job when `backup` turns on, removes it when it
  turns off, and updates its schedule, retention, storage (from
  `$DEVBOX_BACKUP_STORAGE` on the machine running it) or VMID when they
  differ.
- `devbox-destroy` removes the job before anything else, and refuses to
  destroy the box when it can't, since the job would back up whichever box
  gets that VMID next. The backups already taken stay on the storage.

A backup job is a host-level change. `lib/pve.sh` only allows it on a
dedicated host, where every guest is a devbox (a container in 2000-2099
tagged `devbox`), the same rule `host/setup.sh --apply` uses. On a host
running anything else it refuses, naming the other guests: `devbox-create`
still creates and bootstraps the box, without a job, and `--dry-run` prints
the job with a note that it would be refused.

**Restoring a box**, on the host as root (a person's job, like the
template):

```
pvesm list pve-usb-backup --content backup --vmid <vmid>     # pick the archive
pct stop <vmid>                                     # if the box still exists
pct restore <vmid> pve-usb-backup:backup/vzdump-lxc-<vmid>-<date>.tar.zst --storage local-lvm --force
pct start <vmid>
```

`--force` overwrites the existing container; leave it out to restore a
destroyed box into a free VMID in 2000-2099 (the archive keeps the hostname
and the `devbox` tag). Run `bin/devbox-sync <client>` afterwards so the job
follows a new VMID. The box comes back as it was at backup time, with the
SSH key, gh and tailscale logins inside it; those may no longer be valid
(`devbox-destroy` deletes the box's keys from GitHub and logs it out of
tailscale), so get a shell in it and run `devbox login`, then `devbox
finish`, which re-adds its key to GitHub.

## devbox-host

```
bin/devbox-host [--dry-run] add [--new-box] <client>
bin/devbox-host [--dry-run] remove <client>
bin/devbox-host [--dry-run] sync
bin/devbox-host doctor
```

The developer-machine side of each box, run on your machine (WSL):

- **ssh config, twice:** a `Host <hostname>` entry (`HostName` the box's
  MagicDNS name, `User daniel`; Tailscale SSH, so no key) in `~/.ssh/config`
  and, on WSL, in the Windows `%USERPROFILE%\.ssh\config` that VS Code
  Remote-SSH reads (found with `cmd.exe` and `wslpath`, or set
  `DEVBOX_WINDOWS_SSH_CONFIG`; not on WSL, only the first). Only the block
  between `# BEGIN devboxes managed` and `# END devboxes managed` is ever
  written, rewritten whole, appended the first time; your own entries stay as
  they are, and the file is copied to `<file>.devboxes.bak` before devboxes
  first writes to it. A stowed (symlinked) config is written through the link.
- **known_hosts:** `remove`, and `add` for a box not yet listed, delete the
  box's old host keys (hostname and MagicDNS name) from the `known_hosts` next
  to each config, so a recreated box's new key doesn't stop ssh or VS Code.
  `add --new-box` (what `devbox-create` runs) deletes them even when the box
  is listed, and re-learns the key for an already saved herdr machine.
- **herdr:** `herdr machine add daniel@<hostname> --label <client>`, skipped
  when already saved; `remove` drops it. Adding needs the box on the tailnet,
  which happens at `devbox login`: until then `add` reports it pending (and
  exits 1); run `bin/devbox-host add <client>` again after logging in. It
  accepts the box's new host key first (over Tailscale, so trusting it on
  first use is safe), since herdr has no terminal to ask. A client whose
  resolved config has `role: runner` or `role: hub` gets no herdr machine: `add` (and
  `--dry-run`) says so and removes one saved earlier for that hostname; it
  still gets both ssh config entries.

`sync` rebuilds all of it from the devbox containers on every Proxmox host:
each host a client file in `$DEVBOX_CLIENTS` names in `host`, plus
`$DEVBOX_HOST`. It is for a new laptop or after boxes changed elsewhere: the
blocks list exactly the boxes found across those hosts, herdr machines and
host keys of boxes on none of them are removed, and missing herdr machines
are added, labelled with the client whose file resolves to that hostname, or
the hostname. A runner or hub box's herdr machine is removed instead of added (a box
no client file resolves to counts as a devbox). Boxes are matched by hostname, not VMID, since VMIDs on two
hosts can coincide. `sync` refuses to change anything when a host can't be
listed, when a client file doesn't resolve, or when a client sets no `host`
and `DEVBOX_HOST` is unset. That way a box on one host is never dropped
because another lacks it. It warns of a hostname found on several hosts.
`doctor` checks each box on those hosts (a client file that doesn't resolve
counts as a failure there, though the `host` it names is still checked):
listed in both configs, its MagicDNS name
resolves, `ssh daniel@<hostname> true` works from WSL and from Windows
(`ssh.exe`), and its herdr machine is reachable (for a runner or hub box:
that it has none); it also flags entries for
boxes that are gone, and exits 1 on any failure.

With nothing changed, `add`, `remove` and `sync` write nothing. The MagicDNS
suffix comes from `tailscale status` (`tailscale` or `tailscale.exe`), or
`DEVBOX_TAILNET`.

## Inside a box

`bootstrap.sh` gets pacman working (keyring, two mirrors in order so a
broken one falls through to the next, Fastly first; `devbox sync` moves older
boxes onto them and off geo.mirror.pkgbuild.com, and pacman's download
sandbox turned off when the kernel has no Landlock, as the stock Proxmox one
doesn't), clones this repo to
`/opt/devboxes` at the pinned commit, records the client, branch and the
resolved config it was handed in `/var/lib/devbox/`, then runs `devbox
bootstrap`, which:

- installs the base packages (`base-devel git openssh sudo stow jq go-yq
  unzip less mise github-cli tailscale bash-completion starship zoxide neovim
  tree-sitter-cli ripgrep fd docker docker-buildx docker-compose`; `tree-sitter-cli` builds
  nvim's treesitter parsers), generates the `en_US.UTF-8` locale and enables
  `tailscaled`;
- sets Docker's storage driver, enables `docker.service` and adds `daniel`
  to the `docker` group (below);
- adds user `daniel` with passwordless sudo, and `devbox` on the PATH;
- installs Claude Code (native installer) and puts herdr, shellcheck, the
  1Password CLI (`op`), node 26 (global, for `npx`) and Bun (Ovis runs on it) in
  mise's system config,
  `/etc/mise/config.toml`;
- stows this repo's `dotfiles/` `bash`, `git` and `tmux` packages into the user's
  home (files in the way are moved to `<file>.bak`), and copies gh's
  `config.yml` and the nvim config, since both tools write there (a re-run
  only adds files missing from the box). The shell prompt is starship's
  (its defaults; a `~/.config/starship.toml` on the box overrides them),
  and `z <fragment>` (zoxide) jumps to directories visited before. The nvim
  config is LazyVim with the plugin versions pinned in `lazy-lock.json`; its clipboard goes over OSC 52,
  so yanks reach your local clipboard through ssh and herdr. They hold no
  identity: git's `user.name`/`user.email` go in `~/.gitconfig.local`, shell
  extras in `~/.bashrc.local`, and git authenticates through `gh`;
- ends with `devbox sync`.

Every step checks first, so re-running `devbox bootstrap` is safe.

```
devbox sync [--no-pacman-upgrade]                 # inside the box, as daniel or root
bin/devbox-sync [--no-pacman-upgrade] <client>    # from your machine
```

`devbox sync` pulls the box's branch of this repo and converges the box to
the client's resolved config. Until gh is logged in, the box can't read the
private clients repo, so that config is the last one it was given
(`/var/lib/devbox/config.json`, from `devbox-create` or `bin/devbox-sync`);
once it is, `devbox sync` clones or pulls `devbox-clients` with gh into
`/opt/devbox-clients` and resolves the client from there, failing if it
can't (not pushed, no network) rather than falling back. `bin/devbox-sync`
instead resolves the config on your machine (uncommitted edits included) and
runs the sync with it over `ssh` and `pct exec`, without pulling. Each sync
stores the config it applied, which `devbox login`, `finish` and `logout`
also read. A sync:

- **packages:** installs listed packages that are missing, and base packages
  added to this repo since the box was bootstrapped. Packages dropped
  from the list since the last sync (recorded in `/var/lib/devbox/packages`)
  are marked as dependencies and removed with `pacman -Rns` unless another
  package still needs them. Base packages are never removed. A client with
  Azure DevOps repos also gets `azure-cli`, as if listed, so it goes when
  the last of them is dropped.
- **tools:** rewrites `/etc/mise/config.toml` when this repo's base tools
  changed, writes `~/.config/mise/config.toml` from `tools:` (a tool listed
  twice gets both versions, the first the default), then `mise install` and
  `mise prune`, which drops versions no config uses.
- **repos:** clones listed repos that are missing into `~/work/<repo>`:
  GitHub ones once gh is logged in, Azure DevOps ones once the box's Azure
  DevOps key is added there (below); until then those are reported pending
  and the rest still clone. Repos dropped from the list are reported, never
  deleted.
- **git identity:** once `devbox finish` has run, re-applies the client's
  `git_name` and `git_email` when they changed.
- **update:** once `devbox finish` has run, `devbox update` as `daniel`
  (below).

With nothing changed, a sync installs and removes nothing.

### Docker

Every box runs Docker, for agents and dev work: `docker`, `docker buildx`
and `docker compose`, as `daniel` without sudo (the `docker` group applies
from the next login). In an unprivileged container it needs the container
features `nesting=1,keyctl=1`, which `devbox-create` sets.

Bootstrap picks the storage driver, written to `/etc/docker/daemon.json`;
`docker info` shows it as `Storage Driver:`:

- **`overlay2`** when the box's rootfs takes an overlay mount, which
  bootstrap tries first. The default `local-lvm` (LVM-thin, ext4) does, and
  so does ZFS 2.2 or later.
- **`fuse-overlayfs`** otherwise (older ZFS), installed then. It needs
  `/dev/fuse`, which `devbox-create` doesn't give the box: on the host, `pct
  set <vmid> --features nesting=1,keyctl=1,fuse=1`, restart the box and
  re-run `devbox bootstrap`. Proxmox warns that fuse in a container can
  deadlock with the freezer, which snapshot backups use.
- **`vfs`** with neither: Docker's own fallback, a full copy of every layer.
  Bootstrap says so.

A box made before Docker was added gets it from `devbox bootstrap` (as
root, in the box) once its features include `keyctl=1`: `pct set <vmid>
--features nesting=1,keyctl=1` on the host, then restart it.

Containers count against the box's own memory limit (`resources.memory_mb`,
plus swap), not the host's, and images fill its own disk. A `--light` box
runs small containers only, one or two light services or a test run, and
holds few images; anything heavier (databases, a compose stack, image
builds) wants a full-size box. `docker stats` and `docker system df` show
what they use.

### Keeping a box current: `devbox update`

```
devbox update [--no-pacman-upgrade]    # inside the box; sync runs it for you
```

Brings current what `devbox finish` and bootstrap installed. It refuses to
run before `finish` has (which leaves `~/.local/state/devbox/finished`; a
box finished before `update` existed needs `devbox finish` once more). Each
step reports what it changed, or `<step>: up to date`; a failing step is
reported and the rest still run, then `update` (and the sync) exits 1:

- **skills:** pulls each skill repo and re-runs its install (as `finish`
  does) when its head moved since the last install, recorded in the clone's
  `.git/devbox-installed`; a failed install is retried next time.
  `mattpocock-skills` is a plugin, updated by `plugin-versions`. Skills
  newly listed in the client file are installed.
- **metrics:** with `metrics` set, moves Telegraf to the latest release
  and rewrites its config and unit (see [Metrics](#metrics-telegraf-to-influxdb));
  without it, stops a Telegraf left from before.
- **remote-control:** writes `remote_control: false` and
  `remote_control_tickets: false` into the box policy
  (`~/.config/tk-daemon/policy.json`, those keys only), whatever the client
  file says: Remote Control is retired (2026-11-07), and grills, AI coworker
  sessions and ticket agents start without it. tk-hub is the way in.
- **ovis:** with `ovis` on (the default), installs
  [Ovis](https://github.com/devswha/ovis), the herdr web client, as the
  `devswha.ovis` herdr plugin (updated like the other herdr plugins) after
  linking Bun's mise shim to `/usr/local/bin/bun` (Ovis's install looks for Bun
  on the PATH herdr started with, which can predate Bun), writes its
  config (`HOST=127.0.0.1`, `PORT=7317`, `OVIS_TELEMETRY=0`,
  `OVIS_AUTO_UPDATE=0`, `OVIS_TAILSCALE_OWNER` from `ovis_owner` and
  `OVIS_TOKEN` read with op from `ovis_token_ref` when the client file sets
  them; any other line is kept) and publishes it on
  the tailnet with `tailscale serve --bg --https=443`. tk-hub's agent pages open
  a pane in it by deep link (`?machine=&ws=&pane=&view=terminal`). Its relay
  stays off. With `ovis: false`, the plugin is uninstalled and the serve
  dropped.
- **skills-catalog:** with `skills_catalog: true`, pulls
  DanielUlisses/skills-catalog into `~/.claude/skill-repos` and runs its
  `bin/catalog-sync --client <client> --dest /opt/skills`: the skills
  approved for this client, each at its pinned commit, plus
  `/opt/skills/index.json`, which the tk daemon reports to tk-hub. Nothing in
  `/opt/skills` is on by itself; a board's policy `skills` links some into a
  ticket's worktree. Without it, removes a `/opt/skills` left from before.
- **plugins:** installs the plugins newly listed under `plugins:` in the
  client file (adding the marketplace first unless it is configured); a
  failing plugin doesn't stop the others. Removed entries stay installed.
- **plugin-versions:** `claude plugin marketplace update`, then `claude plugin
  update` for every user-scope plugin.
- **herdr:** reinstalls each herdr plugin whose GitHub default branch moved
  past the installed commit (herdr has no plugin update; its config is
  kept), and installs missing ones. A plugin linked from a local checkout
  is left alone.
- **pacman:** `pacman -Syu` (Arch upgrades the whole system together, base
  packages included); `--no-pacman-upgrade` skips it.
- **mise:** `mise upgrade` of the tools asked for as `latest` (herdr, shellcheck
  and 1password, plus any client `<tool>@latest`), then `mise prune`.
- **claude:** `claude update`.
- **claude-desktop:** with `claude_desktop: true`, installs or upgrades it and
  starts its unit (see [Claude Desktop on a box](#claude-desktop-on-a-box)); a
  running app is never upgraded, the step says how. Without it, removes what it
  installed.
- **agy:** installs it when missing, else `agy update`.
- **cursor-agent:** installs it when missing, else `cursor-agent update`;
  only on a `loop: old` box (only the old loop's `tk.sh pr` uses it).
- **az:** with Azure DevOps repos, `az extension update --name
  azure-devops` (added when missing); `az` itself comes with pacman.
- **tmux:** stows the `tmux` dotfiles package (the keys below), so a box
  finished before it gets them; a hand-made file in the way is moved to
  `<file>.bak`.
- **configs:** gh's `config.yml` and the nvim config gain files new in this
  repo; files already on the box, edited or not, are left alone. A
  `bin/devbox-sync` doesn't pull the box's checkout, so new files reach it
  once pushed and pulled by a `devbox sync` inside the box.
- **nvim:** `nvim --headless "+Lazy! restore" +qa`, so the plugins match the
  box's `lazy-lock.json` (the repo's, unless edited on the box).

### Unattended OS upgrades: `devbox upgrade`

`devbox update` upgrades pacman only when someone runs it, and a runner or
hub box never runs the pacman step. So every box, whatever its role, also
gets `devbox-upgrade.timer`, written and enabled by `devbox sync`: daily at
03:30 (up to 30 minutes later, run at the next boot if the box was off),
starting `devbox upgrade` as root. It is not configurable.

```
devbox upgrade     # also fine by hand; sudo is added when needed
systemctl list-timers devbox-upgrade.timer   # next and last run
journalctl -u devbox-upgrade                 # what it did
```

It runs `pacman -Syu --noconfirm`, then restarts `tailscaled` and `docker`
if the binary they run was replaced (the kernel marks it ` (deleted)` in
`/proc/<pid>/exe`). A package upgrade alone leaves the old daemon running,
so without the restart a Tailscale fix wouldn't be live. On a runner box
Docker is left alone while a job runs, as restarting it kills the job; the
binary stays marked, so the next daily run restarts it. A restart of
`tailscaled` briefly drops open Tailscale SSH sessions. Without systemd
(a plain chroot) there is no timer.

On a runner box it first does what `devbox update` does there: installs the
latest `actions/runner` (see [The dispatcher](#the-dispatcher)). If that
fails, the OS upgrade still runs, but the unit ends as failed, which `devbox
doctor` reports.

### `/tmp`, maintenance and health: `devbox maintenance`, `devbox doctor`

Arch mounts `/tmp` as a tmpfs, whose files stay in the box's memory and swap
where no OOM kill can free them. Agents keep Terraform providers in their
scratchpads there, and 10 GB of them once locked a box up. So a box with
`resources.tmp_disk` (15 GB by default; runner and hub boxes have none) gets
`/tmp` on its own thin volume: page cache the kernel can drop, and a limit that
stops at `/tmp` rather than filling the root disk. `devbox-create` adds the
volume and `devbox sync` masks `tmp.mount`. An existing box needs a restart for
it, so that's a separate step:

```
bin/devbox-tmp-disk --restart <client>
```

Every box also gets `devbox-maintenance.timer`, written and enabled by `devbox
sync`: every night at 04:30 (up to 30 minutes later, run at the next boot if the
box was off), at idle priority. It is not configurable.

```
devbox maintenance --dry-run   # what it would delete; deletes nothing
cat /var/lib/devbox/maintenance-report.txt   # the last run
```

It deletes:

- Claude scratchpads with no write for 3 days, unless a process has a file open
  or its cwd there, or runs in that scratchpad's project. One in the newer
  `/tmp/claude-<uid>/s/` names no project, so it also stays while a `claude`
  that was already running at its last write is still up. With `/tmp` 80% full
  or more, 1 day without a write is enough.
- Docker images no container uses (a stopped one counts as using it) and build
  cache, created over 7 days ago. That's when the image was built, not when it
  was pulled, so an old image pulled today goes at the next run if nothing uses
  it. Images come back with a pull; one built locally needs its build again.
- With `agent_user`, the agent user's rootless Podman images by the same rule:
  they live in its home, where the box's Docker prune never looks.
- Packages in the pacman cache whose version isn't installed: every version the
  daily upgrade replaced, and packages since removed (`pacman -Sc`). Each
  installed version stays.
- Old Claude Code and cursor-agent versions (each update adds a binary of
  about 200M and keeps the rest), the box user's and the agent user's: all but
  the newest two, never the one `~/.local/bin` links to.
- On a runner box, anonymous Docker volumes no container uses, whatever their
  age: job containers leave them behind, up to a GB a job from a service like
  Postgres. Named volumes stay.

It only reports, for a person to act on: disk use, what is left of the pacman
cache, the journal, tool caches and Go module caches (the agent user's too), Podman storage,
`~/rescue`, and worktrees that are clean, with no stash and every commit
pushed. Pushed doesn't mean finished, so it never removes a worktree.

`devbox sync` also caps the systemd journal at 500M
(`/etc/systemd/journald.conf.d/devbox.conf`); journald's own cap is 10% of the
disk, up to 4G.

systemd's own `systemd-tmpfiles-clean` still removes anything in `/tmp` untouched
for 10 days.

`devbox-doctor.timer` runs an hour later, on what the cleanup left, the same
way. It changes nothing but its report, and it is also fine by hand:

```
devbox doctor                             # exits 1 on a failure
cat /var/lib/devbox/doctor-report.txt     # the last run
systemctl status devbox-doctor            # failed when the last run found a failure
```

It checks the root disk and `/tmp` (warns at 80% full, fails at 90%), that `/tmp`
isn't a tmpfs on a box with `resources.tmp_disk`, memory and swap, OOM kills
since boot, Tailscale, Docker, failed services, the upgrade, maintenance and
doctor timers, Terraform processes left running for over a day, and the gh login.
`bin/devbox-host doctor` is a different check: this machine's ssh entries for
the boxes.

A box with `tk_hub` tells the hub after every run, with the tk daemon's token,
and the hub's own box tells it directly with `hub-server doctor report`, which
needs no token and works with the web service down. A failure opens an urgent
inbox item, which also notifies; warnings alone open a normal one; a clean run
resolves it. A hub that couldn't be told marks the unit failed, and the next run
tries again. A runner box has no token, so its report stays on the box.

### Metrics: Telegraf to InfluxDB

A devbox whose client file sets `metrics` (`url`, `org`, `bucket`,
`token_ref`; see `clients/_template.yaml`) runs Telegraf, installed by
`devbox finish` and kept current by `update`:

- the latest `influxdata/telegraf` release, its `linux_amd64` tarball
  (from `dl.influxdata.com`) checked against the sha256 its release notes
  list, unpacked under
  `~/.local/share/devbox/telegraf/<version>`;
- `~/.config/devbox-telegraf/telegraf.conf`: CPU, memory, swap, load,
  processes, `/` disk, disk I/O, network and Docker totals every 30 s, with
  the box's hostname as the `host` tag, written to the InfluxDB 2 write API
  (InfluxDB 3 takes the same);
- a line-protocol listener on `udp://127.0.0.1:8094`, where the tk daemon
  sends its events (agents running, phase and RPC durations, failures,
  usage %), so the box holds one InfluxDB credential, Telegraf's;
- the box user's `devbox-telegraf.service` (linger on), which reads the
  token with `op read <token_ref>` at start into Telegraf's environment
  only; it is never written to disk.

```
systemctl --user status devbox-telegraf
journalctl --user -u devbox-telegraf
```

The token needs write access to the bucket and nothing else. Boxes reach a
LAN InfluxDB directly; one on the tailnet needs a grant from `tag:devbox`
to its port (see [Tailscale ACL](#tailscale-acl)). Removing `metrics`
stops and disables the unit at the next `update`.

### Logging in and finishing

A new box needs a person once. Get a shell in it (`pct enter <vmid>` on the
host, or as `daniel` once it's on the tailnet), then:

```
devbox login     # interactive; run as daniel (root hands it over)
devbox finish
```

`devbox login` skips what's already done, so re-running it only asks for
what's missing:

- **tailscale:** `sudo tailscale up --ssh --advertise-tags=tag:devbox`;
  open the URL it prints.
- **gh:** `gh auth login` in the browser, with the extra `admin:public_key`
  and `admin:ssh_signing_key` scopes `finish` and `logout` need for the box's
  key (`gh auth refresh` adds them when gh is already logged in).
- **1Password:** paste the client's service-account token (hidden input;
  `op whoami` checks it). Stored in `~/.config/op/service-account-token`,
  mode 600, and exported as `OP_SERVICE_ACCOUNT_TOKEN` by `.bashrc`.
- **Claude:** `claude auth login`, telling you which account the client
  file's `claude_account` names; when already logged in it prints the
  logged-in account to compare.
- **agy** (Google Antigravity) and **cursor-agent** (Cursor): each CLI's own
  login, no API key; both print a URL to open on another machine. `agy`
  asks you to paste a code back, then exit it. Check with `cursor-agent
  status` and `agy models` (it asks you to sign in when logged out).
  A `loop: short` or `none` box skips cursor-agent.
- **az**, with Azure DevOps repos only: `az login --use-device-code
  --allow-no-subscriptions` (open the URL, enter the code). When the login
  reaches several tenants it lists them and asks which one holds the Azure
  DevOps orgs, making it the default. Then `az extension add --name
  azure-devops`. `az` comes from `devbox sync`; on a box synced before it
  had Azure DevOps repos, sync first.

`devbox finish` then, again skipping what's done:

- generates `~/.ssh/id_ed25519`, unique to the box, and adds it to GitHub
  for authentication and for signing, titled with the box's hostname
  (`dev-<client>` by default);
- writes git's identity and SSH commit and tag signing into
  `~/.gitconfig.local`, with `~/.config/git/allowed_signers` (kept in step
  with the email) so `git log --show-signature` verifies locally. The
  identity is the client's `git_name` and `git_email`, overriding what is
  there; left empty, what is there is kept, or your GitHub name and
  `<id>+<login>@users.noreply.github.com` are set. GitHub shows a signed
  commit as Verified only when its email is a verified address on the
  GitHub account; Azure DevOps doesn't check signatures;
- installs `agy` (Google Antigravity) and `cursor-agent` (Cursor) for the
  box user from their vendors' installers, into `~/.local/bin`; check with
  `command -v agy` and `cursor-agent --version` (devbox boxes only, not runners;
  cursor-agent only on a `loop: old` box);
- with Azure DevOps repos (`git@ssh.dev.azure.com:v3/<org>/<project>/<repo>`
  in `repos:`), makes a second key, `~/.ssh/id_rsa_ado` (Azure DevOps only
  takes RSA keys), which ssh uses for `ssh.dev.azure.com` alone, and pins
  that host's key in `~/.ssh/known_hosts` (the RSA key whose fingerprint
  Microsoft documents, `SHA256:ohD8VZEXGWo6Ez8GSEJQ9WpafgLFsOfLOtGGQCQo6Og`;
  never trusted on first use). It does not register the key: until you add
  it in Azure DevOps (User settings -> SSH public keys -> + New Key, titled
  with the box's hostname), `finish` and `sync` print the key and the
  settings page of each org, and report those repos pending;
- installs the `skills:` list: `mattpocock-skills` is the
  `mattpocock-skills@claude-plugins-official` plugin, the install upstream
  recommends for Claude Code (adding the `claude-plugins-official`
  marketplace unless it is configured). A box that had it from `npx skills`
  (a stamp in `~/.local/state/devbox/skills/`) has those copies removed from
  `~/.claude/skills/` once, and the skill repo links they had replaced
  (`tdd`) restored; every other entry is a
  GitHub repo (`<owner>/<repo>`, or a bare name under `DanielUlisses`) cloned
  with gh into `~/.claude/skill-repos/` and installed by its layout: its
  `install.sh`, a plugin marketplace (`.claude-plugin/marketplace.json`), or
  a `SKILL.md` at its root linked into `~/.claude/skills/` (`-skill` dropped
  from the name);
- installs the `plugins:` list, after the skills: each entry's `marketplace`
  (a GitHub `<owner>/<repo>`) is added with `claude plugin marketplace add`
  unless already configured, then its `plugin` (`<name>@<marketplace-name>`)
  is installed with `claude plugin install` unless already installed. A plugin
  that needs a command confirmation (the CLI's `-y`) is not installed by
  devbox: install it by hand. Runner boxes have none;
- installs the herdr plugins: [reviewr](https://github.com/persiyanov/herdr-reviewr)
  (`herdr plugin install persiyanov/herdr-reviewr`), a pane to review the
  agent's diff and send line comments back to it;
- clones `repos:` into `~/work`, as a sync does. Once the Azure DevOps key
  is added, `devbox sync` (or `finish` again) clones the pending ones.

`devbox logout` undoes the outward-facing part: deletes the GitHub keys that
match the box's public key or carry its title, `az logout` when az is
logged in, and `tailscale logout`. The Azure DevOps key has to be removed by
hand: it prints the key's title and fingerprint to delete under User settings -> SSH public keys. `bin/devbox-destroy` runs
it for you.

### Boxes on ithaca-dev: `loop: none`

A box that [ithaca-dev](https://github.com/UlissesTech/ithaca-dev) runs serves
its repos to Claude projects through Remote Control and needs none of the
ticket setup. `loop: none` in its client file makes every `devbox sync` and
`devbox update` leave out ticket-skill, Herdr and its plugins, Ovis,
cursor-agent, devbox-run, tk-slim, the skills catalog and the agent user, and
`devbox-config` refuses `tk_hub`, `bridges` or any of those turned on beside
it. Sync takes away what it added itself (devbox-run's link and unit, herdr as
a mise tool, the agent user's wrapper and sudo rule) and writes
`~/.claude/CLAUDE.md` without them. Boards, sessions, ticket-skill's files and
the agent user's home are removed by hand when the box moves. Neither sync nor
update touches ithaca-dev's own servers or `~/.config/ithaca-dev`.

## Working in a box

Once a box is finished, everything happens in herdr on the box, reached from
your machine over the tailnet.

### Remote herdr

```
herdr --remote daniel@dev-<client>
```

attaches your local herdr client to the box's herdr server over SSH (Tailscale
SSH, so no key to manage). The session persists on the box: detach, close the laptop, and the next `herdr
--remote` picks up the same workspaces and panes. `--session <name>` picks a
named session; `--remote-keybindings server` uses the box's keybindings
instead of yours.

### Claude in worktrees

Each ticket gets its own git worktree under `~/work`, next to the clone, and
its own herdr pane or tab with Claude running in it, so tickets don't share a
checkout:

```
cd ~/work/<repo>
git worktree add ../<repo>--<ticket> -b <ticket>
cd ../<repo>--<ticket> && claude
```

The ticket framework comes with the skills `devbox finish` installs (the
`skills:` list): Claude implements the ticket in the
worktree, reviews it, and leaves the change unstaged for you to review,
commit and push. `herdr worktree create` makes the worktree and opens it as
a herdr workspace in one step.

### Ticket agents as their own user

With `agent_user: true` (the default on a devbox), ticket agents run as
`<user>-agent` (`daniel-agent`) instead of as you, so an agent that is
talked into something has none of your credentials: no sudo, no `docker`
group, no 1Password token, no gh, az, SSH keys or Ovis config. `devbox
sync` sets up:

| What | Where |
| --- | --- |
| the agent user and the `tkwork` group (you and it) | `useradd`, home mode 700 |
| the wrapper, root-owned: a clean environment, then `claude` (or a command) as the agent, only in a ticket worktree | `/usr/local/libexec/tk-agent-claude`, `tk-agent-run` (`bin/devbox-agent-exec`) |
| the rule letting you run only those two as the agent | `/etc/sudoers.d/tk-agent` |
| a `claude` shim, first on your PATH only inside a `tkwork` worktree (the prompt hook in `.bashrc`), so Herdr's `claude` in an agent's pane runs as the agent | `/usr/local/libexec/tk-agent-bin/claude` (`bin/devbox-agent-shim`) |
| who is who, for the wrapper and ticket-skill | `/etc/tk-agent.conf` |
| the files an agent writes outside its worktree (report, phase, questions), made one by one by ticket-skill's launcher | `/var/lib/tk-agent/<user>/` |
| `agent_user` in the box policy, which ticket-skill's launcher and the tk daemon read | `~/.config/tk-daemon/policy.json` |
| ACLs: the agent may pass through your home to `~/work`, nothing else; you may read its `~/.claude` and `~/.claude-switch` (the daemon reads its transcripts) | `setfacl` |
| its own Claude Code, your mise tools (installed again in its home), git that trusts your repos | the agent's home |
| rootless Podman on a Docker-compatible socket (the agent's `docker` and `docker compose` talk to it), never the `docker` group | `podman`, the agent's `podman.socket` with lingering, `DOCKER_HOST` set by the wrapper |
| a root service that opens the ACL mask of each file Claude Code writes in the agent's config roots (it writes transcripts mode 600, which hides them from your ACL entry) | `tk-agent-acl.service` (`bin/devbox-agent-acl`, inotify) |

ticket-skill's launcher makes each ticket's worktree group `tkwork`, its
files group-writable and its git metadata not: the agent edits files and runs
`git status`/`diff` (with `GIT_OPTIONAL_LOCKS=0`), but cannot write
`.git/config`, hooks or the index, so nothing it writes there runs as you.
If it replaces the worktree's `.git` file, your git refuses the worktree
("dubious ownership"): never set `safe.directory` for `~/work` paths.

**Signing the agent in.** The agent has its own config root per claude-acc
account (`~/.claude` for the default, `~/.claude-switch/accounts/<name>`),
never yours: yours holds settings and hooks your own sessions load. It signs
in to the same Claude account as you, with a long-lived token of its own:

```
claude setup-token            # as you, signed in to that account; prints the token
devbox agent-login [<name>]   # paste it (default: default); saved in the agent's
                              # home as ~/.config/tk-agent/oauth-token-<name>, mode 600
```

One token serves every box signed in to that account, so keep it in
1Password and name it in the client file as `agent_token_ref:
op://<vault>/<item>/<field>`: each sync reads it with the box's service account
and saves it for the agent's default account when it changed (a client on
another Claude account names its own item). `devbox agent-login` is for a box
without one.

The wrapper passes it as `CLAUDE_CODE_OAUTH_TOKEN` and refuses to start
without one; `devbox doctor` lists the accounts that have one. Not your
`.credentials.json`: Claude Code replaces that file on a refresh and the
refresh token is single use, so a file shared with the agent signed one of
you out (the by-hand trial, 2026-11-10). A sync takes back what an earlier one
shared: the agent's ACL on your credentials files and its links to them.

**Terraform Cloud.** Off by default. A client whose repos use private
registry modules (`app.terraform.io/<org>/...`) can give the agent a token
for them, so `terraform init` and `validate` work in a ticket: a team token
whose team only reads the registry, never a user or org token. Keep it in
1Password and name it as `agent_tfc_token_ref: op://<vault>/<item>/<field>`;
sync saves it as `~/.config/tk-agent/tfc-token` (mode 600) and the wrapper
passes it as `TF_TOKEN_app_terraform_io`. `devbox doctor` says when one is
saved.

**MCP servers.** A client file's `mcp_servers` lists the MCP servers its
box's sessions may use (Home Assistant's add-on, a docs server), each with a
name, a transport and a URL: `url`, or `url_ref` when the URL itself holds a
secret, plus an optional `token_ref` for a bearer token (see
`clients/_template.yaml`). Sync reads the references with op and writes one
Claude `--mcp-config` file per server, mode 600: yours in
`~/.config/devbox/mcp/<name>.json`, the agent's in its own
`~/.config/tk-agent/mcp/<name>.json` (not for an entry with `agent: false`).
Writing them turns nothing on: ticket-skill loads the ones a project's
policy `mcp` names, in its coordinator (with `--mcp-config`, next to its
`--strict-mcp-config`) and in its ticket threads (`TICKET_MCP=<names>`, which
the wrapper turns into `--mcp-config` for the agent's copies). A server not
on the box is skipped with a note. Nothing pre-approves its tools: a thread
in bypass-permissions mode may call them, so turn on for a project only the
servers its tickets should touch. The network is the box's own: a LAN
server must be reachable from the box (dev-daniel reaches Home Assistant on
its LAN address).

**Bridges.** A client file's `bridges` lists the bridge repos of boards
another machine runs: a client's machine tk-hub can't reach works its
tickets with its own coordinator and pushes only the ticket files to a
private repo (ticket-skill's `docs/agents/bridge.md`). Each entry is
`{repo: <owner>/<repo>, as: <folder>}` (`as` defaults to the repo's name);
sync clones it into `~/work/<as>` and one user timer,
`devbox-bridge-pull.timer`, pulls them all every minute, fast-forward only.
The box never writes there: ticket-skill reads such a board (its
`.scratch/<board>/offline` file names the machine that runs it) as its
ticket files say and refuses to act on it, and tk-hub shows it the same way.
Removing the entry stops the timer and leaves the clone.

The wrapper also answers, in the agent's config root, what a new one would
ask before Herdr's prompt gets through: onboarding, the bypass-permissions
warning (`skipDangerousModePermissionPrompt`) and the worktree's folder trust.

**Herdr and the pane's tty.** Herdr finds an agent among the pane's
foreground process group, so sudo runs the wrapper without a pty of its own
(`!use_pty`, for `tk-agent-claude` only) and claude shares the pane's tty.
A process on a tty could then push keystrokes into your shell with TIOCSTI,
so the wrapper refuses to start unless the kernel forbids it:
`dev.tty.legacy_tiocsti = 0`. The setting is the host's, not the
container's: on Proxmox, set it on pve (`/etc/sysctl.d/90-tiocsti.conf`,
then `sysctl --system`). `devbox doctor` says when it isn't.

**Containers in an unprivileged LXC.** Rootless Podman gives the agent
65536 subordinate ids (`AGENT_SUBIDS`, 65536-131071), and the container has
only the ids the host maps for it: Proxmox maps 65536 by default. Widen the
map to 131072 on pve, then restart the container (`<id>` is its CT id):

```
# /etc/subuid and /etc/subgid on pve: root:100000:65536 becomes
root:100000:131072
# /etc/pve/lxc/<id>.conf, two lines each:
lxc.idmap: u 0 100000 131072
lxc.idmap: g 0 100000 131072
pct reboot <id>
```

The container's own files keep their ids (the map starts at the same
place). Sync says when the range isn't mapped and leaves containers out.

Sync also installs `crun` and makes it the agent's runtime
(`~/.config/containers/containers.conf`: `[engine] runtime = "crun"`). The
docker CLI sends a pids limit of 0 ("none") on every run, Podman before 6.2
passes it on, and runc 1.4 and later write it as `pids.max=1`, so a container
could start but never fork (Podman issue 29826). crun reads 0 as no limit, as
Docker does; the agent's user slice (`TasksMax`) still caps its containers.
`devbox doctor` fails when the runtime isn't crun.

**Rollout.** On by default since 2026-11-10, after the by-hand trial passed
on dev-daniel. Let the first sync with it on reach a box with no ticket
running: the transcripts of running agents stay in your home, so their resume
starts from the full brief. Then reboot the box, so tk-daemon and Herdr
have the `tkwork` group: they run under your systemd user manager, which
lingers, so restarting Herdr or logging in again isn't enough (a hub launch
fails at `chgrp`, and `devbox doctor` says so). With `agent_token_ref` set the sync saved the
agent's token; otherwise run `claude setup-token` and `devbox agent-login`
once per account. Until there is one the wrapper refuses to start an
agent and `devbox doctor` says why. A box whose agents need `az` sets
`agent_user: false`: they lose it until per-project read-only MCPs exist.
Off again: the wrapper, shim, sudoers rule and `/etc/tk-agent.conf` go; the
user, its home and its tokens stay.

### Azure DevOps pull requests

In a clone (or worktree) of an Azure DevOps repo, after `devbox login`:

```
az repos pr create --draft --title "<title>" --description "<text>"
```

needs no other flags and asks nothing: the azure-devops extension reads the
org, project and repo from the clone's `origin`
(`git@ssh.dev.azure.com:v3/<org>/<project>/<repo>`), takes the current
branch as the source and the repo's default branch as the target. Push the
branch first. Outside a clone, name them:
`az repos pr create --org https://dev.azure.com/<org> --project <project>
--repository <repo> --source-branch <branch>`.

### Ovis: a box's agents in the browser

`https://<box>` (the box's MagicDNS name) serves Ovis to your own Tailscale
login: chat and live terminal for every herdr pane. A box joins the tailnet
tagged, so it has no login of its own: set `ovis_owner` to your login in the
client file, or every device asks for a pairing code, yours included. A
tagged device of yours sends no login at all, so `ovis_owner` can't help it:
set `ovis_token_ref` to one shared token in 1Password instead, and each
browser enters it once per box (a year's sign-in). tk-hub links each agent's
pane there (Terminal on its pages). Remote Control is retired, and `devbox rc`
with it: reach a session through tk-hub or Ovis.

### Claude Desktop on a box

For a client that allows no Remote Control: with `claude_desktop: true` the box
runs Claude Desktop itself, and your machine shows only the app's windows.

```
bin/devbox-desktop <client>    # on your machine; needs xpra (pacman -S xpra)
```

- **It keeps working without you.** The app runs on the box, in an xpra session
  the box user's `devbox-claude-desktop.service` starts at boot. Ctrl-C, a closed
  laptop or a lost connection only disconnects the view. Closing the app's window
  hides it; run the command again to get it back. Quitting the app (its menu) or
  restarting the unit does end its local sessions.
- **The package** is Anthropic's own .deb, unpatched, repackaged for pacman
  (`packages/claude-desktop`). Anthropic supports Debian and Ubuntu only, so on
  Arch this is best effort. Each `devbox update` looks for a newer one in
  Anthropic's apt repository, checking the index's signature against the key in
  this repo. It never upgrades a running app:
  `systemctl --user stop devbox-claude-desktop && devbox update` does.
- **Remote Control is off** for the whole box, by a managed setting
  (`/etc/claude-code/managed-settings.d/50-devbox-claude-desktop.json`). The app's
  own switch **Let cloud sessions use this computer** (Settings, Claude Code) has
  no such setting: it is off until someone turns it on, so leave it off.
- **Signing in** happens in the box's Chromium, which opens in a window of its
  own beside the app. Links open there too, never in your machine's browser: that
  would hand the sign-in to your machine's own Claude app.
- **Nothing listens on the network.** xpra has only Unix sockets that the box
  user alone can open; the view goes through ssh, so the [Tailscale
  ACL](#tailscale-acl) needs no change. The clipboard is shared both ways while
  you are connected; files, sound, webcam, printers and your ssh agent are not.
- **Cowork** doesn't work there: it needs KVM, which the container doesn't have.

### Tailscale ACL

Boxes join the tailnet as `tag:devbox`. They hold client credentials, so only
your own devices reach them, and they reach nothing: no box-to-box traffic
and no way back to your machines. In the tailnet policy file (admin console,
Access controls), with `<you>` your own login:

```jsonc
{
  "tagOwners": {
    // devbox login advertises this tag; only you may apply it.
    "tag:devbox": ["<you>"]
  },
  "grants": [
    // Your own devices reach the boxes. Nothing grants tag:devbox as a
    // source, so boxes reach neither each other nor anything else.
    { "src": ["<you>"], "dst": ["tag:devbox"], "ip": ["*"] }
  ],
  "ssh": [
    // Tailscale SSH into a box (herdr --remote), as daniel, from your devices.
    {
      "action": "accept",
      "src":    ["<you>"],
      "dst":    ["tag:devbox"],
      "users":  ["daniel"]
    }
  ]
}
```

Merge these into your existing policy, and remove the default allow-all
rule (`"src": ["*"], "dst": ["*:*"]`) or any other rule whose `src` matches
`tag:devbox`, or boxes can reach everything again. The one exception is the
tk-hub: with a [hub box](#hub-box), one grant lets boxes reach its HTTPS port
and nothing else. Check from a box that
`nc -zv dev-<other-client> 22` fails.

## Runner boxes

A client file with `role: runner` describes a runner box: an LXC like any
devbox, made, synced and destroyed by the same scripts, that runs GitHub
Actions jobs for an org on a shared host, one ephemeral runner per job (see
[The dispatcher](#the-dispatcher)). It carries none of a
devbox's developer tooling or credentials. Its client file usually sets
`hostname` itself, to drop the `dev-` prefix, and `host` to the shared host;
`claude_account` isn't needed; `runners` is:

```yaml
role: runner
hostname: homelab-runner
runners:
  org: UlissesTech      # the org whose jobs it runs
  labels: [homelab]     # jobs with runs-on: [self-hosted, homelab]
  max_jobs: 2           # jobs at once (default 2)
```

**Two boxes: PR jobs and deploys apart.** A job's sandbox is not a security
boundary (see [Job sandboxes](#job-sandboxes)), so a job that breaks out
holds whatever its box holds. The org therefore runs two runner boxes, and
what tells them apart is what each box has, not a rule inside one box:

| | PR box | Deploy box |
| --- | --- | --- |
| `labels` | `[homelab]` | `[homelab-deploy]` |
| Takes | any queued job asking for its label: pull requests, nightly and weekly runs, compat | only `trusted_workflows`, run by a `push`, `workflow_dispatch` or `schedule` on the branch the entry names, checked twice (see [The dispatcher](#the-dispatcher)) |
| 1Password | none (`op_token: false`); the GitHub App's id and key are stored on the box | the `homelab-ci` service account, as before; deploy jobs get the token |
| GitHub App | its own App (`homelab-ci-pr`), which can register runners and read Actions, nothing else | the `homelab-ci` App, from 1Password |
| Tailnet | `tailscale_tag: tag:ci`, which no grant or ssh rule names as a source | `tag:runner`, which the hub's deploy grant names |
| LAN | dropped by the Proxmox firewall on the host, outside the box: DNS and the internet only (see [The PR box's firewall](#the-pr-boxs-firewall)) | as any guest |
| Size | `max_jobs: 2`, `runner_resources` | `max_jobs: 1` |

```yaml
# devbox-clients/clients/homelab-ci.yaml: the PR box
role: runner
hostname: homelab-ci
runners:
  org: UlissesTech
  labels: [homelab]
  op_token: false
  tailscale_tag: tag:ci

# devbox-clients/clients/homelab-runner.yaml: the deploy box
role: runner
hostname: homelab-runner
runners:
  org: UlissesTech
  labels: [homelab-deploy]
  max_jobs: 1
  runner_group: <id of the deploy group, or leave out for Default>
  trusted_workflows:
    - UlissesTech/ticket-board/.github/workflows/deploy.yml@refs/heads/main
    - UlissesTech/ticket-board/.github/workflows/deploy.yml@refs/heads/next   # the second hub (ticket-board docs/hub-next.md)
    - UlissesTech/home-assistant/.github/workflows/<its deploy file>@refs/heads/main
```

A workflow that deploys asks for `runs-on: [self-hosted, homelab-deploy]`;
everything else keeps `[self-hosted, homelab]`. A pull request that asks for
`homelab-deploy` finds no runner that will run it: the deploy box's
dispatcher doesn't start one for it, and if it gets a runner started for a
real deploy, the job-started hook fails it before its first step.


- **What it skips.** `devbox bootstrap` installs only the base packages a
  runner needs (`git openssh curl sudo jq go-yq unzip less mise github-cli
  icu tailscale docker docker-buildx docker-compose`: what a job finds on
  `PATH`, and `icu` for the Actions runner), Docker, Tailscale and the
  1Password CLI: no Claude, skills, nvim, dotfiles, mise dev tools, repos
  or git identity. `op` is installed by root with mise into `/opt/mise` and
  linked as `/usr/local/bin/op`, outside any home, so the runner user can
  run it. `devbox finish` refuses on a runner box; `devbox sync` converges
  it, and `devbox update` bumps its pinned runner (see [The
  dispatcher](#the-dispatcher)). gh is there for jobs, but the box itself
  never logs it in, so a sync inside the box reuses the config it was last
  given; client-file changes reach it through `bin/devbox-sync <client>`
  from your machine.
- **The runner user.** `devbox sync` adds `ghrunner`, a system user that
  is not in `wheel` and has no login shell, and closes every home under
  `/home` to other users (mode 700). `daniel` stays the admin login, with
  sudo. `ghrunner` is in `docker`, so the dispatcher can start each job's
  sandbox. That group is root on the box in all but name, which is
  acceptable only here: a dedicated, unprivileged box that holds nothing
  but the runner's own token. Jobs get the `dockerd` in their sandbox, not
  the box's.
- **Logins.** `devbox login` asks only for Tailscale, joining as
  `runners.tailscale_tag` (**`tag:runner`** by default, never `tag:devbox`),
  and the runner's 1Password service-account token, checked with `op
  whoami`. No gh, Claude or az. With `op_token: false` it asks instead for
  the GitHub App's id and private key (pasted, ending with an empty line,
  checked with `openssl pkey`), stored as `/etc/ghrunner/github-app-id` and
  `/etc/ghrunner/github-app-key.pem` the same way as the token, and sync
  installs no `op`. The token goes in `/etc/ghrunner/op-service-account-token`: the directory is
  `root:ghrunner`, mode 750, so only root and `ghrunner` enter it and
  `ghrunner` can't add or swap files there; the file is `root:ghrunner`,
  mode 640, so root owns it and `ghrunner` (alone in its own group) can
  only read it. 640 rather than 600: a root-owned 600 file would shut
  `ghrunner` out. It is never in a home directory.
- **Resources.** `defaults.yaml`'s `runner_resources` replaces `resources`
  for a runner: CPU weight (`cpuunits`) 50 against the default 100, so the
  HA VM and other guests win under contention; 6 GB memory and no swap,
  so a box at its cap OOM-kills rather than paging itself (and, through the
  shared disk, every guest on the host) into a stall; 2 cores; a 16 GB disk, plus `docker_disk`, a 30 GB thin
  volume at `/var/lib/docker` holding the sandboxes and the image mirror, so
  a burst of jobs fills that and not the root disk. A runner's own
  `resources:` still overrides it key by key. `devbox-create --dry-run`
  shows all of them in the `pct create` line. A box made before
  `docker_disk` doesn't get the volume from sync: stop Docker and empty
  `/var/lib/docker`, shut the box down, then on the host `pct set <vmid>
  --mp0 local-lvm:30,mp=/var/lib/docker,mountoptions=discard` and start it.
  No `nosuid` or `nodev` on it, unlike `/tmp`'s: images need both.
- **Job limits.** The dispatcher gives each sandbox a memory cap, the box's
  memory less 512 MB split among `max_jobs` (2.8 GB each at 6 GB and two
  jobs), with no swap and a pids limit, so a job over it is OOM-killed alone.
  Every cycle, before it calls GitHub, it also kills a sandbox whose tasks
  were all stalled on memory more than 25% of the last minute (a job
  thrashing just under its cap) or that has run for 3 hours (a job whose
  cancel never reached its processes). The job fails, the runner exits and
  the box takes the next one.
- **No LAN listeners.** `devbox sync` masks `sshd` (Tailscale SSH serves the
  tailnet; `pct enter` on the host still works) and turns off
  systemd-resolved's LLMNR and mDNS listeners. It then reports anything
  still listening beyond loopback and the tailnet. The expected exceptions
  are tailscaled's WireGuard UDP port, which accepts only packets from
  tailnet peers, and the image mirror on the sandbox network's gateway.
- **No herdr machine.** You reach a runner as `daniel` over Tailscale SSH
  (`ssh <hostname>`; `bin/devbox-host` still writes its ssh config entries),
  not through herdr: `bin/devbox-host` saves no herdr machine for it and
  `sync` removes one saved before. See [devbox-host](#devbox-host).
- **No backup job.** On a shared host `lib/pve.sh` refuses host-level
  changes, so a runner box there gets no backup job, whatever `backup`
  says. That is fine: the box holds no state worth restoring. Its config
  is in `devbox-clients`, its token in 1Password, and a broken box is
  destroyed and created again.

In the tailnet policy, `tag:runner` (the deploy box) and `tag:ci` (the PR
box) each need their own `tagOwners` entry and the same kind of grant and
ssh rule as `tag:devbox`, from your devices to them (see [Tailscale
ACL](#tailscale-acl)). Nothing grants `tag:ci` as a source, so the PR box
reaches nothing on the tailnet; nothing grants `tag:runner` as a source but
the hub's Tailscale SSH, as its deploy user (see [Deploys from
ticket-board](#deploys-from-ticket-board)):

```jsonc
"tagOwners": { "tag:runner": ["<you>"], "tag:ci": ["<you>"] },
"grants": [ { "src": ["<you>"], "dst": ["tag:runner", "tag:ci"], "ip": ["*"] } ],
"ssh": [ { "action": "accept", "src": ["<you>"], "dst": ["tag:runner", "tag:ci"], "users": ["daniel"] } ]
```

### The dispatcher

Between jobs a runner box runs one small service,
`devbox-runner-dispatch.service`, as `ghrunner`. It only calls out to
GitHub's API; nothing connects in. `devbox sync` writes and enables it
(restart on failure after 30 s, started at boot), installs
`bin/devbox-runner-dispatch` as `/usr/local/libexec/devbox-runner-dispatch`,
and writes its settings, the config's `runners` block plus the hostname, to
`/etc/ghrunner/dispatcher.json`. The dispatcher re-reads those settings
every cycle, so a new `max_jobs` or `labels` applies from the next sync
without a restart. A new script or unit restarts it, which stops any job
running then, so sync a runner box when it is idle.

Every 20 seconds or so it:

1. signs a JWT as the GitHub App (its id and private key read with `op read`
   from the `homelab-ci` vault, or, with `op_token: false`, from
   `/etc/ghrunner/github-app-id` and `github-app-key.pem`) and swaps it for an
   installation token for `runners.org`, kept until five minutes before it
   expires;
2. lists the private, unarchived repos the App is installed on (public ones
   are skipped) and, in each, its latest 100 workflow runs in one call
   (only those: a queued run older than a repo's 100 latest is missed);
   for the runs queued or in progress, it lists their jobs and keeps the
   queued ones whose `runs-on` labels are all among the box's `labels` plus
   `self-hosted` (case-insensitively). On a deploy box (`trusted_workflows`
   set) it looks only at repos a listed workflow belongs to, and keeps a run
   only when its `event` is `push`, `workflow_dispatch` or `schedule` and
   `<repo>/<run's path>@refs/heads/<branch>` is in the list
   (case-insensitively): an entry names the one branch it may run from;
3. starts min(matching jobs − runners still waiting for one, `max_jobs` −
   runners running) runners. Each one gets a just-in-time config from
   `POST /orgs/{org}/actions/runners/generate-jitconfig` (the box's labels,
   a unique name `<hostname>-<time>-<random>`, the runner group
   `runners.runner_group`, 1 (Default) unless set) and
   runs in its own [sandbox](#job-sandboxes), in
   `/home/ghrunner/jobs/<name>/`: a copy of the runner with its `_work`
   folder, and an empty `HOME`. The runner takes one job and exits, the
   sandbox goes with it, and the dispatcher deregisters the runner (GitHub
   usually has already).

A runner GitHub reports as not busy (or no longer knows) 15 minutes after it
started (its job was cancelled) is stopped and deregistered; one whose
status check fails is logged and left running. On an API or 1Password error, or a runner failing
within a minute of starting, the dispatcher logs it and waits, doubling the
wait up to 5 minutes, instead of exiting; at start it removes sandboxes and
anonymous volumes and deregisters offline runners of its own
(`<hostname>-<time>-<6 hex digits>`) left by an earlier run.

**API budget.** An installation token gets 5,000 calls an hour, shared by
every runner box on the same org, since they all act as the same App
installation. A cycle
makes ⌈installed repos / 100⌉ + private repos + runs queued or in progress
+ running runners (a busy check each) + runners started + runners reaped
calls; with nothing queued that is about 1 + the private repos. After each
cycle the dispatcher reads `X-RateLimit-Remaining` and `X-RateLimit-Reset`:
when the calls left, at the last cycle's pace, would run out before the
reset, it stretches the wait so they last until then, and logs it. Its log is `journalctl -u devbox-runner-dispatch`.

To see what it would do, without registering anything:

```
sudo -u ghrunner /usr/local/libexec/devbox-runner-dispatch --dry-run
```

It prints the matching queued jobs (repo, run, job, name, labels) and how
many runners it would start.

**Before it can run anything** (by hand, once):

- a GitHub App owned by the org and installed on it, with the repository
  permission **Actions: read** and the organization permission
  **Self-hosted runners: read and write**;
- its app id and private key (PEM) in the 1Password vault `homelab-ci`: the id
  in the item's `username` field, the key as a file attached to it named
  `private-key.pem` (a single-line field would drop the key's newlines), so
  `op://homelab-ci/github-app/username` and
  `op://homelab-ci/github-app/private-key.pem`, readable by the box's service
  account (`devbox login` stores its token). The item and field names are
  this repo's choice (an assumption, not a GitHub or 1Password name);
  `DISPATCH_APP_ID_REF` and `DISPATCH_APP_KEY_REF`, set in a `systemctl
  edit devbox-runner-dispatch` drop-in, override them;
- the org's **Default** runner group (id 1), which runners join, left
  closed to public repositories (GitHub's default).

The PR box (`op_token: false`) needs **a second App**, `homelab-ci-pr`, with
the same two permissions plus **Metadata: read**, installed on the org. Its
id and key never go in 1Password: `devbox login` on that box asks for them.
Two Apps, so the key the PR box holds is not the one the deploy box uses:
revoking one leaves the other working.

**The deploy runner group.** If the org's plan lets you add runner groups
(Settings, Actions, Runner groups, New runner group), make one named
`deploy`, limited to the repositories that deploy (ticket-board and
home-assistant), and set its id as the deploy box's `runner_group` (`gh api
orgs/<org>/actions/runner-groups` lists the ids). Where the plan also offers
"Selected workflows" on the group, list the same workflows as
`trusted_workflows`. Neither is required: the dispatcher's filter and the
job-started hook hold the line without them, and the group only narrows
which repos can queue a job onto those runners at all.

**What's left.** Both Apps can register runners in the org. A stolen PR-box
key could register a rogue runner labelled `homelab-deploy` and take a
queued deploy job. That job carries no secret (deploy jobs read nothing
from the PR box) and the rogue runner has no tailnet identity, so the harm
is a deploy that doesn't happen: the next push to `main`, or a rerun,
deploys. Revoke the key in the App's settings and run `devbox login` on the
PR box with a new one.

**The pinned runner.** `bin/devbox` pins an `actions/runner` release
(`RUNNER_VERSION` and the sha256 of its linux-x64 tarball). Sync installs
the box's own pin in `/var/lib/devbox/runner-version` when that is newer,
else the script's: it downloads the tarball, checks its sha256, unpacks it
into `/opt/actions-runner/<version>` and links
`/opt/actions-runner/current`, from which each job copies. GitHub stops
giving jobs to runners that fall too far behind, and these can't update
themselves (each lasts one job), so the daily `devbox upgrade` runs `devbox
update`, which on a runner box (by hand, as `daniel` or root) reads the
latest release from `GET /repos/actions/runner/releases/latest`, pins its
version and the `digest` GitHub publishes for the tarball in
`/var/lib/devbox/runner-version`, and installs it; jobs started after that
use it. Bumping `RUNNER_VERSION` in the repo brings every box at least that
far on its next sync.

**The job contract.** A workflow gets the PR box with:

```yaml
runs-on: [self-hosted, homelab]
```

and the deploy box, from a trusted workflow only, with `[self-hosted,
homelab-deploy]`. Either can count on:

- `git`, `ssh`, `curl`, `jq`, `gh` and `docker` on `PATH`
  (`/usr/local/bin:/usr/bin`), and `op` on the deploy box; nothing else is
  promised;
- on the deploy box only, `OP_SERVICE_ACCOUNT_TOKEN` set to the box's
  service-account token, so `op read op://...` works; on the PR box no
  token at all, and no route to the LAN or the tailnet's grants. The job's
  environment holds nothing else of the box's;
- an empty `HOME` of its own, and a work directory that is deleted, with
  the `HOME`, when the job ends: nothing carries over between jobs;
- a [sandbox](#job-sandboxes) of its own, with its own `docker`: up to
  `max_jobs` jobs run at once without sharing ports, `/tmp` or containers.
  What a job does outside the box, like a deploy, isn't serialized: a
  workflow that must not overlap itself sets its own `concurrency:`.

**Safety rules.** A self-hosted runner runs whatever the workflow says, as
a user that can drive Docker, and a job that leaves its sandbox has the
box. So the boxes are split by what a job may reach:

- **The PR box** (`homelab`) takes untrusted code: pull requests from
  branches of the org's private repos. It holds only its own App key, which
  can register runners and read Actions, and nothing else worth taking: no
  1Password, no tailnet grant, no LAN. Never use a self-hosted label in a
  public repo, where a fork's pull request would run on it, and keep
  `pull_request_target` off it.
- **The deploy box** (`homelab-deploy`) holds the `homelab-ci` service
  account (and with it the `homelab-ci` App's key) and the tailnet
  identity that may deploy. It runs only `trusted_workflows`, and only for
  a push, `workflow_dispatch` or `schedule` on the branch its entry names (GitHub
  runs a schedule only from the default branch's copy of the workflow, so the
  branch check still holds): the dispatcher starts
  a runner only for such a run, and `bin/devbox-runner-hook`, installed as
  `/usr/local/libexec/devbox-runner-hook.sh` (the runner takes a hook only
  with a `.sh`, `.ps1` or `.js` name) and set as the runner's
  `ACTIONS_RUNNER_HOOK_JOB_STARTED`, fails any other job that reaches one of
  its runners before its first step (it reads `GITHUB_EVENT_NAME`,
  `GITHUB_REF` against the branch `GITHUB_WORKFLOW_REF` names, and
  `GITHUB_WORKFLOW_REF` against the list root wrote into the sandbox, not
  one the job could set). A trusted workflow runs code only from the branch
  its entry names, so whoever can push to that branch can run code there:
  `main` for the hub, and `next` while ticket-board's second hub is piloted
  (its docs/hub-next.md).

### Job sandboxes

Each job runs in its own container on the box's Docker, with a `dockerd` of
its own inside it (`bin/devbox-runner-job`, which sync installs as
`/usr/local/libexec/devbox-runner-job`). `docker run --rm` deletes all of it
when the runner exits: the container, its `/var/lib/docker` volume and, with
that, anything the job's own containers left behind, whoever owns it.

| | |
|---|---|
| Per job | ports (two jobs can both publish 5432), `/tmp`, processes, Docker containers, networks, volumes and images, the job directory, a writable `/etc` |
| From the box, read-only | `/usr` and `/opt`, so a job has the box's tools, kept current by its upgrades; a copy of `/etc` without its shadow files, ssh host keys, `/etc/ghrunner` or pacman keyring |
| Still shared | CPU, memory, disk and the box's kernel: a greedy job still slows the other, and can run the box out of memory or `/var/lib/docker` out of space |

This isolates jobs from each other's accidents. **It is not a security
boundary against a hostile job**: the sandbox is `--privileged`, which a nested
`dockerd` needs. That's acceptable only because of the safety rules above: the
box that takes untrusted jobs holds nothing a job could steal but its own
App key, and is fenced off the LAN and the tailnet from outside the box.

The dispatcher makes what sandboxes need when it finds it missing, before
starting a runner, so a prune can't break anything for long:

- the `devbox-ci` network (`172.30.0.0/24`), with inter-container traffic off,
  so concurrent jobs can't reach each other;
- the image `devbox-runner-job:base`, an empty root: a maintenance run's image
  prune can delete it, and the next job rebuilds it in about a second;
- `devbox-registry-mirror`, a pull-through cache of Docker Hub listening on
  the network's gateway, `172.30.0.1:5000`, with its layers in a named volume.
  Every job's `dockerd` starts with no images, so without this each one would
  download them again. If it can't start, the dispatcher logs that and Docker
  pulls from Hub. Images from other registries aren't cached.

Jobs reach the LAN and the tailnet by address through the box, as the box
itself: on the PR box that is the internet and DNS only (its firewall and
`tag:ci`), on the deploy box what `tag:runner` and the LAN allow. They
resolve names with the box's `/etc/resolv.conf` servers; a box
whose resolver doesn't know tailnet names doesn't get them in a job either, so
use the address. A container the job runs on its `dockerd`'s default bridge
gets Docker's fallback, `8.8.8.8` and `8.8.4.4`, as the sandbox's own resolver
is a loopback address; it resolves public names but not LAN ones.

### The PR box's firewall

The PR box must not reach the LAN: the hub's PostgreSQL, Home Assistant, the
Proxmox host. The rule has to sit outside the box, since a job that leaves
its sandbox is root on the box. `lib/pve.sh` refuses host-level changes on a
shared host, so this is done by hand on the host, once, after
`devbox-create`. With `<vmid>` the PR box's id (`pct list`):

1. Turn the firewall on for the datacenter if it is off (Datacenter,
   Firewall, Options, Firewall: Yes). Its input policy is yours to keep;
   only the guest's own rules below matter here.
2. Mark the box's network device as firewalled: `pct set <vmid> -net0
   <its current net0 line>,firewall=1` (`pct config <vmid> | grep ^net0`
   shows the line).
3. Write `/etc/pve/firewall/<vmid>.fw`:

```
[OPTIONS]
enable: 1
policy_in: DROP
policy_out: ACCEPT

[RULES]
# DNS to the LAN resolver only: put its address here (the box's resolv.conf).
OUT ACCEPT -dest <resolver ip> -p udp -dport 53
OUT ACCEPT -dest <resolver ip> -p tcp -dport 53
# Nothing else private: the LAN, the hub's database, other guests.
OUT DROP -dest 10.0.0.0/8
OUT DROP -dest 172.16.0.0/12
OUT DROP -dest 192.168.0.0/16
OUT DROP -dest 169.254.0.0/16
```

Rules apply top to bottom, so DNS is allowed before the private ranges are
dropped; the internet (GitHub, Docker Hub, package mirrors) stays open. The
sandbox network (`172.30.0.0/24`) lives inside the box and never crosses
this firewall. Tailscale's own traffic goes to the internet (DERP and
WireGuard endpoints), so it keeps working; what `tag:ci` may reach over the
tailnet is the policy's call (see [Tailscale ACL](#tailscale-acl)). Check
from the box, as `daniel`: `nc -zw3 <database ip> 5432` and `nc -zw3 <host
ip> 8006` fail, `curl -sI https://github.com` answers.

## Hub box

A client file with `role: hub` describes the tk-hub LXC: the self-hosted
[ticket-board](https://github.com/UlissesTech/ticket-board) control plane
that shows and drives every devbox's ticket boards, over HTTPS on the
tailnet. It is made, synced, backed up and destroyed by the same scripts as
any box. Its client file sets the role and usually the hostname, which
becomes its MagicDNS name and so its URL:

```yaml
role: hub
hostname: tk-hub
```

- **What it gets.** `devbox bootstrap` installs only the base packages the
  hub needs (`git openssh curl sudo jq go-yq unzip less mise uv
  tailscale`) and Tailscale: no Docker, Claude, herdr, skills, plugins,
  nvim, dotfiles, mise dev tools, repos or git identity. A hub client may
  not set `claude_account`, `git_name`, `git_email`, `tools`, `skills`,
  `plugins` or `repos`; `packages` still adds pacman packages.
- **tk-hub.** [ticket-board](https://github.com/UlissesTech/ticket-board)
  is private and the hub has no GitHub login, so the hub never pulls it:
  ticket-board's deploy workflow (on the UlissesTech [runner
  box](#runner-boxes), after every push to `main`) pushes the commit into
  `/opt/ticket-board` and runs its `install.sh hub` (see [Deploys from
  ticket-board](#deploys-from-ticket-board)). `devbox sync` makes
  `/opt/ticket-board` that push target: a repo owned by `daniel`, on branch
  `main`, with `receive.denyCurrentBranch=updateInstead` and no `origin` (a
  hub that used to pull is moved onto `main` at the commit it has). Once
  something is deployed and `devbox login` has joined the tailnet, sync (and
  `devbox update`, as `daniel` or root) re-runs `install.sh hub` on what is
  there: the hub-server venv in `~/.local/share/tk-hub/hub-venv`, `hub-web`
  built into `/opt/ticket-board/hub-web/dist` (node through mise), the
  SQLite database in `/var/lib/tk-hub/hub.db`, the `tk-hub` system unit on
  `127.0.0.1:8000`, and `tailscale serve` publishing it on
  `https://<hostname>.<tailnet>.ts.net`. Re-running it changes nothing
  unless ticket-board changed, and restarts the unit only when what it runs
  did. Its first install takes the HTTPS name from Tailscale. Never Funnel:
  the hub is tailnet-only, and its UI wants a passkey on top (ticket-board's
  `docs/security.md`: the first `hub-server passkey enroll`, scoped tokens,
  the audit log and the tailnet policy, including only `tag:tk-hub` reaching
  PostgreSQL).
- **Logins.** `devbox login` asks only for Tailscale, joining as
  **`tag:tk-hub`**; then run `devbox sync` to install tk-hub. No gh,
  1Password, Claude or az. `devbox finish` refuses on a hub. `tailscale
  serve` needs MagicDNS and HTTPS certificates on in the tailnet (admin
  console, DNS); when they are off, `tailscale serve` (which `install.sh
  hub` runs) prints the URL to turn them on.
- **Resources.** `defaults.yaml`'s `hub_resources` replaces `resources`:
  2 GB memory plus 1 GB swap (the web build is the peak), 2 cores, a 12 GB
  disk, CPU weight 50. A hub's own `resources:` still overrides it key by
  key.
- **No herdr machine.** You reach the hub as `daniel` over Tailscale SSH
  (`ssh <hostname>`), not through herdr, as with a runner box.
- **Backups.** Unlike a runner, the hub holds state worth keeping, its
  database (token hashes, devbox registry, activity log; the boards
  themselves live on the boxes), so set `backup: true` where the host
  allows it.

**Tailnet policy.** Merge these into the policy from [Tailscale
ACL](#tailscale-acl):

```jsonc
{
  "tagOwners": {
    // devbox login on a hub advertises this tag; only you may apply it.
    "tag:tk-hub": ["<you>"]
  },
  "grants": [
    // Your own devices open the hub's web UI (and ssh in, below).
    { "src": ["<you>"], "dst": ["tag:tk-hub"], "ip": ["*"] },
    // Each devbox's tk-daemon connects out to the hub's HTTPS port, and
    // to nothing else. Nothing grants tag:tk-hub as a source.
    { "src": ["tag:devbox"], "dst": ["tag:tk-hub"], "ip": ["tcp:443"] },
    // The runner box pushes ticket-board deploys over Tailscale SSH, and
    // reaches nothing else of the hub (see Deploys from ticket-board).
    { "src": ["tag:runner"], "dst": ["tag:tk-hub"], "ip": ["tcp:22"] }
  ],
  "ssh": [
    {
      "action": "accept",
      "src":    ["<you>"],
      "dst":    ["tag:tk-hub"],
      "users":  ["daniel"]
    },
    // The runner box, as the deploy user only (its shell refuses anything
    // but a push and a reinstall).
    {
      "action": "accept",
      "src":    ["tag:runner"],
      "dst":    ["tag:tk-hub"],
      "users":  ["tk-deploy"]
    }
  ]
}
```

Boxes run with `--accept-dns=false`, so a daemon connects to the hub's
tailnet IP and verifies TLS against its MagicDNS name. Check from a devbox
that `curl -sS --resolve <hub name>:443:<hub ip> https://<hub name>/`
answers, where `<hub name>` is `<hostname>.<tailnet>.ts.net` and `<hub ip>`
is `tailscale ip -4` on the hub, and that `nc -zv <hub ip> 22` still fails.

**A daemon token per devbox.** The hub keeps only a hash of each token. On
the hub, as `daniel`, mint one for a devbox, named by its short hostname
(`dev-<client>`, the name its daemon reports):

```
TK_HUB_DB=/var/lib/tk-hub/hub.db ~/.local/share/tk-hub/hub-venv/bin/hub-server token add dev-<client>
```

It prints the token once. Store it in a 1Password item the devbox's service
account can read; the daemon reads it from there at start, with
`--token-ref op://<vault>/<item>/<field>`, and never writes it to a file.
`hub-server token revoke dev-<client>` drops it; the daemon is refused on
its next connect. Minting again for the same devbox needs a revoke first.

### Deploys from ticket-board

ticket-board's `.github/workflows/deploy.yml` runs on every push to `main` on
`[self-hosted, homelab-deploy]`, the deploy box, like UlissesTech/home-assistant's deploy: it waits for
that commit's other checks (CI, compat, security) to pass, then pushes it into
the hub and reinstalls. Where home-assistant uses an SSH key from 1Password,
this one uses the runner box's tailnet identity: it connects with Tailscale SSH,
so there is no key or host key to keep. Its side is in ticket-board's
`docs/deploy.md`. The hub's side:

- **The deploy user.** `devbox sync` adds `tk-deploy`, a system user whose
  login shell is `/usr/local/libexec/devbox-hub-deploy`
  (`bin/devbox-hub-deploy`). That shell allows `git ls-remote`/`git push` of
  `/opt/ticket-board` (run as `daniel`, who owns it) and `install` (`devbox
  update`, as root, which runs its `install.sh hub`), and refuses anything
  else, an interactive login included. `/etc/sudoers.d/devbox-hub-deploy`
  lets it run those three commands and nothing more.
- **The policy.** The grant and ssh rule above let `tag:runner` reach the hub
  on port 22 only, as `tk-deploy` only. Runner boxes run with
  `--accept-dns=false`, so the workflow connects to the hub's tailnet IP.
  WireGuard binds that IP to the hub's node key, so the workflow doesn't pin
  an SSH host key.
- **Safety.** The push is refused when the hub's `main` isn't an ancestor of
  the pushed commit, or when files in `/opt/ticket-board` were edited by hand
  (`updateInstead`). Any job on the deploy box can deploy, and a deploy runs
  ticket-board's code on the hub as `daniel` (who has sudo): that is what
  deploying is, and why the deploy box takes only trusted workflows, and
  pull requests run on the PR box, whose `tag:ci` the hub's grant doesn't
  name (see [The dispatcher](#the-dispatcher)).

One time, to set it up: merge these rules into the tailnet policy, run
`bin/devbox-sync tk-hub`, then in ticket-board set the repository variable
`TK_HUB_HOST` to the hub's `tailscale ip -4` and run the deploy workflow once
by hand (Actions, Run workflow) for the first install.

## Gateway box

A client file with `role: gateway` describes the **hub-mcp** LXC: the MCP
gateway that lets Duet, Daniel's cloud assistant, see and move his hub tasks
(ticket-board's `docs/duet.md`). It is the only box with a door to the
internet, so it holds as little as possible: no database credentials, no SSH
keys, no Claude, no repos. It calls one family of hub routes (`/api/duet`)
over the tailnet with a token that opens nothing else, and every call there
also needs a grant Daniel gave with his passkey.

```yaml
role: gateway
hostname: hub-mcp
gateway:
  public_url: https://mcp.example.com
  hub_url: https://tk-hub.example.ts.net
  hub_ip: 100.64.0.10
  redirect_uris: [https://duet.example.com/oauth/callback]
```

- **What it gets.** `devbox bootstrap` installs only `git openssh curl sudo
  jq go-yq less uv tailscale cloudflared`; a gateway client may not set what
  a hub may not.
- **hub-mcp.** Its code reaches `/opt/ticket-board` as a hub's does (pushed,
  never pulled; the same `tk-deploy` shell), and sync runs ticket-board's
  `install.sh gateway`: a venv, and the `hub-mcp` system unit on
  `127.0.0.1:8765`, as its own user, with `ProtectSystem=strict`, no
  capabilities, a syscall filter and an IP allowlist (loopback and the
  hub's tailnet IP only). Sync also writes
  `/etc/hub-mcp/hub-mcp.env` from the `gateway:` block (no secrets) and pins
  the hub's name to `hub_ip` in `/etc/hosts` (boxes take no MagicDNS).
- **Logins.** `devbox login` joins the tailnet as **`tag:duet-gateway`**,
  then asks for two pastes, stored as root, mode 600: the gateway's hub
  token (`/etc/hub-mcp/hub-token`, handed to the unit with `LoadCredential`)
  and the Cloudflare tunnel's token (`/etc/hub-mcp/tunnel.env`). Neither is
  ever in the repo, a unit file or a process listing.
- **The tunnel.** `hub-mcp-tunnel.service` runs `cloudflared tunnel run`
  (outbound only, its own dynamic user) once its token is stored. Its routes
  are set in the Cloudflare dashboard (below).
- **Resources.** `gateway_resources`: 512 MB, 1 core, a 4 GB disk, CPU
  weight 50. No backups needed: it holds no state but Duet's registration
  when `dcr: true`.
- **Kill switch.** On tk-hub, `hub-server duet revoke` ends every grant and
  deletes the gateway's token; `systemctl stop hub-mcp-tunnel` on the box
  takes it off the internet.

**Tailnet policy.** Merge into the policy from [Tailscale ACL](#tailscale-acl):

```jsonc
{
  "tagOwners": { "tag:duet-gateway": ["<you>"] },
  "grants": [
    // hub-mcp calls the hub's HTTPS port, and nothing else on the tailnet.
    { "src": ["tag:duet-gateway"], "dst": ["tag:tk-hub"], "ip": ["tcp:443"] },
    // Deploys, as to the hub.
    { "src": ["tag:runner"], "dst": ["tag:duet-gateway"], "ip": ["tcp:22"] }
  ],
  "ssh": [
    { "action": "accept", "src": ["<you>"], "dst": ["tag:duet-gateway"], "users": ["daniel"] },
    { "action": "accept", "src": ["tag:runner"], "dst": ["tag:duet-gateway"], "users": ["tk-deploy"] }
  ]
}
```

Nothing grants another tag to `tag:duet-gateway` but SSH as above: the
gateway reaches the hub, and only the hub.

### Setup checklist (Daniel, once)

Nothing here is done by an agent; each step is yours.

1. **VLAN.** Make a VLAN for the gateway alone (e.g. VLAN 60), on the bridge
   the LXC will use, with DHCP or a static address and DNS.
2. **Proxmox firewall on the LXC** (Datacenter and the guest's Firewall on,
   input policy DROP, output policy DROP), outbound rules only:
   - DNS (udp/tcp 53) to your resolver;
   - Tailscale: udp 41641 and tcp 443 out, udp 3478 (STUN);
   - Cloudflare Tunnel: tcp 443 and udp/tcp 7844 to the internet;
   - pacman mirrors: tcp 443 (or open it only while you run `devbox sync`);
   - **drop** everything to your LAN ranges (10/8, 172.16/12, 192.168/16)
     except the resolver. tk-hub is reached over the tailnet (WireGuard),
     never the LAN.
3. **Box file.** Add `hub-mcp.yaml` with `role: gateway` and the `gateway:`
   block to devbox-clients (the hub's tailnet IP: `tailscale ip -4` on
   tk-hub), set `host:` to the Proxmox host and the network to the VLAN;
   `bin/devbox-create hub-mcp`.
4. **Tailnet policy.** Apply the block above in the Tailscale admin console.
5. **Hub config.** In `/etc/tk-hub/hub.env` on tk-hub set
   `TK_HUB_DUET_CLIENT_ID`, `TK_HUB_DUET_REDIRECT_URIS`, `TK_HUB_DUET_ISSUER`
   (the gateway's public URL) and `TK_HUB_DUET_CONFIRM_UNTIL` (go-live + 7
   days), then `install.sh hub` (ticket-board `docs/duet.md`).
6. **Hub token.** On tk-hub: `hub-server token add hub-mcp --kind duet`
   (printed once).
7. **Cloudflare Tunnel.** Zero Trust, Networks, Tunnels: create a tunnel
   (cloudflared), copy its token. Public hostname `mcp.<your domain>`,
   service `http://127.0.0.1:8765`, with path rules so only these reach it:
   `^/(mcp|authorize|token|register|revoke)$` and `^/\.well-known/`; add a
   catch-all `http_status:404` last.
8. **Cloudflare Access.** An Access application on `mcp.<your
   domain>/authorize` only, allowing your identity (the browser step).
   Leave `/mcp`, `/token`, `/register`, `/revoke` and `/.well-known` out of
   Access: Duet can't answer an Access login there, and OAuth guards them.
   Optional: a WAF rule allowing those paths only from Duet's published
   egress IP ranges.
9. **Login.** `ssh hub-mcp`, `devbox login` (Tailscale, then paste the two
   tokens), `devbox sync`.
10. **First deploy.** Push ticket-board's `main` to the box as the hub gets
    it (the deploy workflow, once it names the gateway, or by hand from your
    machine: `git push tk-deploy@hub-mcp:/opt/ticket-board main`, then
    `ssh tk-deploy@hub-mcp install`).
11. **Check.** `devbox doctor` on the box (hub-mcp and the tunnel up);
    `curl https://mcp.<your domain>/.well-known/oauth-authorization-server`
    answers; `curl https://mcp.<your domain>/anything` is 404; from the box,
    `nc -zv <a LAN address> 22` fails.
12. **Connect Duet.** Add `https://mcp.<your domain>/mcp` as a remote MCP
    server in Duet, sign in, and allow with your passkey on the hub's page.

## The Proxmox host

Devboxes run as LXC containers on a dedicated Proxmox VE 9 host (24 GB,
Ryzen 7 8c/16t). A host that already runs other guests is treated as shared: it gets no
host-level changes, and `host/setup.sh --apply` refuses to run there.

### Installing Proxmox from the ISO

1. Download the latest Proxmox VE 9 ISO from
   <https://www.proxmox.com/en/downloads> and check its SHA256 against the
   download page.
2. Write it to a USB stick (`dd if=proxmox-ve_9.*.iso of=/dev/sdX bs=4M
   conv=fsync status=progress`, with `sdX` the stick, not a disk you need),
   boot the host from it and pick **Install Proxmox VE (Graphical)**.
3. **Target disk:** the system disk, filesystem **ext4**. The installer then
   makes `local` (ISOs, templates) and `local-lvm` (LVM-thin, container disks).
   ZFS works too; `setup.sh` caps its ARC at 2 GB so it leaves memory for the
   containers.
4. **Location, timezone, keyboard:** your own.
5. **Root password:** a strong one, kept in the password manager. It is for
   the web UI and the physical console; SSH as root becomes key-only.
6. **Network:** the management NIC, a static address on the LAN and an FQDN
   for the new host.
7. Reboot, remove the stick, and check `https://<lan-ip>:8006` loads.

### Running the host setup

From your machine, copy the script and your public key over, then dry-run:

```
scp host/setup.sh ~/.ssh/id_ed25519.pub root@<lan-ip>:
ssh -t root@<lan-ip> ./setup.sh --dry-run --ssh-key id_ed25519.pub
```

The dry run prints every change it would make (file diffs included) and
changes nothing. Then apply:

```
ssh -t root@<lan-ip> ./setup.sh --apply --ssh-key id_ed25519.pub
```

`tailscale up` prints a login URL to open in a browser; set `TS_AUTHKEY` in
the environment to join with an auth key instead. `--apply` is idempotent:
each step checks the current state first, so a re-run only does what is still
missing and a run with nothing left to do reports `0 change(s) made`. It exits
non-zero when something needs a person (no thin storage, no SSH key, Tailscale
not up).

What it sets up:

- **Repos:** disables the enterprise repos and adds `pve-no-subscription`,
  plus Tailscale's apt repo.
- **Storage:** checks for active LVM-thin or ZFS container storage; with ZFS,
  caps the ARC at 2 GB now and from boot.
- **Landlock:** adds `landlock` to the front of the kernel's `lsm=` list,
  keeping the other modules in order, so pacman's download sandbox works
  inside Arch boxes. On systemd-boot (ZFS on UEFI) it edits
  `/etc/kernel/cmdline`; on GRUB it edits `GRUB_CMDLINE_LINUX_DEFAULT` in
  `/etc/default/grub`. Then it runs `proxmox-boot-tool refresh` where that
  tool manages the boot partitions (ZFS installs), `update-grub` otherwise. **It takes a reboot:** until
  `cat /sys/kernel/security/lsm` lists `landlock`, every run says so, and
  boxes created before then get the sandbox turned off by `bootstrap.sh`.
- **Root SSH key:** adds the `--ssh-key` keys to root's `authorized_keys`, then
  turns off password login over SSH.
- **Tailscale:** installs it, starts `tailscaled`, joins the tailnet.
- **Firewall:** the datacenter firewall drops all inbound traffic except over
  Tailscale, so neither the WAN nor the LAN can reach SSH or the web UI. The
  one exception is Home Assistant (`HOME_ASSISTANT_IP`), which may reach the
  API on port 8006.
  It is only switched on once Tailscale is up. After that, use
  `https://<tailscale-ip>:8006` and `ssh root@<tailscale-ip>`.
- **Template:** downloads the latest `archlinux-base` LXC template to `local`.

If the firewall ever locks you out, log in on the physical console and run
`pve-firewall stop`.

### A shared host on the tailnet

`setup.sh --apply` refuses a host that already runs other guests. To reach
such a host over the tailnet anyway, `host/tailscale-only.sh` switches it
from the enterprise repos (disabled, as they need a subscription) to
`pve-no-subscription` (added unless already there), installs Tailscale from
its own apt repo, starts it and joins the tailnet. It changes no firewall,
SSH or boot settings, and is safe to re-run:

```
scp host/tailscale-only.sh root@<host>:
ssh -t root@<host> ./tailscale-only.sh     # TS_AUTHKEY=... to skip the login URL
```

## No secrets

This repo is public, so client files live in the private `devbox-clients`
repo. They still hold names, sizes and lists only: no tokens, passwords,
keys or email addresses, except `git_email`, the address commits are made
with. `claude_account` is a label, not the account's email. `devbox-config`
rejects any other value that looks like an email address (an Azure DevOps
SSH URL, `git@ssh.dev.azure.com:...`, is not one).

## The runner

`devbox-run` (linked to `/usr/local/bin/devbox-run` by `devbox sync`) runs
commands, Claude Code sessions mostly, detached in tmux on a box, as the box
user and so on the box's own Claude account. It is the thin layer the on-box
coordinator and the tk daemon drive threads through, in place of Herdr: it
keeps no ticket state, and reports facts as JSON for others to derive state
from. It has its own tmux server (socket `devbox-run`), started in a systemd
user scope of its own so a restart of the service that called it doesn't take
the sessions down, and keeps one directory per session in
`~/.local/state/devbox-run/<name>/`.

```
devbox-run start <name> --dir <path> [--env K=V]... [--prompt <text> | --prompt-file <f>] [--trust] [--agent [--account <a>]] -- claude [args...]
devbox-run start <name> --repo <path> [--branch <b>] [--base <b>] ... -- claude [args...]
devbox-run status [<name>...] [--pr]        JSON: {"schema": 1, "sessions": [...]}
devbox-run log <name> [--lines N] [--transcript]
devbox-run say <name> [--force] <text>|-
devbox-run keys <name> <tmux key>...
devbox-run resume <name> [--note <text>] | resume --all
devbox-run stop <name> | forget <name> | attach <name> | list
```

- `--repo` makes the worktree (`<repo>/../.worktrees/<repo>-<name>`, branch
  `<name>` from origin's default branch unless `--branch`/`--base` say
  otherwise; an existing branch or worktree is reused).
- The prompt goes in `--prompt`/`--prompt-file`, not in the command, so a
  resume doesn't send it again. A claude command gets `--session-id <uuid>`
  (unless it names one) and `--settings` with the runner's hooks, which write
  the current session id and transcript (following `/clear`), whether a turn
  is under way, claude's last notification and the questions of an
  AskUserQuestion dialog it waits at (`ask.json`, from a PreToolUse hook on
  that tool only) into the session's directory,
  plus a `statusLine` that records the model and the plan's rate limits
  claude hands it (and shows them as the pane's status line).
- `status` reports per session: `alive`, `state` (`running`, `exited` with its
  `exit_code`, `stopped` by `devbox-run stop`, `lost` when the pane went away
  without an exit, as after a reboot), `last_turn` (`assistant_done` when
  claude waits at its prompt, `working`), `dialog` (`trust`, `permission`,
  `limit`, `hook` for a prompt hook asking first, as cache-tax's "Send it
  anyway?", read off the pane, `question` for an AskUserQuestion dialog),
  `ask` (that dialog's `{tool_use_id, questions, at}`: claude writes the call
  to the transcript only once it is answered or cancelled, so this is the one
  place a waiting question can be read), `notice`, `model` (`{id, name}`, as the
  status line last saw it), `rate_limits` (`five_hour`/`seven_day`:
  `used_percentage`, `resets_at`) with `status_at`, the transcript, and `git` (branch,
  head, base, ahead/behind, dirty, upstream, pushed). In `command`, an argument
  over 500 characters (claude's `--agents` JSON, ~20 KB) shows only its first
  200 and its length: the daemon polls `status` on a box of fifty sessions, and
  output past a pipe's 64 KiB left its timed-out `jq` blocked, holding the
  caller's pipes. `meta.json` and `cmd.run` keep it whole. `--pr` adds the pull
  request from `gh` (github.com or the remote's Enterprise host) or `az`,
  cached 60 s. A forge host the line can't reach (no DNS, no route, a
  timeout; a refusal for one repo stays that session's error) is
  paused for every session: one name lookup goes first, and after a failure
  that host is left alone 1 minute, then 2, 4, up to 15 (with jitter), its
  `pr` reading `{error, paused: true}`, until a call succeeds
  (`$STATE_ROOT/.forge/<host>.json`). A box that loses its internet then asks
  DNS about its forges a few times an hour instead of once per session per
  status call.
- `say` pastes the text as one bracketed paste and presses Enter; it refuses
  (exit 5) a dead pane or one showing a dialog. Text typed into a question
  dialog would become its answer, so `say` refuses that too, unless
  `--cancel-ask`: Escape closes the dialog (claude records it as declined)
  and the message goes in as the reply, the hub's way when Daniel answers in
  a chat. For a claude session it then
  watches the transcript and the pane for up to 5 s (`SAY_CHECK_S`): a hook
  that dropped the message ("Prompt dropped by a hook") is exit 6, and a
  dialog the message raised (a hook asking before the turn) is exit 5, since
  the message waits on whoever answers it. A message claude queued behind a
  running turn is taken as said. `keys` answers a dialog.
  `--trust` answers claude's folder-trust dialog for a new worktree by itself
  ("Yes, I trust this folder"), and the "Adding a new directory" one claude
  shows for each `--add-dir` ("Yes, add it"); `status` reports either as
  `dialog: trust`. A claude session's prompt is typed in once
  claude is ready, after any dialog, never passed as an argument (claude drops
  one when the trust dialog comes first); `status` shows `prompt_pending`
  until then, and `say` waits for it.
- `resume` runs `claude --resume <session id>` in the same directory with the
  same environment (the original command again when there is no transcript);
  `resume --all`, for after a reboot, does every session that isn't running
  and wasn't stopped.
- Exit codes: 1 failure, 2 usage, 3 no such session, 4 already running (start
  prints its status anyway), 5 not deliverable, 6 dropped by a hook.
- `--agent [--account <name>]` runs claude as the box's agent user
  (`agent_user: true`, see Ticket agents as their own user) through
  `sudo -n -u <user>-agent /usr/local/libexec/tk-agent-claude --cwd <dir>`,
  in a worktree the caller prepared for it (`$WORK/<repo>--<branch>`, group
  `tkwork`: ticket-skill's `agent_prepare_worktree`). Only `TICKET_*` `--env`
  values reach it, as `--setenv`. The hooks and their `--settings` then live
  in the shared state directory, `/var/lib/tk-agent/<user>/devbox-run/<name>/`,
  made by the box user and group-writable file by file; the transcript is the
  agent's, which the box user reads through the ACL sync sets. Without
  `--agent`, sessions run as the box user whatever `agent_user` says.
- At boot, the box user's `devbox-run-resume.service` (installed and enabled
  by `devbox update`, never started by it) runs `devbox-run resume --all`.

### tmux keys

Every tmux on a box, your own and devbox-run's server (where `devbox-run
attach` and the hub's Terminal button land), uses the keys in
`dotfiles/tmux/.config/tmux/keys.conf`, shaped like the desktop: Herdr's
prefix keys and Omarchy's prefix and Alt keys. `tmux.conf` beside it adds
Omarchy's general options for your own tmux. devbox-run's server reads the
keys when it starts and again on each `attach`, so a `devbox sync` reaches a
running server without restarting its sessions.

| Keys | Does |
|---|---|
| `Ctrl+Space`, or `Ctrl+b` | prefix |
| prefix `v` / `-`, or `Alt+Shift+Enter` / `Alt+Enter` | split right / down |
| prefix `h j k l`, or `Ctrl+Alt+arrows` | focus a pane |
| prefix `H J K L` | swap with the pane that way |
| prefix `r`, then `h j k l` or arrows; or `Ctrl+Alt+Shift+arrows` | resize |
| prefix `z` | zoom |
| prefix `x` / `X` / `D` | close pane / tab / workspace (asks first) |
| prefix `c`, `n`, `p`, `1`-`9`, `T`; or `Alt+1`-`9`, `Alt+Left/Right` | new, next, previous, go to, rename tab (tmux window) |
| `Alt+Shift+Left/Right` | move the tab |
| prefix `w` / `g` / `N` / `W`; or `Alt+Up/Down` | workspaces (tmux sessions): pick, go to, new, rename; previous/next |
| prefix `b` | status bar on/off |
| prefix `q` or `d` | detach (the session goes on) |
| prefix `[`, then `v` and `y` | copy mode, vi keys |
| prefix `R` | reload (your own tmux) |

`bin/devbox-check`'s `run` section drives it against `tests/run/fake-claude`
(and `tests/run/fake-agent-wrapper` for `--agent`).
