---
name: cosmos-gen3
description: Cosmos gen3 workflow, patterns, and anti-patterns for writing, building, running, and debugging a C# kernel with NativeAOT, Limine, and x64 or ARM64, covering the cosmos CLI, checking for CLI and project pin updates, pinned API checks, the kernel lifecycle, stopping and panicking, execution contexts, serial logging, timers, the VFS and FAT, networking, feature switches, ahead-of-time compiler limits, plugs, and version differences between Cosmos releases. Use this whenever Cosmos or Cosmos.Kernel APIs come up, including writing, editing, reviewing, or explaining kernel code; changing or reviewing kernel .csproj files, Cosmos.Sdk, or Cosmos.* package references; building, running, or debugging a kernel with `cosmos build`, `cosmos run`, or QEMU; fixing build or boot failures such as missing `Cosmos.Kernel.*` APIs, `COSMOS0001` to `COSMOS0003` warnings, panics, or a kernel that stops with no console output; checking whether a Cosmos update is available; or answering questions about what Cosmos supports, even if nobody says "Cosmos gen3".
---

# Cosmos gen3

Cosmos gen3 compiles a C# kernel with .NET NativeAOT and the Cosmos IL patcher, boots it
with Limine on UEFI, and targets x64 and ARM64. The documentation lives at
<https://cosmosos.github.io/>. Gen3 is new, so the docs are still rough in places.

These are defaults. When one disagrees with the project's existing conventions, its
`AGENTS.md`, or other instructions, follow the project and mention the tension briefly.
The project's rules decide when a failure is fatal for that kernel.

Most sections pair a **pattern** with the **anti-pattern** it replaces. An anti-pattern is
something that may compile against another Cosmos release, on the host, or for one
architecture, and then fails or misbehaves in this kernel.

Two references hold detail this file only summarizes:

- [references/reference.md](references/reference.md): CLI options, boot phases, subsystem
  APIs and their limitations, plugs, and testing. Read the relevant section when a task
  goes beyond what this file covers.
- [references/versions.md](references/versions.md): how to tell Cosmos CLI, tool, package
  pin, and docs versions apart, how to check for updates, and the renames between
  releases. Read it when an API may be newer than the project's pin or when checking for
  updates.

## Workflow

### Check the toolchain, pin, and updates first

- Run `cosmos --version` and `cosmos update --check` in the project folder.
  `cosmos update --check` reports available updates to the CLI, tools, and the project's
  `Cosmos.Sdk` and `Cosmos.*` pins without installing anything. `cosmos check` reports
  the .NET SDK and bundled tools, but not pin updates, and in 3.0.99 it printed no CLI
  update even when one was available.
- When an update is available, say so in your report and give the versions, for example
  "Cosmos CLI 3.0.99 -> 3.0.106 and the project's 3 pins 3.0.99 -> 3.0.106". Say it
  after the build succeeds when you ran one. Don't apply it: `cosmos update` rewrites the
  project's pins and is the owner's decision. `cosmos update -y` applies without
  prompting, which otherwise fails outside an interactive terminal.
- Read the kernel `.csproj`: `Sdk="Cosmos.Sdk/<version>"`, the `Cosmos.*` package
  references, `CosmosKernelClass`, feature switches, `CosmosDriverExclude` and
  `CosmosDriverInclude`, and any `<NoWarn>` for experimental APIs. Check the project's
  `AGENTS.md` too, since it may tighten these rules.
- Before using an API from the docs, confirm it exists in the pinned version. The build
  is the quickest check. To browse, list the package's types with `ilspycmd -l c` on the
  DLL under
  `~/.nuget/packages/cosmos.kernel.system/<version>/runtimes/linux-x64/lib/net10.0/`.
  `Cosmos.Kernel.System` ships no XML doc file.
- When the docs and the package disagree, the package wins. Say so when you report back.
- Don't bump the Cosmos version as a side effect. `cosmos update` inside a project
  rewrites its pins; that's a change of its own, and the owner decides.

### Before changing code

- Read the code around the change and match its style and its project's failure rules.
- Ask when a design decision is open, such as whether a step is critical or optional, or
  whether an abstraction earns its keep. Expect first drafts of names to change.
- Match the project's kernel structure. If it keeps kernel-free code in separate
  projects, put parsing, formatting, and validation there so it builds and tests on the
  host, and keep kernel code dependent on hardware.

### Reviewing a kernel change

