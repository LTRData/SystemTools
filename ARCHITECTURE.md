# SystemTools architecture

Independent system administration, disk, networking and session tools with different platform and privilege requirements.

| Projects | Responsibility |
| --- | --- |
| AppxActivate, waitps, waitwin | Activate packaged applications and wait for existing process/window targets |
| DiskVolumes, GetProductKey | Native volume/installation inspection and offline registry/image inspection |
| ImageMBR2GPT, StripeBlockSwap | Explicit partition-table conversion and block-reordered copying |
| PowerShellFs | Read-only PowerShell provider filesystem with Dokany |
| RecentCleanup, SessionPowerSaver | Background shortcut maintenance and session process suspension/resumption |
| dssearch, ipcalc, telnets | Directory search, IPv4 calculations, TLS loopback forwarding to external telnet client |

Each tool is an independent executable with its own Program.cs (DiskVolumes delegates to DiskVolumes.cs; PowerShellFs has its own filesystem implementation). Shared algorithms belong in Library or DiscUtils, while orchestration and user-facing contracts belong here. PowerShellFs bridges a PowerShell runspace and Dokany; it is not a generic replacement for DiscUtils filesystem adapters. Native dependencies and COM import assemblies are distinct from managed implementation packages.

Data-changing paths are explicit: ImageMBR2GPT replaces partition tables but not boot configuration; StripeBlockSwap requires seekable output and can truncate; RecentCleanup removes shortcuts, not targets; SessionPowerSaver changes actual process state. Verify cancellation, error paths and state restoration. GetProductKey handles sensitive output; never include real keys in reports. telnets uses normal TLS certificate validation and a separate telnet process; it does not negotiate STARTTLS.

Platforms are operation-specific, not inferred from TFMs. AppxActivate and PowerShellFs remain Framework-only. Preserve the existing COM import arrangement and don't conflate reference availability with native runtime availability.
