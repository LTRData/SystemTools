# Building and verifying SystemTools

Use an SDK supporting the declared .NET 11 targets and an IDE/MSBuild supporting SystemTools.slnx. All projects except AppxActivate (net46) and PowerShellFs (net48) declare .NET 10/11; SessionPowerSaver and waitwin use Windows-specific targets. Many also retain .NET Framework; ipcalc and GetProductKey declare netstandard2.1, a compatibility target rather than a runtime. Inspect each project for its exact list. Install the necessary reference assemblies, Windows desktop components and runtime.

```sh
dotnet build ipcalc/ipcalc.csproj -c Release -f net10.0
dotnet build ImageMBR2GPT/ImageMBR2GPT.csproj -c Release -f net10.0
```

On Windows with the Framework reference assemblies:

```powershell
dotnet build PowerShellFs/PowerShellFs.csproj -c Release -f net48
```

Shared Directory.Build.props sets root Release/<framework>/ or Debug/<framework>/ outputs, nullable and language settings and analyzer behavior. Package references commonly float. Record resolved versions and use isolated local packages for upstream changes. Do not assume a modern target without a -windows suffix runs all code on Unix. PowerShellFs also needs Windows PowerShell 5 and a compatible native Dokany installation; RecentCleanup needs the registered Windows Script Host COM component and its checked-in interop reference.

No test project or CI matrix is checked in. Use focused tests or temporary harnesses and safe smoke cases. Verify ipcalc against independent address calculations, partition inspection/conversion on disposable images with independent extent checks, and block swapping against known byte patterns. Test process/window waits and suspend/resume only with controlled test processes in an isolated session; ensure cleanup. Use a local test TLS endpoint with valid/invalid certificates, synthetic LDAP data, and a disposable PowerShell mount. Verify read-only access and unmount cleanup. Never use real product keys or credentials as fixtures. Record OS, framework, dependency versions, command output and unverified paths; build success is not a system-integration test.