Beyond correctness, look for:

- New APIs or names that belong to a newer Cosmos release than the project's pin.
  Check the docs against [references/versions.md](references/versions.md) and the package.
- Reflection, `dynamic`, `Assembly.Load`, string `Type.GetType`, `MakeGenericType`, or
  `MakeGenericMethod`, which NativeAOT/ILC doesn't support.
- Allocation, locks, blocking calls, or exceptions that can escape on interrupt, timer
  callback, GC, or scheduler paths.
- An exception that can leave `BeforeRun()` or `Run()`, since `Start()` catches nothing.
- `Run()` looping internally, missing `base.OnBoot()` when `Console` is used, a single
  `Power.Halt()` expected to stay halted, or a panic that doesn't halt in a loop.
- A changed feature switch, driver include/exclude list, or `<NoWarn>` without saying
  why, especially experimental APIs (`COSMOS0001` to `COSMOS0003`).
- Plugs added without need, missing `[PlugMember]`, or not flagged as tied to the Cosmos
  version.
- Filesystem or network calls that skip the checks described below, and assumptions that
  only hold on x64 or only when hardware is present.

### Larger changes

Break a change that spans many files or systems into named, sequential phases, starting
with scaffolding. Leave the project building and booting after each phase. If the project
has its own process for this, follow that instead.

## Design

- Try changes on a real boot early, and rebuild the clumsy parts rather than patching
  around them.
- Apply Occam's razor: don't add language features, abstractions, or driver machinery
  beyond what the problem needs.
- A method or subsystem should do one thing well. Keep kernel-free logic separate from
  hardware-dependent code.
- Keep the kernel class a thin entry point: it wires boot steps to Cosmos and decides how
  a failure ends the machine, and leaves sequencing, parsing, formatting, and validation
  to kernel-free code in a separate project.
- There is no host process underneath a kernel. Design failures to be reported and
  handled where they happen, and keep the system up where the project's rules allow it.
- Supporting both x64 and ARM64 can force extra branches and fallbacks. That complexity
  is the cost of the constraint, not a failure of the razor.

**Pattern:** put boot steps and the rule for critical versus optional failures in a
kernel-free project, so the rule builds and tests on the host; the kernel class supplies
the Cosmos-specific steps and the panic. Put version formatting, shell parsing, and file
formats there too.

**Anti-pattern:** growing `BeforeRun()` and `Run()` into long procedural blocks that mix
hardware calls, ordering, failure policy, and formatting, where nothing can be tested
without booting.

## Versions, Toolchain, and Updates

Several things carry a version, and they fail differently:

| Setting | Controls | When it's wrong |
| --- | --- | --- |
| `cosmos` CLI | Commands, build and run flags, tool updates | Unsupported flags or behavior, or a missing update check |
| Tools in `~/.cosmos/tools/` | Clang, LLD, xorriso, QEMU, GDB | `cosmos check` reports a missing tool; look in `~/.cosmos/tools/` before concluding it's absent |
| `Cosmos.Sdk` in `.csproj` | The build pipeline and MSBuild targets | Build or target errors against the pinned SDK |
| `Cosmos.*` package pins | Kernel APIs and runtime assembly versions | Compile errors when names moved or were added later |
| Docs at cosmosos.github.io | The latest release, not the pin | An API from the docs is missing from the project |

**Pattern:** confirm an API against the pinned package or a build before using it, and
report available updates without applying them.

**Anti-pattern:** copying an API name from the latest docs into a project pinned to an
older release. Names move between releases, and the upgrade can require renames; see
[references/versions.md](references/versions.md). **Anti-pattern:** running
`cosmos update` as a side effect of another task, or claiming the project is up to date
after running only `cosmos check`.

## Lifecycle and Failure

`Sys.Kernel.Start()` enables interrupts, runs the driver stage, then calls `OnBoot()`,
`BeforeRun()` once, `Run()` in a loop until `Stop()`, `AfterRun()` once, and halts the
CPU forever. A kernel never exits.

**Pattern:** model boot as an ordered list of named steps, each marked critical or
optional and returning `null` on success or a reason string on failure. Run the steps in
a kernel-free sequence function that catches exceptions at each step's edge and turns
them into that reason, reports an optional failure and carries on, and stops at the first
critical failure without running later steps. The kernel class supplies only the
Cosmos-specific steps and turns a critical failure into a panic.

