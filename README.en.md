<h1 align="center">MemGuardian.Next</h1>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center">
  <strong>Understand the source of memory pressure before deciding whether to reclaim memory.</strong><br />
  Local memory diagnostics and adaptive Working Set reclamation for Windows 10/11 x64
</p>

<p align="center">
  C# / .NET 8 · Custom WPF Workbench · Optional CLI · No networking or telemetry
</p>

MemGuardian.Next focuses on available physical memory, system Commit, paging activity, kernel pools, and other metrics. It does not misreport a falling Working Set as released Commit; automatic reclamation is off by default in the desktop application.

<details>
  <summary>Contents</summary>

- [Features](#features)
- [Quick Start](#quick-start)
- [Desktop Workbench](#desktop-workbench)
- [Optional CLI](#optional-cli)
- [Diagnostics and Reclamation Strategy](#diagnostics-and-reclamation-strategy)
- [Configuration and Local Data](#configuration-and-local-data)
- [Performance Verification](#performance-verification)
- [Project Structure](#project-structure)
</details>

## Features

| Module | Capabilities |
| --- | --- |
| **Memory diagnostics** | Distinguishes Physical RAM, Available RAM, Working Set, Private Commit, System Commit, Commit Limit, System Cache, Paged/Nonpaged Pool, Pagefile, and paging rates. |
| **Pressure state machine** | Identifies resident-set, Commit, Paging, and Kernel Pool pressure and sustained process/driver growth within configured windows; uses duration confirmation, recovery hysteresis, cooldown, and Backoff. |
| **Visual workbench** | Provides system overview, 15-minute trends, process observation, diagnostic evidence, and policy settings; desktop controls use custom WPF styling. |
| **Controlled reclamation** | Uses documented `EmptyWorkingSet` only after confirming Pressure/Critical and safety-checking candidates; automatic reclamation defaults to off on desktop. |
| **Adaptive feedback** | Compares Available RAM, Working Set, system Commit, and paging activity before and after reclamation; reduces policy score and extends cooldown if results are poor or paging worsens. |
| **Local and private** | Keeps up to 60 minutes of trends in a fixed-capacity ring buffer; no network access, metric uploads, or telemetry. |

Protected processes include foreground applications, applications used within the last 120 seconds, critical Windows processes, the tool itself, the denylist, and processes whose identity or usage history is unknown. Process exits, Access Denied, and unavailable PDH counters follow fault-tolerant handling paths.

## Releases

Download a self-contained Windows x64 archive from [GitHub Releases](https://github.com/xie480/MemGuardian.Next/releases). No additional .NET SDK or Runtime is required:

- `MemGuardian.Next-v0.1.0-win-x64-desktop.zip`: Extract completely and start `MemGuardian.Next.Desktop.exe`. Keep automatic reclamation off initially.
- `MemGuardian.Next-v0.1.0-win-x64-cli.zip`: Extract completely, then run `memguardian.exe --help` in the terminal. Start with read-only diagnostics or `run --dry-run`, then decide whether to enable reclamation.
- `SHA256SUMS.txt`: Archive SHA-256 checksums.

Neither archive requires an installer. Keep all accompanying runtime files. Source code is distributed under the [MIT License](LICENSE); third-party runtimes retain their licenses, listed in [Third-party notices](THIRD_PARTY_NOTICES.md).

## Quick Start

### 1. Prepare the Environment

- Windows 10/11 x64.
- **.NET 8 SDK x64**. The .NET Runtime alone is insufficient: compiled applications need the Runtime, while `dotnet build` and `dotnet test` require the SDK.

Install with WinGet:

```powershell
winget install --id Microsoft.DotNet.SDK.8 --exact
```

Without WinGet, visit the [Microsoft .NET 8 download page](https://dotnet.microsoft.com/download/dotnet/8.0) and select **SDK → Windows → x64**. Reopen the terminal after installation so the updated PATH and SDK detection take effect.

### 2. Verify the SDK

```powershell
dotnet --list-sdks
dotnet --info
```

The SDK list should contain `8.0.xxx` and `dotnet --info` should show `Architecture: x64`. If the SDK list is empty and only `Microsoft.NETCore.App` appears in the runtimes list, install the SDK.

### 3. Build, Test, and Launch

Open PowerShell in the repository root and run:

```powershell
dotnet build -c Release
dotnet test -c Release
dotnet run --project src\MemGuardian.Next.Desktop -c Release
```

For the first run, leave automatic reclamation off and observe system status and diagnostic evidence. To check candidate selection, use CLI `run --dry-run`; it completes diagnosis and candidate evaluation without trimming process Working Sets.

## Desktop Workbench

Configure monitoring, thresholds, and startup under “策略与启动” (Strategy and Startup). Automatic reclamation defaults to off. Enable and save “关闭窗口时继续在托盘后台运行” (Continue running in the tray when closing the window); closing the window then hides it in the tray. Double-click the tray icon to restore the window, or select “退出应用” (Exit application) to stop monitoring and quit.

Publish the desktop application:

```powershell
dotnet publish src/MemGuardian.Next.Desktop -c Release -r win-x64 --self-contained true
```

Output directory:

```text
src\MemGuardian.Next.Desktop\bin\Release\net8.0-windows\win-x64\publish
```

For framework-dependent deployment, replace `--self-contained true` with `false`; the target computer requires .NET 8 Desktop Runtime. Desktop controls use custom WPF `ControlTemplate`. See [Microsoft's WPF styles and templates documentation](https://learn.microsoft.com/dotnet/desktop/wpf/controls/styles-templates-overview).

## Optional CLI

CLI is intended for scripting and advanced users. Run all commands from the repository root:

```powershell
dotnet run --project src/MemGuardian.Next.Cli -- status
dotnet run --project src/MemGuardian.Next.Cli -- top --by working-set
dotnet run --project src/MemGuardian.Next.Cli -- top --by commit
dotnet run --project src/MemGuardian.Next.Cli -- diagnose --duration 60
dotnet run --project src/MemGuardian.Next.Cli -- run --dry-run
dotnet run --project src/MemGuardian.Next.Cli -- run
dotnet run --project src/MemGuardian.Next.Cli -- once
```

`status`, `top`, `diagnose`, and `run --dry-run` do not reclaim memory from processes. CLI `run` / `once` can reclaim memory under safety policy. Start with `run --dry-run` to inspect candidates and rejection reasons. Desktop and CLI share a mutual-exclusion lock to avoid simultaneous reclamation state changes.

## Diagnostics and Reclamation Strategy

### Metric Sources

| Metric | Windows API / Source | Purpose |
| --- | --- | --- |
| Physical RAM, Available RAM | `GlobalMemoryStatusEx` | Determine total physical memory and current availability. |
| Commit, Commit Limit, System Cache, Paged/Nonpaged Pool | `GetPerformanceInfo` | Distinguish system Commit pressure, cache, and kernel pool usage. |
| Working Set, Private Commit | `GetProcessMemoryInfo(PROCESS_MEMORY_COUNTERS_EX)` | Distinguish process resident pages from private committed memory. |
| Page Reads/sec, Pages Input/sec, Pagefile | `PdhAddEnglishCounterW` | Observe paging activity and pagefile counters; unavailable metrics remain unavailable rather than being reported as zero. |
| CPU, I/O, threads, handles, user, Session, foreground and recent usage | Win32 process APIs and foreground-window APIs | Exclude active or protected processes; rank candidates. |

### Reclamation Conditions and Protection

Candidates must belong to the current user and Session, not be foreground processes, have known recent usage history and meet idle time requirements, satisfy Working Set, CPU, and I/O thresholds, and not be on the denylist or in their cooldown period.

- At most **2 processes** per round.
- Global cooldown of at least **5 minutes**, and no repeated operation on the same process within **15 minutes**.
- Recent usage protection of at least **120 seconds** and minimum candidate Working Set of **256 MiB**.
- Uses only documented `EmptyWorkingSet`, not undocumented `NtSetSystemInformation`, and does not forcibly purge the standby list.

`EmptyWorkingSet` attempts to remove resident process pages but does not guarantee lower Private Commit. If Working Set falls significantly while Commit remains roughly stable, the tool reports only resident-page reclamation. When Available RAM does not increase significantly, paging worsens, or paging metrics are unavailable, the policy score is reduced and a longer cooldown / Backoff applies.

## Configuration and Local Data

Settings and runtime state are stored under `%LOCALAPPDATA%\MemGuardian.Next`:

| File | Contents |
| --- | --- |
| `desktop.json` | Desktop monitoring, automatic reclamation, tray, and startup preferences. |
| `settings.json` | Diagnostic thresholds and reclamation policy parameters. |
| `state.json` | Trend samples, controller state, and the latest 32 before-and-after reclamation measurements. |

Trend data uses a fixed-capacity ring buffer; files are saved through temporary files and atomic replacement. The policy interface adjusts pressure thresholds, sampling intervals, leak windows, CPU/I/O limits, idle duration, cooldown, feedback delay, leak growth thresholds, and denylist. The application enforces safety minima: global cooldown of 5 minutes, process cooldown of 15 minutes, recent usage protection of 120 seconds, and at most two targets per round.

Startup writes only the current user's `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` entry, without creating a service or scheduled task or requiring administrator permissions. Windows may delay this entry; see [Microsoft's Run / RunOnce documentation](https://learn.microsoft.com/windows/win32/setupapi/run-and-runonce-registry-keys).

## Performance Verification

Automated tests cover diagnostic and policy rules but do not prove improved responsiveness on real computers. There are currently no representative Windows user-workload measurements of stuttering, CPU usage, or page faults.

Compare these metrics with automatic reclamation disabled and enabled on **the same device and workload**:

- Available RAM and system Commit.
- Target process Working Set and Private Commit.
- Page Reads/sec, Pages Input/sec, and Hard Faults/sec.
- Target application interaction latency percentiles.

Record data at least before pressure emerges, before and after candidate reclamation, and during cooldown. If paging or interaction latency consistently worsens, disable automatic reclamation and preserve Backoff records. Do not judge effectiveness solely from Working Set or Task Manager percentages.

## Project Structure

```text
src/MemGuardian.Next.Core       Diagnostics, state machine, candidate policy, and feedback model
src/MemGuardian.Next.Windows    Win32 / PDH adapters, local state, Working Set reclamation
src/MemGuardian.Next.Cli        CLI entry point
src/MemGuardian.Next.Desktop    WPF workbench, tray, startup, and background monitoring
tests/MemGuardian.Next.Tests    Diagnostics, policy, reclamation feedback, configuration, and API smoke tests
doc/memguardian                Architecture decisions, implementation, and verification records
```
