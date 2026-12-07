# wincrab

<!-- simit:badges:start -->

[![CI](https://img.shields.io/badge/CI-managed-2088ff)](.github/workflows/ci.yaml) ![artifacts](https://img.shields.io/badge/artifacts-configured-2ea44f)

<!-- simit:badges:end -->

Rust CLI for debloating stock Windows 11 ISOs: strip bloatware and reduce
telemetry, harden the registry offline and repack a bootable UEFI ISO.
Linux needs no DISM or Windows host. Windows uses `7z`,
`wimlib-imagex`, DISM, `reg` and `oscdimg`.

## Features

- **App pruning** — removes ~40 provisioned Appx packages (including TikTok,
  Candy Crush, Clipchamp, Xbox, Teams, Cortana, Widgets and Solitaire) and
  deletes the OneDrive installer (`OneDriveSetup.exe`) separately
- **Telemetry** — reduces telemetry by setting `AllowTelemetry=0` (note that
  `AllowTelemetry=0` does not guarantee zero diagnostic data on Pro), disabling
  CEIP, DiagTrack and dmwappushservice, and blocking selected hosts
- **Copilot** — disables Windows Copilot via machine policy and the default
  user profile
- **Visuals** — disables animations, transparency, Aero Peek, lock
  screen spotlight, and suggestion notifications
- **Config** — all settings in one declarative TOML file
- **Cleanup** — the RAII mount guard attempts to discard uncommitted changes
  (`wimlib-imagex
  unmount` on Linux, DISM `/Discard` on Windows) on early error, panic unwind,
  or failed commit

## Prerequisites

Linux tools on `PATH`:

| Tool | Package | Purpose |
|---|---|---|
| `7z` | p7zip | ISO extraction |
| `wimlib-imagex` | wimlib | WIM mount/modify/commit via FUSE |
| `hivexregedit` | hivex | Offline registry editing |
| `genisoimage` | cdrkit | UDF + El Torito (BIOS/UEFI) ISO repacking |
| `curl` | curl | Driver / Seelen-UI downloads (required for a fresh default build while Seelen bundling is enabled) |

The flake's dev shell supplies them; Linux builds also require usable `/dev/fuse` access for `wimlib-imagex mountrw`. Run `wincrab doctor`.

### Platform support

| Host | Status |
|---|---|
| Linux | Full pipeline |
| Windows | Full pipeline; run as Administrator. On PATH: 7-Zip, wimlib (Windows build), DISM, `reg`, oscdimg (Windows ADK), curl |
| macOS | Planned |

## Build

```sh
# With Nix (recommended)
nix build

# With cargo directly (ensure prerequisites are installed)
cargo build --release
```

Nix output: `./result/bin/wincrab` (does not add `wincrab` to `PATH`; run
`./result/bin/wincrab` inside `nix develop` for the runtime tools, or add
`./result/bin` to your shell's `PATH` inside `nix develop`). Cargo output:
`target/release/wincrab` on Linux, `target\release\wincrab.exe` on Windows.

## Usage

> **Security warning:** Both the built-in default configuration and the
> reference `config.toml` set all five `[defender]` disable flags to `true`,
> disabling Windows Defender real-time protection, Defender services, and
> SmartScreen. To keep them enabled, copy `config.toml`, set all five
> `[defender]` disable flags to `false`, and pass that copy to `--config`.
> Separately, `[oobe]` defaults also enable `bypass_tpm = true`,
> `bypass_secureboot = true`, and `disable_bitlocker = true`: `bypass_tpm` and
> `bypass_secureboot` emit WinPE commands that bypass Windows Setup's TPM and
> Secure Boot hardware checks (they do not disable TPM or Secure Boot in
> firmware; set `bypass_tpm = false` and `bypass_secureboot = false` to opt
> out), and `disable_bitlocker` emits a command that writes
> `PreventDeviceEncryption` to WinPE's live registry (not the installed
> system's hive; set `disable_bitlocker = false` to omit that WinPE command—its
> effect on the installed system is unverified). Built-in defaults also bundle
> the latest Seelen-UI release, prune native Start and Search components, and
> attempt to replace the Windows shell at first logon; set
> `[seelen] bundle = false` to opt out.

> **Work directory warning:** Use a fresh `--work-dir` for every `build`—even
> when reusing the same WIM-based ISO. `build` reuses staging without clearing
> it, so a previous run's `autounattend.xml` (for example with
> `auto_partition = true`) can remain and be repacked even when
> `inject_autounattend = false`, and an earlier ESD conversion attempt can leave
> a single-image `install.wim` that takes precedence over `install.esd` and
> modifies the wrong edition. Separately, `inspect` uses its own staging
> subdirectory and also reuses it without clearing; pass a fresh `--work-dir`
> to `inspect --iso` when switching input ISOs or verifying an index before
> direct install.

Point `--work-dir` at a fresh empty directory on a scratch volume with enough
free space for the extracted ISO plus a second WIM during recompression
(`wincrab doctor` checks the current directory's filesystem, not the staging
volume, and staging is retained after the build). On Linux (POSIX shell), set
and export `TMPDIR` to an existing directory on that scratch volume before
running these examples so `mktemp -d` creates each work directory there rather
than on `/tmp` (on Windows, create a fresh empty directory on your scratch
volume for each build and pass its path directly to `--work-dir`):

```sh
# Linux / POSIX shell examples
export TMPDIR=/path/to/scratch-volume/wincrab-tmp

# Using built-in aggressive defaults (fresh empty work directory)
wincrab build --iso Win11_24H2_English_x64.iso --output Win11_debloated.iso \
        --work-dir "$(mktemp -d)"

# Using your edited copy of config.toml
wincrab build --iso Win11_24H2_English_x64.iso --output Win11_debloated.iso \
        --config my-config.toml --work-dir "$(mktemp -d)"

# Retry / debug logging (keep your original arguments such as --config;
# change only --work-dir to a fresh empty directory and add -v)
wincrab build --iso Win11_24H2_English_x64.iso --output Win11_debloated.iso \
        --config my-config.toml --work-dir "$(mktemp -d)" -v
```

### Options

```
-i, --iso <ISO>            Path to the source Windows 11 ISO
-o, --output <OUTPUT>      Path to the output (debloated) ISO
-c, --config <CONFIG>      Path to a TOML configuration file (optional)
-w, --work-dir <WORK_DIR>  Working directory for staging files [default: wincrab-work]
-v, --verbose...           Increase log verbosity (-v = debug, -vv = trace)
```

## Direct install from Linux

`wincrab install` skips Windows Setup and WinPE. It partitions and formats the
whole disk (260 MiB EFI system partition, 16 MiB MSR, rest for Windows), applies
the selected image with `wimlib-imagex apply`, installs UEFI boot files and the
BCD store with [BCD-SYS](https://github.com/jpz4085/BCD-SYS), and copies optional
`unattend.xml` to `Windows/Panther/unattend.xml`.

**This wipes the entire disk.** Run as root; `--confirm-wipe` must match `--disk`.

x86_64 UEFI images only. Before touching the disk, the installer checks for
`sgdisk` (gdisk), `partprobe` (parted), `mkfs.fat` (dosfstools), `mkfs.ntfs`
and `ntfs-3g` (ntfs-3g), `wimlib-imagex` (wimlib), `bcd-sys`
(built via `nix build .#bcd-sys --out-link result-bcd-sys` so it does not
overwrite `./result` for `wincrab`; this produces a build result without
installing it onto `PATH`), `lsblk`, `udevadm`, `mount`, `umount`, `sync` and,
for ISO sources, `7z` (p7zip). Make both `wincrab` and all required tools
(including `bcd-sys`) available on root's effective `PATH` before running the
`sudo` example below. Run `wincrab doctor` to check the main install tools.

`nix run .#test-install-e2e -- <iso> [index]` (`x86_64-linux` with KVM only)
tests the full flow in VMs. Use a Pro ISO from `wincrab build` with the
built-in defaults and pass the modified image index: the boot check runs
`tests/vm/verify.ps1`.

`--source`: ISO, `install.wim` or `install.esd`. `--index` defaults to `6`.
Edition mappings vary by source; verify the image index (using a fresh
`--work-dir` when running `wincrab inspect --iso`) before installing.
When installing a wincrab-built ISO, pass `--index` matching the build's
`wim_index` (use `--index 1` for the single-image ESD workaround). Pass the
same index to `test-install-e2e`.

Example for a wincrab-built ISO modified at `wim_index = 6`:

```sh
sudo wincrab install --source Win11_debloated.iso --index 6 --disk /dev/sdX \
        --confirm-wipe /dev/sdX --unattend unattend.xml
```

Install hardware drivers afterwards; wincrab doesn't stage them.

## Configuration

Defaults remove most bloat, reduce telemetry (setting `AllowTelemetry=0` does
not guarantee zero diagnostic data on Pro), and disable Defender real-time
protection, Defender services, and SmartScreen (`[defender]`). Commented
reference: `config.toml`. On a fresh `build` from an `install.esd` ISO, wincrab
attempts automatic conversion by exporting only the selected ESD image and then
mounting the resulting single-image WIM at the original `wim_index`, which
fails for indexes above `1` (including the default `6`). For an edition at a
higher index, export it to a new single-image `install.wim` with
`wimlib-imagex export install.esd <source-index> install.wim --compress=LZX`,
replace `sources/install.esd` with `sources/install.wim` in the input ISO, and
set `wim_index = 1`. Direct `install` can apply an ESD without conversion.

```toml
wim_index = 6  # default 6; edition mappings vary by ISO source—verify before building/installing

[apps]
remove_bloatware = true
remove_xbox = true
remove_teams = true
remove_onedrive = true
remove_cortana = true
remove_store = false  # keep Store by default
extra_patterns = []   # add your own package name substrings

[telemetry]
disable = true

[copilot]
disable = true

[visuals]
optimize_for_performance = true

[services]
disable_diagtrack = true
disable_dmwappush = true
```

## Pipeline

Core phases in build order (WIM commit and recompression run between registry
edits and repack):

1. **Extract** — `7z x` unpacks the ISO into staging
2. **Mount** — `wimlib-imagex mountrw` FUSE-mounts the selected WIM index on Linux
3. **Prune** — deletes matching Appx directories from the mount
4. **Registry** — merges `.reg` edits into offline `SOFTWARE`, `SYSTEM` and
   `NTUSER.DAT` hives (`hivexregedit` on Linux, `reg load`/`import` on Windows)
5. **Repack** — Linux uses `genisoimage` for a UDF + El Torito (BIOS and UEFI) ISO

On error or panic unwind while the mount guard owns the mount, or if the commit
command returns an error, the mount guard attempts to unmount and discard
uncommitted changes. Later phases (edition conversion, answer-file injection,
recompression, and repacking) run after commit and do not roll back the
committed WIM.

## Project Structure

```
crates/
  wincrab/         CLI binary (clap + tracing)
  wincrab-core/    Library
    src/
      config.rs    Serde-based TOML configuration
      extract.rs   7z ISO extraction
      mount.rs     WimMount RAII guard with Drop cleanup
      debloat.rs   Appx package pruning
      registry.rs  Offline registry edits
      repack.rs    genisoimage ISO rebuild
      pipeline.rs  Build pipeline orchestrator
      error.rs     Error types
```

## License

EUPL-1.2
