# Version Differences and Updates

Read this when an API, command or flag may not exist in the project's pinned
Cosmos release, when checking whether an update is available, or when
upgrading between Cosmos releases.

The Cosmos docs follow the latest release. A project pins its own version in
`.csproj`: `Sdk="Cosmos.Sdk/<version>"` and the `Cosmos.*` `PackageReference`
versions. The docs and the project drift apart whenever the project doesn't
take a release.

**Sources.** The Cosmos documentation at <https://cosmosos.github.io/>, the
`cosmos` CLI 3.0.99, and the 3.0.87, 3.0.94 and 3.0.99 packages found in the
local NuGet cache. Notes here were checked against the docs on 2026-10-15 and
against the installed CLI on 2026-12-28. On that date `cosmos update --check`
reported CLI 3.0.99 -> 3.0.106 and project pins 3.0.99 -> 3.0.106. Changes
between 3.0.94 and 3.0.106 haven't been reviewed for this skill.

## Telling versions apart

| Question | Where to look |
| --- | --- |
| Which CLI is installed? | `cosmos --version` |
| Which tools are installed and where? | `cosmos check`; bundles live in `~/.cosmos/tools/` |
| Which Cosmos version does the project pin? | `Sdk="Cosmos.Sdk/<version>"` and the `Cosmos.*` `PackageReference` entries in the kernel `.csproj` |
| Which API exists in the pinned version? | Build against it, or list the package's types with `ilspycmd -l c` on `~/.nuget/packages/cosmos.kernel.system/<version>/runtimes/linux-x64/lib/net10.0/Cosmos.Kernel.System.dll`; the package ships no XML doc file |
| Are updates available? | `cosmos update --check`, which reports the CLI, tools and project pins without installing anything |
| When was the last update check, and what did it find? | `~/.cosmos/update-check.json` holds `LastCheckedUtc` and `LatestVersion`; it's a cache, so prefer `cosmos update --check` for details |
| Which release do the docs describe? | The latest release, not the project's pin |

`cosmos check` reports tools and may report a CLI update, but it doesn't
report project pin updates. In 3.0.99 on macOS arm64 it printed no CLI update
even though `cosmos update --check` reported 3.0.99 -> 3.0.106. Use
`cosmos update --check` when you need to tell the owner whether an update is
available.

## Checking for updates

Run `cosmos update --check` in the project folder. Example output from 3.0.99
on macOS arm64 on 2026-12-28:

```text
cosmos CLI: 3.0.99 -> 3.0.106

llvm-tools: 22.1.3 (up to date)
xorriso: 1.5.8.pl01 (up to date)
qemu: 10.2.2 (up to date)
gdb: 17.1 (up to date)

src/Kernel/Kernel.csproj: 3.0.99 -> 3.0.106 (3 pins)

Run cosmos update to apply available updates.
```

The path is the kernel `.csproj` that carries the pins, and the pin count is
how many of its `Cosmos.Sdk` and `Cosmos.*` entries would change.

When an update is available, tell the owner the current and available
versions and which of the CLI, tools and project pins are behind. Keep it
brief, and report it after the build succeeds when a build was run. Don't
apply the update yourself: `cosmos update` rewrites the project's pins, so
it's the owner's decision.

Options:

- `-y` / `--auto`: apply without prompting. Without it, `cosmos update` waits
  for input and fails outside an interactive terminal.
- `--no-project`: update tools and templates but leave project files alone.
- `--version <v>`: move to a specific version that exists on the configured
  feeds.
- `--prerelease`: include prereleases.
- `--project <dir>`: choose the project whose pins are checked or updated,
  defaulting to the current directory.

## 3.0.87 to 3.0.94

An observed upgrade moved from 3.0.87 to 3.0.94, the latest release on
2026-10-15. The docs and pinned package matched then. Names move between
releases; this table is a guide to what an upgrade can involve:

| 3.0.87 | 3.0.94 |
|---|---|
| `Cosmos.Kernel.System.Vfs` (`VfsManager`, `MountFlags`) | `Cosmos.Kernel.System.FileSystem` |
| `Cosmos.Kernel.System.Filesystems.Fat.FatFilesystemType` | `Cosmos.Kernel.System.FileSystem.Fat.FatFileSystemType` |
| `VfsManager.RegisterFilesystem` | `VfsManager.RegisterFileSystem` |
| `Cosmos.Kernel.System.Timer` | `Cosmos.Kernel.System.Timers` |
| `Cosmos.Kernel.HAL.Interfaces.Devices.IBlockDevice` | `Cosmos.Kernel.HAL.Devices.Storage.IBlockDevice` |
| `Network.Config`, `Network.DNS`, `Network.IPv4`, `Network.IPv4.DHCP` | Merged into `Cosmos.Kernel.System.Network` |
| `Cosmos.Kernel.System.Mouse` | `Cosmos.Kernel.System.Input` |
| No `SessionManager` | `Cosmos.Kernel.System.Sessions` |

3.0.94 also added:

- Sessions: virtual consoles (Alt+F1 to F12) and a Telnet server package.
- `DnsClient`, now `IDisposable` because it binds local port 53.
- `IcmpClient` (IPv4 only), a `DnsClient` and ping helper for networking.
- `DhcpClient` registering the DNS server from its lease.

## 3.0.94 to 3.0.99 and 3.0.106

The CLI on this machine is 3.0.99, and projects here pin 3.0.99.
`cosmos update --check` reported 3.0.106 as the latest available release on
2026-12-28. The changes between 3.0.94, 3.0.99 and 3.0.106 haven't been
reviewed for this skill, so check the release notes and the pinned package
before relying on anything new. Use `cosmos update --check` to see what a
given project is behind.

## After an upgrade is agreed

1. Run `cosmos update --check` and agree on the target version with the
   owner.
2. Apply with `cosmos update -y` (or `--version <v>` for a specific release).
3. Build for each architecture the project supports and boot it in QEMU.
4. If names moved, update callers and the tables in this skill's reference
   notes.