**Pattern:** catch at the `BeforeRun()` and `Run()` boundaries, log what failed, and
continue or halt according to the project's rules.

**Anti-pattern:** letting an exception leave `BeforeRun()` or `Run()`. `Start()` catches
nothing, so the kernel goes down with no report on screen; only the serial log may show
how far it got. `Run()` is called again as soon as it returns, so don't loop inside it.

**Anti-pattern:** leaving a step's failure policy inline in `BeforeRun()`, where a thrown
exception skips the report and an optional failure either kills the boot or is ignored
with no line saying which step was skipped.

**Pattern:** call `base.OnBoot()` so `KernelConsole` is set up for `Console`. Drop it only
when booting headless on purpose, and use `Log` for output then.

**Anti-pattern:** calling `Console` without `base.OnBoot()`, or in a headless boot.
There's no graphics console to write to.

**Pattern:** stop a kernel with `Stop()`, which ends the `Run()` loop, runs `AfterRun()`,
and halts. To halt for good, call `Power.Halt()` in a loop: `while (true) {
Power.Halt(); }`.

**Anti-pattern:** a single `Power.Halt()` expected to park the CPU forever. It returns on
the next interrupt. **Anti-pattern:** `while (true) { }` busy spinning instead of halting.
`Power.Reboot()` and `Power.Shutdown()` don't return.

Cosmos's own `Cosmos.Kernel.Core.Panic.Halt` is internal. A kernel writes its own panic:
a dedicated type marked `[DoesNotReturn]`, used only by boot, that logs the version, the
failed step, and the reason to serial and the console, then halts in a `Power.Halt()`
loop.

Cosmos's guidance on choosing a failure path:

| Situation | Do |
| --- | --- |
| Hardware failure or corrupted state | Panic |
| Invalid API usage | Throw a specific exception, using the throw helpers with `nameof` |
| A feature compiled out, in a member that acts | Throw `InvalidOperationException` naming the switch |
| A feature compiled out, in a member that answers | Return `0`, `null`, `false`, or empty |
| A user-facing error in a shell | Catch, and print the error |

- Exceptions work and are catchable, including the standard `System.IO` ones.
- Validate input and report failures explicitly. Don't return a success-shaped value that
  hides one.
- Check the project's own rules (`AGENTS.md`) too. They decide when a failure is fatal
  for that kernel, and often whether a boot step is critical or optional.

## Execution Contexts

- Interrupt context includes `TimerManager` callbacks and interrupt handlers. Code there
  must not block, allocate, take a lock, or let an exception escape. An escaped exception
  halts the kernel.
- Work that needs any of that goes on a thread: `AlarmManager` for delayed or recurring
  work, which needs the scheduler. Never call `AlarmManager` from a timer callback; it
  hangs.
- Exceptions are heap allocated, so don't throw on interrupt, GC, or scheduler paths.
- The scheduler runs on one CPU. Sockets aren't safe to use from two threads.

**Pattern:** keep interrupt and timer callbacks short and nonthrowing, and move anything
that blocks, allocates, or locks to a thread or `AlarmManager`.

**Anti-pattern:** taking a lock or calling an allocating BCL method inside a
`TimerManager` callback. **Anti-pattern:** scheduling from `AlarmManager` on an interrupt
path.

## Ahead-of-Time Compiler Limits

- Forbidden: `System.Reflection.Emit`, `dynamic`, `Assembly.Load`, `Type.GetType` with a
  string, `MakeGenericType`, and `MakeGenericMethod`.
- Use with care: generic virtual methods, and LINQ on hot paths (it allocates iterators
  and closures).
- Only part of the BCL works. Core types, collections, `Math`, `Console`, `DateTime`,
  `Random`, `System.IO`, and sockets are plugged. Check the docs or try a build before
  relying on anything else, and say when you couldn't confirm something works.

**Pattern:** prefer simple types, `Span<T>`, and explicit control flow, and build to
confirm an API is supported.

**Anti-pattern:** reflection or runtime code generation to avoid writing concrete types.
**Anti-pattern:** adding LINQ or generic virtual calls to hot kernel paths without
checking what the compiler emits.

## Logging and Diagnosis

- `Log` in `Cosmos.Kernel.System.Diagnostics` writes straight to the serial port: COM1 on
  x64, PL011 on ARM64. `cosmos run` shows it in the terminal. It works from the first
  line of `BeforeRun()` and after a crash has taken the screen.
