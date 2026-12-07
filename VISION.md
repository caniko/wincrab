# wincrab vision

`wincrab` extracts a stock Windows 11 ISO, removes provisioned bloatware,
hardens the registry offline and repacks a bootable UEFI ISO. On Linux it uses
`7z`, `wimlib-imagex`, `hivexregedit` and `genisoimage`, without Windows or DISM.
Nix users can build the ISO and run a declarative QEMU Windows VM with USB/PCI
passthrough without invoking the CLI by hand.

## Problem

The usual DISM and app-removal workflow needs a Windows session and is hard
to repeat reliably. Linux has no equivalent supported workflow. `wincrab`
provides a repeatable procedure without an interactive Windows session: one ISO
in, one ISO out, driven by declarative TOML (note that enabled external
downloads such as default Seelen bundling can change output across runs).

## Principles

- **Linux-native, no Windows step.** Use documented Linux tools from the flake.
  Run `wincrab doctor` before building to check tools on PATH and available
  disk space.
- **Declarative config.** One TOML file controls the WIM index, app removal,
  telemetry, Copilot, visuals and services. `wincrab init` writes default TOML
  settings (the checked-in `config.toml` is the commented reference),
  `validate` checks the file, and `wincrab profiles` lists opinionated bases.
  The file deep-merges over the chosen profile.
- **Clean up mounts on failure.** On early error, panic unwind, or failed
  commit, the `WimMount` RAII guard attempts to discard the mount without
  committing (`wimlib-imagex unmount` on Linux, DISM `/Discard` on Windows).
  The panic hook warns that cleanup will be attempted.
- **Inspect inputs and outputs.** `inspect --iso` reports metadata for the
  ISO's embedded WIM or ESD (it uses its own staging subdirectory without
  clearing it, so pass a fresh `--work-dir` when switching input ISOs or
  verifying an index before direct install; likewise use a fresh `--work-dir`
  for every `build`, even with the same ISO, so leftover `autounattend.xml` or
  converted `install.wim` files are never repacked), `build --dry-run` prints
  effective settings, and a manifest records input and output SHA-256 hashes.
- **Edit the registry offline.** Change hives on the mounted image instead of
  booting Windows to run scripts.
- **Defaults are reversible.** Remove bloatware, reduce telemetry (setting
  `AllowTelemetry=0` does not guarantee zero diagnostic data on Pro), and
  disable Copilot and visual effects, but keep the Store. Override each in
  config.
- **Verify the result.** A headless Windows VM installs it and runs
  `verify.ps1` to check registry and app state. The serial port reports pass/fail.

## Scope

- CLI: `build` (`--profile`, `--dry-run`), `doctor`, `inspect`, `init`,
  `validate`, `profiles`, `completions`, and Linux direct `install`.
- ISO extraction, WIM/ESD handling (`build` attempts automatic ESD conversion
  by exporting only the selected image and then mounting the resulting
  single-image WIM at the original index, which fails for indexes above `1`,
  including the default `6`; for higher indexes, export to a new single-image
  `install.wim` via
  `wimlib-imagex export install.esd <source-index> install.wim --compress=LZX`,
  replace `sources/install.esd` with `sources/install.wim` in the input ISO,
  and set `wim_index = 1`; direct `install` can apply an ESD without
  conversion), WIM mounting, Appx pruning, offline registry edits, host
  blocking, OOBE and performance tweaks, installation of drivers and companion
  apps from GitHub releases, unconditional WIM recompression and UEFI repack.
- `lib/mkDebloatedISO.nix` builds the ISO (it does not declare `curl`, so pass a
  config with Seelen bundling and filesystem-driver downloads disabled unless
  the build environment provides both `curl` and network access; the Linux
  pipeline also calls `wimlib-imagex mountrw`, which requires usable `/dev/fuse`
  access not exposed by the default Nix Linux sandbox).
  `lib/mkWindowsVM.nix` defines an OVMF/QEMU/swtpm VM with configurable disk,
  RAM, CPUs, display, state directory and passthrough devices.
- `tests/vm` contains unattended setup files and the PowerShell check that
  writes to COM1.

## Non-goals

- Requiring a Windows host or replacing DISM on Windows. The Windows host
  build uses DISM.
- General image customization. The target is a Windows 11 install ISO.
- Shipping Microsoft ISOs or licensing Windows. Bring your own ISO; only paths
  matching `.gitignore` are ignored, so keep other ISOs and work directories
  outside the checkout.
- Modifying an existing Windows installation. The CLI prepares the install image
  offline; wincrab registers per-user fixups and enabled Seelen and
  filesystem-driver bundle commands for Active Setup, which is normally
  processed by Explorer at first logon. The bundle scripts attempt to delete
  their staging directories if they reach cleanup; the registrations remain.

## Direction

The README sketches the original five phases. The core also handles edition
selection, inspection and hooks. Linux registry edits use `hivexregedit`, not
`hivexsh`. The ISO derivation includes `xorriso`, but the Linux repacker uses
`genisoimage`.
Platform work includes harbor input migrations, portable sandbox caches for
Crane checks, Attic publication and Simit-generated CI.

## Place in the fleet

Canix's CLI inventory excludes this project as a private repo migrated to
CodeFloe. The Simit updater tracks it, but no Canix module imports it.
Other flakes should use the Nix library.
