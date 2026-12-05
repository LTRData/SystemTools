# SystemTools agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md](CONTRIBUTING.md). Independent system administration, disk, networking and session tools with different platform and privilege requirements.

- Preserve each tool's CLI and output/exit conventions; a positive result may be a PID, count or index rather than an error. Do not impose shared CLI behavior.
- Keep disk, partition, filesystem and native I/O algorithms in their appropriate DiscUtils/Library dependencies. ImageMBR2GPT changes a partition table in place only after confirmation; it does not migrate boot files. Preserve partition extents, explicit destructive actions, and error behavior. StripeBlockSwap requires seekable output; verify byte positions and truncation.
- Preserve platform and privilege boundaries. Windows APIs, COM, CIM, LDAP, UI Automation and session suspension require actual platform support. Never test on production hosts, real data disks, directories or user sessions; use synthetic data and disposable VMs.
- PowerShellFs is a read-only mount of PowerShell provider data using Windows PowerShell 5 and Dokany; do not invent write support, change the mount default or replace the runspace/API layer without maintainer agreement.
- Preserve the intentional generated RecentCleanup/Interop.IWshRuntimeLibrary.dll reference. It is an import assembly compatible with both .NET Framework and modern .NET builds, not the underlying COM server. Do not replace it automatically with COMReference or regenerate it simply because a newer SDK is installed.
- Keep certificate validation in telnets; preserve the distinction between immediate TLS and STARTTLS, external client lifecycle and loopback forwarding. Review cancellation, resource lifetime and process/window selection; avoid logging credentials, product keys or private directory data.
- Preserve target frameworks, conditional platform code, warning/nullability conventions and existing dependencies. Verify relevant builds and runtime behavior; report actual results and untested environments. Do not change publishing/signing or merge PRs without authorization.