- `Console` needs graphics, repaints on every write, and allocates. Use it only after
  `base.OnBoot()` when a screen is expected.
- Use `Log.WriteString(text + "\n")` and the typed `WriteNumber` and `WriteHex`
  overloads. There is no `WriteLine`. `Log.Write(params ...)` boxes numbers.
- `CosmosEnableUART=false` silences `Log` without errors. Calls succeed, but output goes
  nowhere.
- When a kernel doesn't come up, read the serial log first. Each boot phase logs a
  `[KMAIN]`, `[KERNEL]`, or `[Kernel]` line, so the last line shows how far it got.
- A `global using Sys = Cosmos.Kernel.System;` alias keeps `Sys.Kernel`, `Sys.Timers`,
  and `Sys.Power` short, and `global using Cosmos.Kernel.System.Diagnostics;` brings in
  `Log`.

**Pattern:** wrap `Log` in one kernel logger that writes each line to serial first, with
a fixed prefix so the kernel's lines are distinguishable from Cosmos's own, then to the
console. Split multiline messages so every line gets the prefix. Writing serial first
means the log survives a broken console. A command's output belongs on the console alone.

**Pattern:** log boot progress and failure reasons through the logger, and print the
serial log (or its last lines) when reporting a boot problem.

**Anti-pattern:** using `Console` as the only diagnostic in early boot or after a crash.
**Anti-pattern:** `Log.WriteLine`, which doesn't exist, or `Log.Write` with boxed numbers
on a hot path. **Anti-pattern:** scattering raw `Log.WriteString` calls with no prefix or
no newline, so kernel lines run into Cosmos's own.

## Timers

| | `TimerManager` | `AlarmManager` |
| --- | --- | --- |
| Callback runs in | Interrupt context | A kernel thread |
| Callback may block, allocate or lock | No | Yes |
| Schedule from | Anywhere | Thread context only |
| Needs the scheduler | No | Yes |
| Returns | `SoftwareTimer?` | `ulong` id, 0 on failure |

- `TimerManager.Wait(ms)` blocks. It throws `InvalidOperationException` when the timer is
  compiled out.
- `TimerManager.IsEnabled` is the compile-time question, `IsInitialized` the runtime one.
  `Frequency` sets the tick rate, and out-of-range values throw.
- A timer callback must not let an exception escape: nothing catches it, and the kernel
  halts. Calling `AlarmManager` from a timer callback hangs.

**Pattern:** use `TimerManager` for short, nonblocking callbacks, and `AlarmManager` from
thread context for delayed or recurring work that needs to block or allocate.

**Anti-pattern:** blocking, allocating, locking, or calling `AlarmManager` from a
`TimerManager` callback.

## Filesystem

- Standard `System.IO` (`File`, `Directory`, `FileStream`, readers and writers) works
  over a Unix-style VFS. Paths look like `/mnt/file.txt`.
- FAT12/16/32 with formatting; MBR, GPT, and EBR partitioning. An ext2 driver exists but
  is only tested on the host.
- Set up by registering a filesystem type under a name, then mounting a partition (or an
  injected `IBlockDevice` with an empty source) at a mount point. Every setup call
  returns `bool`.
- `/` is a read-only virtual root that lists the mount points.
- `StorageManager.Partitions` is empty when no disk is attached; check `Count` before
  indexing. Prefer the `Partition` overload of `TryMount` to indexing strings.
- Formatting is refused while mounted.
- Errors are the standard `System.IO` exceptions and are catchable. With nothing mounted,
  access fails with exceptions, never a kernel fault.
- Limits: no symlinks or hard links, timestamps not persisted, `DriveInfo` not wired up
  (use `VfsManager.TryStatFs`).
- The docs warn against testing filesystem code on real hardware.
- `IBlockDevice` contract (from the HAL XML docs): `ReadBlock`, `WriteBlock`, and `Flush`
  throw on failure, including out-of-range requests. A normal return means the operation
  completed.

**Pattern:** check each `bool` setup call and report which failed, check
`StorageManager.Partitions.Count`, and make a custom `IBlockDevice` throw on out-of-range
or failed operations.

**Anti-pattern:** ignoring `bool` results from registration or mounting, indexing
partition lists without checking `Count`, or testing filesystem code on real hardware.
**Anti-pattern:** expecting symlinks, persisted timestamps, or `DriveInfo` to work.
**Anti-pattern:** formatting a mounted volume.

## Network

