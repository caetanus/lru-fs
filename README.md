<p align="center">
  <img src="assets/icon.svg" width="160" alt="lru-fs icon: a RAM module above a disk, arrows between them and a clock">
</p>

<h1 align="center">lru-fs</h1>

<p align="center">
  <b>Many AI agents fill <code>/tmp</code> until RAM runs out,<br>or fill the disk if you move them there.</b><br>
  lru-fs is a scratch folder that keeps both under control on its own.
</p>

<p align="center">
  <a href="README.pt-BR.md">Português</a> ·
  <a href="https://github.com/caetanus/lru-fs/releases">Releases</a> ·
  <a href="#install">Install</a>
</p>

---

## The problem

**Run many AI agents at once and they fill your machine with temporary files.**

Every coding agent (Claude Code, Codex, Cursor, …) creates scratch files
while it works: cloned repos to test something, throwaway builds, downloads,
logs, intermediate outputs. They almost never delete them afterwards. One
agent makes little mess. Ten agents running for a few days pile up gigabytes.

Where those files go, something runs out:

| agents write to… | it's fast, but… | what happens |
|---|---|---|
| `/tmp` | `/tmp` is **RAM** on most Linux distros | memory runs out, the machine freezes or the OOM killer starts killing programs |
| a folder on disk (`~/.cache`, the project dir) | nothing ever cleans it | the **disk fills up**, and then builds, browsers and the system itself break |

So you pick: lose your RAM or lose your disk. Telling every agent "remember to
clean up and choose the right place" doesn't work; they forget.

## The fix

lru-fs is a folder, `~/scratch`, that cleans up after the agents on its own:

- files in use **now** stay in **RAM**, but never more than a set budget
  (e.g. 10% of free memory), so RAM can't run out;
- the rest moves to **disk** automatically;
- files **nobody touched for 5 days are deleted** automatically;
- if scratch gets too big, or the disk gets low, the **oldest files go
  first**, so the disk can't fill up.

Point your agents at `~/scratch` and stop thinking about it.

## Quick install

```sh
# Arch / Manjaro / Omarchy (AUR package coming soon)
git clone https://github.com/caetanus/lru-fs
cd lru-fs/packaging/aur && makepkg -si

# Debian / Ubuntu: .deb from Releases
sudo apt install ./lru-fs_0.1.0_amd64.deb

# Fedora: .rpm from Releases
sudo dnf install ./lru-fs-0.1.0-1.fc*.x86_64.rpm
```

Then turn it on and check it's mounted:

```sh
systemctl --user enable --now lru-fs
df -h ~/scratch
```

`enable` makes it mount automatically after every reboot, as soon as you log
in. If agents run without you logged in (tmux sessions started at boot, SSH,
a headless box), let your user services start at boot instead:

```sh
sudo loginctl enable-linger $USER
```

**On WSL** (Windows): WSL2 only, since WSL1 has no FUSE. Install the `.deb`
inside your Ubuntu/Debian distro as above, then:

1. Turn on systemd, so the unit can start by itself. In `/etc/wsl.conf`:

   ```ini
   [boot]
   systemd=true
   ```

   Run `wsl --shutdown` in PowerShell and open the distro again.

2. Put the RAM tier on a real RAM filesystem. On WSL `/tmp` lives on the
   virtual disk, not in RAM, so point `ram_dir` at `/dev/shm`:

   ```sh
   echo 'LRUFS_ARGS=-o ram_dir=/dev/shm/lru-fs,ram_limit=10%' > ~/.config/lru-fs.conf
   ```

3. Enable it and let it start with the distro, even before you open a shell:

   ```sh
   systemctl --user enable --now lru-fs
   sudo loginctl enable-linger $USER
   ```

Without systemd, mount it from `~/.bashrc` instead, before the `TMPDIR`
lines below (it runs in the background and only mounts once):

```sh
mountpoint -q ~/scratch || { mkdir -p ~/scratch; lru-fs -o ram_dir=/dev/shm/lru-fs,ram_limit=10% ~/scratch; }
```

Now make the agent harnesses (Claude Code, Codex, Cursor, Aider, …) use it as
their temp dir. They, and every tool they run, put temporary files in
`$TMPDIR`; without it they fall back to `/tmp`, which is RAM. Add this to
`~/.zshrc` or `~/.bashrc`, so every terminal that starts an agent gets it:

```sh
# temp files go to lru-fs, not to /tmp (RAM)
if mountpoint -q ~/scratch; then
  export TMPDIR=~/scratch/tmp
  mkdir -p "$TMPDIR"
fi
```

