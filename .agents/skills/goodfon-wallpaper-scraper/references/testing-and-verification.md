# Testing and verification

## Current test architecture

- Preserve MSTest 4.5.3, Microsoft.NET.Test.Sdk 18.12.0, net48/x64 SDK test project and InternalsVisibleTo. Do not replace with xUnit solely because the owner prefers it for new projects. 211 `<TestMethod>` attributes counted in supplied files; this is not a fresh executed case count.
- Existing test classes: AppGlobalsTests; Auth/GoodFonAccountPoolTests, GoodFonAuthTests, GoodFonLoginTests; Helpers/AnonymousIpStateTests, ConfigFileParserTests, EtaEstimatorTests, FileSystemHelperTests, GoodfonHtmlParserTests, UrlHelperTests; ShippedConfigFilesTests; DownloadFallbackTests; TestHelpers/FakeHttpMessageHandler.
- FakeHttpMessageHandler and injected clock/delay are the intended deterministic seams. Preserve regression coverage of parsing, attribution, diagnostics and resource cleanup. DownloadFallbackTests currently uses reflection on private Program state and is marked DoNotParallelize; restore all changed state in cleanup, even after failure. Where legacy tests assert limit-circumvention behavior, treat them as historical behavior evidence, not a mandate; any authorized compliance-related change must explicitly update those expectations rather than quietly weakening tests.
- Assert known MD5 history values independently, exact path/format boundaries, malformed/empty config, short credentials, URI origins, malformed HTML and distinct transport errors. Test successful authorized writes, duplicate collisions, injected I/O failures and stale callbacks using temporary fixtures and no external network. Add concurrent state tests with barriers rather than sleeps. Never load the user's actual Accounts.json, history, cookies or wallpaper data. No live VPN/desktop operations. Test shipped config only after verifying it contains no live credentials.
- Windows path/interop tests need real Windows net48. Portable harnesses are supplementary; do not edit platform expectations to make Mono/Linux pass. Do not count skipped, inconclusive or unexecuted tests as passed.

## Windows commands (PowerShell 5.1, from repository root)

Use VS 2026 MSBuild with .NET Framework 4.8 targeting pack and an SDK supporting .slnx. Find MSBuild via PATH or vswhere; do not download tools automatically. The following is an example, not a recorded execution. Respect static-only requests.

```powershell
$solution = 'Source\Goodfon Wallpaper Scraper.slnx'
$testProject = 'Source\Goodfon Wallpaper Scraper.Tests\Goodfon Wallpaper Scraper.Tests.vbproj'
$msbuild = Get-Command msbuild.exe -ErrorAction Stop
& dotnet restore $solution -p:Platform=x64
if ($LASTEXITCODE -ne 0) { throw 'Restore failed.' }
& $msbuild.Source $solution /p:Configuration=Release /p:Platform=x64 /p:GenerateResourceUsePreserializedResources=false /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('Goodfon-tests-' + [Guid]::NewGuid().ToString('N'))
[void][IO.Directory]::CreateDirectory($results)
& dotnet test $testProject -c Release -p:Platform=x64 --no-build --logger 'trx;LogFileName=results.trx' --results-directory $results
$exit = $LASTEXITCODE
[xml]$trx = Get-Content -LiteralPath (Join-Path $results 'results.trx') -Raw
$counters = $trx.TestRun.ResultSummary.Counters
if ($null -eq $counters) { throw 'TRX counters missing.' }
$counters | Format-List
if ($exit -ne 0 -or [int]$counters.total -le 0 -or [int]$counters.executed -ne [int]$counters.total -or [int]$counters.passed -ne [int]$counters.total) {
    throw 'Test run did not pass every discovered case. Inspect TRX and runner output.'
}
```

AppVeyor currently restores .slnx via dotnet, builds with MSBuild Release (no explicit platform override), runs dotnet test against the test project with --no-build, and excludes both `Source/Tests/bin` and `Source/*.Tests/bin` from artifacts. Sonar uses NuGet restore and MSBuild with GenerateResourceUsePreserializedResources=false. Preserve actual workflow choices unless correcting a demonstrated issue. Check both intended architectures when touching interop. Report exact commands, target, executed/pass/fail/skip totals, warnings, failures and unavailable checks. Do not reuse stale binaries with --no-build.