- Protocols: ARP, IPv4, link-local IPv6, UDP, TCP, DHCP, and DNS. No TLS, so no HTTPS.
- NICs: Intel E1000E (also binds e1000) and virtio-net.
- `NetworkManager.DeviceCount`, `Name`, `MacAddress`, `LinkUp`, and `Ready` describe the
  primary adapter. `NetworkManager.Primary` is a `NetworkAdapter` struct, a handle that
  may name nothing (`IsValid`).
- `DhcpClient.SendDiscoverPacket()` returns the elapsed milliseconds, or `-1` on timeout,
  and applies the configuration. It also registers the DNS server the lease gives.
- Manual setup: `IPConfig.Enable(address, mask, gateway)`.
- Standard `TcpClient`, `TcpListener`, `NetworkStream`, and
  `System.Net.Sockets.UdpClient` work. Cosmos has its own `UdpClient`, so name the .NET
  one in full when both namespaces are imported.
- DNS: register a server with `DnsConfig.Add`, then use `Dns` (A records only) or
  `DnsClient`. In 3.0.94, `DnsClient` is `IDisposable` (it binds local port 53):
  `Connect(server)`, `SendQuery(name)`, then `Receive(timeoutMs)`, which polls in 10 ms
  steps and returns `null` on no answer.
- Ping (3.0.94): `IcmpClient`, `IDisposable`: `Connect(address)`, `SendEcho(id,
  sequence)`, then `Receive(ref EndPoint, timeoutMs)`, which returns the elapsed
  milliseconds in 10 ms steps, or `-1`. IPv4 only. Its raw-packet `Send` and
  `ReceivePacket` are experimental (`COSMOS0002`). `EndPoint` clashes with
  `System.Net.EndPoint` when both namespaces are imported, so name Cosmos's in full.
- ARP: a packet to a local address nobody answers waits in `IPv4OutgoingBuffer` for up
  to 10,000 tries (several seconds), before any receive timeout starts, then logs
  `ARP timeout`. It's bounded, but by a count rather than a time.
- QEMU user networking: guest on `10.0.2.0/24`, host at `10.0.2.2`, built-in DHCP.
- Limits: the TCP stack doesn't retransmit, there's no half-close, and sockets aren't
  safe across threads.

**Pattern:** check `NetworkManager.DeviceCount > 0` before touching
`NetworkManager.Primary`, check `SendDiscoverPacket()` for `-1`, and test without a NIC
using `cosmos run --nic none`.

**Anti-pattern:** using `NetworkManager.Primary` before checking for a device, or
assuming a NIC is present because the code built. **Anti-pattern:** expecting TLS,
retransmission, or half-close. **Anti-pattern:** sharing a socket across threads or
bounding a wait only with a receive timeout while an unanswered ARP request can still
delay it.

## Input, Display, and Other Subsystems

- `Console.ReadLine()` includes a line editor (arrows, Home/End, Backspace/Delete).
  PS/2, USB, and virtio keyboards work, with layouts including German, Spanish, Turkish,
  French, and British.
- `Canvas` draws on the primary display. Graphics are 32-bit colour only, with BMP and
  PNG images, TrueType fonts, and CPU-drawn 2D.
- Sessions (3.0.94 and later) provide virtual consoles (Alt+F1 to F12) and a Telnet
  server package.
- Audio supports Intel HD Audio playback.

**Pattern:** target 32-bit colour and CPU-drawn `Canvas` APIs when drawing, and check the
keyboard and mouse flags on `cosmos run` for the architecture under test.

**Anti-pattern:** assuming hardware-accelerated 3D or a colour depth other than 32-bit.

## Feature Switches and Drivers

- Subsystems are switched in the `.csproj` through `CosmosEnableInterrupts`,
  `CosmosEnablePCI`, `CosmosEnableTimer`, `CosmosEnableKeyboard`, `CosmosEnableMouse`,
  `CosmosEnableNetwork`, `CosmosEnableStorage`, `CosmosEnableGraphics`,
  `CosmosEnableScheduler`, `CosmosEnableUsb` (on when keyboard, mouse, or storage is),
  `CosmosEnableAudio`, and `CosmosEnableUART`, all `true` by default. A switched-off
  subsystem is compiled out, and its API returns empty values or throws
  `InvalidOperationException`. `KernelFeatures` answers the question in code.
- `<CosmosDriverExclude Include="Full.Type.Name" />` drops a shipped driver;
  `<CosmosDriverInclude ... />` opts one in.