Open a new terminal and start your agents from it (`echo $TMPDIR` should
print `…/scratch/tmp`). Claude Code, for instance, then keeps its session
scratchpad under `~/scratch/tmp`. The `mountpoint` check keeps `/tmp` as the
fallback if lru-fs isn't running.

Last, tell the agents themselves: paste the
[Scratch snippet](#point-your-tools-at-it) into your `CLAUDE.md` / `AGENTS.md`,
so the files they create on purpose (clones, builds, downloads) go to
`~/scratch` too. Packages are on the
[Releases](https://github.com/caetanus/lru-fs/releases) page; building from
source and options are in [Install](#install).

## How it works

lru-fs is a FUSE filesystem over two ordinary directories:

| tier | default             | holds |
|------|---------------------|-------|
| RAM  | `/tmp/lru-fs`       | recently used files, up to `ram_limit` |
| disk | `~/.cache/lru-fs`   | everything else |

There is no special on-disk format. Each regular file lives whole in **one**
of the two directories, under the same relative path. With the daemon
stopped, you can still read everything directly.

- **New files** are created in RAM.
- **RAM full** → the least recently used file is copied to disk until the new
  data fits. Open files can move too: lru-fs reopens their descriptors on the
  new copy and the program never notices.
- **Files bigger than `max_file`** go to disk as soon as they cross it, so one
  huge log doesn't push everything else out.
- **Back to RAM**: a disk file returns when opened for writing, or when used
  again within `promote_window`. A one-off scan (`grep -r`) doesn't churn the
  RAM tier.
- **Wipe**: files not opened, read, written or `touch`ed for `wipe` (5 days)
  are deleted, and so are empty directories. Open files are never deleted.
- **Cap**: above `max_size` (RAM + disk), or below `min_free` free disk space,
  the least recently used files are deleted early, down to 5% under the
  limit. If nothing can be freed (everything left is open), writes get
  `ENOSPC`. `df` shows `max_size` as the filesystem size.
- **On unmount** (or shutdown) the RAM tier is copied to disk, so a reboot
  loses nothing that was still within its `wipe` window.

<a id="install"></a>
## Install

Packages install the binary and a systemd **user** unit that mounts
`~/scratch`. Each user turns it on for themselves.

**Arch Linux / Manjaro**: AUR package coming soon. Until then, build it with
the PKGBUILD in this repo (needs `base-devel` and `git`):

```sh
git clone https://github.com/caetanus/lru-fs
cd lru-fs/packaging/aur && makepkg -si
```

Once it's on the AUR: `yay -S lru-fs` (or `paru -S lru-fs`).

**Omarchy**: Omarchy is Arch underneath, so the steps above apply. Today,
in a terminal:

```sh
git clone https://github.com/caetanus/lru-fs
cd lru-fs/packaging/aur && makepkg -si
systemctl --user enable --now lru-fs
```

Once it's on the AUR, install it from the Omarchy menu instead
(`Super + Alt + Space` → *Install → AUR* → `lru-fs`) or with `yay -S lru-fs`,
then enable the unit as above. Point your agents at it (see
[Point your tools at it](#point-your-tools-at-it)).

**Debian / Ubuntu** (Ubuntu 22.04+, Debian 12): download the `.deb` from
[Releases](https://github.com/caetanus/lru-fs/releases), then

```sh
sudo apt install ./lru-fs_0.1.0_amd64.deb
```

**Fedora**: download the `.rpm` from
[Releases](https://github.com/caetanus/lru-fs/releases), then

```sh
sudo dnf install ./lru-fs-0.1.0-1.fc*.x86_64.rpm
```

**From source**: needs a C compiler, `make`, `pkg-config` and libfuse 3
(`fuse3` on Arch, `libfuse3-dev` + `fuse3` on Debian/Ubuntu, `fuse3-devel` +
`fuse3` on Fedora).

```sh
make
sudo make install        # /usr/local/bin + /usr/local/lib/systemd/user
# or, without root:
make install-user        # ~/.local/bin + ~/.config/systemd/user
```

Packaging sources live in [`packaging/aur`](packaging/aur),
[`debian/`](debian) and [`packaging/rpm`](packaging/rpm).

### Turn it on

```sh
systemctl --user enable --now lru-fs      # mounts ~/scratch
df -h ~/scratch
```

Options go in `~/.config/lru-fs.conf`, read by the unit:

```sh
echo 'LRUFS_ARGS=-o wipe=5d,max_size=50G,min_free=10%,ram_limit=10%' > ~/.config/lru-fs.conf
systemctl --user restart lru-fs
```

### Point your tools at it

```sh
mkdir -p ~/scratch/myproject/tmp
export TMPDIR=~/scratch/myproject/tmp     # for anything that honors TMPDIR
```

For AI agents, put something like this in your `CLAUDE.md` / `AGENTS.md`:

```markdown
## Scratch
Put scratch files (throwaway builds, test clones, temporary downloads,
intermediate outputs) in ~/scratch/<project>/, not /tmp or ~/.cache. Set
TMPDIR=~/scratch/<project>/tmp for tools that honor it. It is disposable:
files unused for 5 days are deleted, and the least recently used go first
when it is full. Nothing that must last goes there.
If ~/scratch isn't mounted: systemctl --user start lru-fs
```

## Options

Passed as `-o name=value,...` (command line, `~/.config/lru-fs.conf`, or fstab).

| option           | default            | what it does |
|------------------|--------------------|--------------|
| `wipe`           | `5d`               | delete files unused this long; `never` turns it off (`ttl` is an alias) |
| `max_size`       | unlimited          | cap on RAM + disk; above it, least recently used go first |
| `min_free`       | `0`                | free space to keep on the filesystem holding `disk_dir` |
| `ram_limit`      | `2G`               | RAM budget; `0` = disk only |
| `max_file`       | `256M`             | larger files live on disk |
| `ram_dir`        | `/tmp/lru-fs`      | RAM tier directory (should be a tmpfs) |
| `disk_dir`       | `~/.cache/lru-fs`  | disk tier directory |
| `promote_window` | `10m`              | a disk file used again within this goes back to RAM |
| `scan_interval`  | `10m`              | how often to look for expired files |
| `noflush`        |                    | don't copy RAM to disk on unmount |
| `verbose`        |                    | log migrations, expiry and trims to stderr (`journalctl --user -u lru-fs`) |

Sizes: `512`, `64K`, `2G`, `1.5T`, `off`. Durations: `90s`, `30m`, `12h`,
`5d`, `2w`, `never`.

`max_size`, `min_free` and `ram_limit` also take a percentage (`10%`). The
base is never the raw size of the device or of RAM. It is the room scratch
actually has: free space right now plus what scratch already holds
(`MemAvailable` plus the tmpfs contents, for `ram_limit`). It is recomputed
every few seconds, so when something else fills the disk or the RAM, the
limits shrink with it and RAM files are pushed to disk right away.

## Mounting by hand, or from fstab

```sh
lru-fs ~/scratch
lru-fs -o wipe=2d,max_size=40G,min_free=10% ~/scratch
fusermount3 -u ~/scratch
```

`mount.fuse3` is supported, so fstab works too (`lru-fs` must be in root's
`PATH`):

```
lru-fs  /home/USER/scratch  fuse.lru-fs  setuid=USER,disk_dir=/home/USER/.cache/lru-fs,wipe=5d,max_size=50G,nofail  0 0
```

Use absolute paths there; `~` and `$HOME` don't expand in fstab.

## Limitations

- **Hard links** are refused (`EPERM`): files move between tiers by path, and
  an inode with two names can't survive that. `cp -al`, local `git clone` and
  friends fall back to copying on their own.
- `rename` with `RENAME_EXCHANGE` isn't supported (`EINVAL`); `RENAME_NOREPLACE` is.
- No extended attributes.
- **atime is lru-fs's "last used" clock.** Setting times (`touch -d`, `cp -p`,
  `tar`, `rsync -a`) keeps the mtime you ask for, but atime becomes *now*:
  a copy made a second ago with its source's old dates must not look expired.
- A file deleted while open leaves the directory at once (so `rmdir` of its
  parent works) and stays readable and writable through its descriptor until
  closed. Only `fstat()` on that descriptor fails (`ESTALE`) if its
  **directory** was removed too.
- Don't write into `/tmp/lru-fs` or `~/.cache/lru-fs` directly while the
  daemon runs.
- The RAM budget covers the tmpfs. The kernel page cache may hold a second
  copy of files read through the mount, but that copy is reclaimable; tmpfs
  pages aren't (without swap).
- Metadata-heavy work is ~3× slower than on a native disk (it's FUSE);
  sequential reads and writes run close to native speed.

## Tests

```sh
make check     # = make && python3 tests/test.py
```

Mounts throwaway instances with tiny limits and checks eviction, promotion,
migration of open files, directory renames across tiers, unlink of open
files, 3000 random operations compared against a plain directory, 8
concurrent writers, flushing on unmount (even under SIGTERM), expiry,
`max_size`, `min_free`, percentage limits under simulated memory pressure,
`wipe=never` and mounting through `mount.fuse3`.

## License

[MIT](LICENSE)