- Experimental APIs need an explicit `<NoWarn>`: `COSMOS0001` (scheduler policy),
  `COSMOS0002` (packet crafting), and `COSMOS0003` (driver kit). They carry no
  compatibility promise, so treat them as a judgment call to raise with the owner, not a
  default.

**Pattern:** decide which subsystems the kernel needs, check `KernelFeatures`, and keep
switches and driver lists in the kernel `.csproj` where the owner can review them.

**Anti-pattern:** suppressing `COSMOS0001` to `COSMOS0003` by default, or calling a
compiled-out subsystem and assuming it works.

## Plugs

Plugs replace BCL or runtime members at IL level: `[Plug(typeof(T))]` on a static class,
and `[PlugMember]` on every replacing member. Instance members take the instance as the
first parameter (`aThis`). A member missing `[PlugMember]` silently patches nothing.

**Pattern:** reach for a plug only when no Cosmos API covers the need, make every
replacing member `[PlugMember]`, and flag it, since plugs are tied closely to the Cosmos
version.

**Anti-pattern:** reaching for a plug before checking the Cosmos API, leaving off
`[PlugMember]`, or adding a plug without saying it depends on the Cosmos version.

## Tests

- Kernel code has no ordinary host unit tests; it's checked by booting. Cosmos's own test
  kernels use `Cosmos.TestRunner.Framework`: tests run in `BeforeRun()` through
  `TestRunner.Run(name, action)` with an `Assert` class that records failures without
  exceptions, then `Stop()`. Results go out over serial. It isn't confirmed whether that
  framework ships as a package usable outside the Cosmos repository.
- Keep logic that doesn't need hardware in kernel-free code and test it on the host when
  the project separates it. Host tests don't prove the kernel boots.
- For a boot-step sequence, host-test that steps run in order, an optional failure is
  reported and later steps still run, a critical failure stops later steps, and a step
  that throws is treated as a failure with its exception type and message.
- Test the no-network path with `cosmos run --nic none` and the normal path with a NIC.
- Build and boot each architecture the project supports when a change is
  architecture-sensitive, and expect some x64-only behavior (x87 FPU math, PS/2).

**Pattern:** boot the kernel in QEMU, read the serial log, and use a fresh disk image for
each filesystem test.

**Anti-pattern:** treating a passing build as proof that the kernel boots or that the
change works. **Anti-pattern:** putting many independent checks in one `TestRunner.Run`
action, where the first failure hides the rest. **Anti-pattern:** testing filesystem
code on real hardware.

## Verifying

A build proves the types line up and the kernel compiles. It doesn't show the kernel
boots or does what was asked.

1. Run `cosmos check` before building. Run `cosmos build -p <project> [-a x64|arm64] [-c
   Debug|Release] [-v]`; `--all` builds every architecture. Read the warnings.
2. Run the kernel when the change affects boot or runtime behavior: `cosmos run -p
   <project> [-a arch]`, with `--headless` for serial only. Read the serial log, using the
   last `[KMAIN]`, `[KERNEL]`, or `[Kernel]` line to see how far boot got.
3. Test the paths the change affects: `--nic none` for the no-network path, `--disk
   image[,ahci|nvme|usb|virtio-blk]` for filesystem work, `--hostfwd tcp::H->G` for host
   forwarding.
4. Build and boot ARM64 as well as x64 when the change is architecture-sensitive. Some
   features are x64 only, and ARM64 networking needs a NIC attached explicitly. On a Mac,
   Cosmos 3.0.99's bundled ARM64 QEMU is unsigned and macOS blocks it at launch; a QEMU
   from Homebrew boots the image with the options `cosmos run` prints.
5. Run host tests for kernel-free code if the project has them. Don't report them as
   kernel verification.
6. Run `cosmos update --check` and say when a newer CLI, tool, or project pin version is
   available, without applying it.
7. Report what was checked, the CLI version, package pins, architecture, and what wasn't,
   such as a boot you couldn't run or an architecture you didn't build.

## Symptoms

Messages are from Cosmos 3.0.99 unless marked; other releases word some differently.

| Symptom | Cause and fix |
| --- | --- |
| Build error mentioning `COSMOS0001`, `COSMOS0002`, or `COSMOS0003` | An experimental API is used without `<NoWarn>`. Confirm with the owner; don't suppress by default. |
| `Cosmos.Kernel.System.Vfs`, `VfsManager.RegisterFilesystem`, or another old name isn't found | Names from 3.0.87 changed in 3.0.94. Check the pin and [references/versions.md](references/versions.md). |
| `CS0117` or a missing `Cosmos.Kernel.*` API from the docs | Stuff from a newer release than the pin. Confirm in the package DLL; use the pinned API or discuss an upgrade. |
| `Cosmos.Kernel.Core.Panic.Halt` is inaccessible | It's internal to Cosmos. Write your own panic on `Log` and a `Power.Halt()` loop. |
| Kernel boots but stops with no report on screen | An exception left `BeforeRun()` or `Run()`; `Start()` catches nothing. Read the serial log, and catch at those boundaries. |
| Serial log ends at a `[KMAIN]`, `[KERNEL]`, or `[Kernel]` line | Boot stopped in that phase. Use the last marker to narrow the cause, then check the serial log and feature switches. |
| Serial log is empty although the kernel runs | `CosmosEnableUART=false` silences `Log`, or boot is before serial init. Check the switch. |
| `Log.WriteLine` doesn't exist | Cosmos `Log` has no `WriteLine`. Use `Log.WriteString(text + "\n")` or the typed number/hex overloads. |
| `Console` shows nothing or fails early | `base.OnBoot()` wasn't called, setting up `KernelConsole`, or the boot is headless. Call `base.OnBoot()` or use `Log`. |
| `Run()` repeats forever or its code runs twice | `Run()` is called again as soon as it returns, until `Stop()`. Don't loop inside it. |
| `Power.Halt()` returns and the CPU spins | `Power.Halt()` returns on the next interrupt. Call it in a loop. |
| Calling `AlarmManager` from a timer callback hangs | `AlarmManager` can't be scheduled from interrupt context. Schedule it from a thread. |
| Kernel halts from a timer callback or interrupt handler | An exception escaped, or the code blocked, allocated, or locked. Keep callbacks short and nonthrowing. |
| ILC or build fails on `System.Reflection.Emit`, `dynamic`, `Assembly.Load`, `MakeGenericType`, or `MakeGenericMethod` | Not supported by NativeAOT. Use concrete types and direct calls. |
| `InvalidOperationException` naming a feature switch | The subsystem was compiled out with `CosmosEnable...=false`. Enable it or guard the call with `KernelFeatures`. |
| A plug compiles but the target member behaves unchanged | A replacing member is missing `[PlugMember]`. Add it to every replacing member. |
| `NetworkManager.Primary` has no device or networking fails with no NIC | Check `DeviceCount > 0`; attach a NIC or boot with one. ARM64 needs it attached explicitly. |
| `DhcpClient.SendDiscoverPacket()` returns `-1` | DHCP timed out. Check the NIC, link, and QEMU networking; `--nic none` has no DHCP. |
| `UdpClient` or `EndPoint` is ambiguous | Cosmos has its own `UdpClient` and `EndPoint` in imported namespaces. Name `System.Net.Sockets.UdpClient` or Cosmos's type in full. |
| `DnsClient` can't bind or keeps port 53 open | In 3.0.94 and later it's `IDisposable` and binds local port 53. Dispose it after use. |
| Network request waits several seconds before timing out | An unanswered ARP request waits up to 10,000 tries in `IPv4OutgoingBuffer`, then logs `ARP timeout`. Bound the whole operation. |
| `File` or `Directory` throws when no disk is attached | With nothing mounted, access fails with standard `System.IO` exceptions. Check `StorageManager.Partitions.Count` and mount first. |
| Filesystem setup returns `false` | Register a filesystem type, then mount. Every setup call returns `bool`; report which failed. |
| Formatting a filesystem fails | Formatting is refused while mounted. Unmount first. |
| `DriveInfo` reports nothing useful | `DriveInfo` isn't wired up. Use `VfsManager.TryStatFs`. |
| Builds and runs on x64, fails or lacks features on ARM64 | Some features are x64 only (x87 FPU math, PS/2), and ARM64 wants its NIC, keyboard, and mouse attached explicitly. Test both. |
| `cosmos check` looks fine but the project is behind | `cosmos check` doesn't report pin updates, and in 3.0.99 didn't print a CLI update. Run `cosmos update --check`. |
| `cosmos update` prompts or fails in a noninteractive terminal | Without `-y` it waits for input. Use `cosmos update -y` only once an upgrade is agreed. |
