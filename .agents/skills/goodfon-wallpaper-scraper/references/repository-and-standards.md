# Repository and standards

## Baseline (inspected 2026-12-02)

- Repository: ElektroStudios/Goodfon-Wallpaper-Scraper; main at `26867381fc5f339aece9046d791bf0ed96769116`. The supplied archive matched 24 selected tracked files by Git blob hash (allowing CRLF normalization). Read 37 commit messages/bodies. Always re-check the actual checkout; this baseline is not a version pin.
- `Source/Goodfon Wallpaper Scraper.slnx` contains the classic VB.NET console app `Source/Goodfon Wallpaper Scraper/Goodfon Wallpaper Scraper.vbproj` and SDK-style `Source/Goodfon Wallpaper Scraper.Tests/Goodfon Wallpaper Scraper.Tests.vbproj`. Both net48; x64 configurations exist, app also has Any CPU with Prefer32Bit true. Prefer explicit Release/x64 for Windows verification; do not claim all configurations are x64.
- AssemblyVersion and AssemblyFileVersion are 1.0.4.0 in `My Project/AssemblyInfo.vb`. InternalsVisibleTo is `Goodfon Wallpaper Scraper.Tests`. The app uses project-level Option Strict On, Option Infer On; handwritten modern files explicitly use Strict On, Explicit On, Infer Off. Tests use Strict On/Explicit On/Infer Off. Follow the complete coding standards rather than rewriting the global project options. Existing files vary: 74 of 79 VB files had BOM and CRLF in the archive; preserve actual bytes, use BOM/CRLF for new handwritten VB when consistent.
- Active PackageReference: HtmlAgilityPack 1.13.1 and System.Text.Json 11.0.0. Tests also reference these directly, Microsoft.NET.Test.Sdk 18.12.0, MSTest.TestAdapter and MSTest.TestFramework 4.5.3. No packages.config or System.Resources.Extensions in this baseline. The comment in the test project claiming the main project uses packages.config is stale. Do not migrate or resurrect dependencies based on comments or historical workarounds.
- Classic app explicitly registers source in Compile Include; SDK tests include source automatically. Preserve linked shipped config in TestData and project reference. Do not blanket-add every file, alter designer-generated resources, or suppress new warnings to get a green build.

## Responsibilities

- `Program.vb`: entry, configuration, per-query/page orchestration, downloads, history, console output and resource lifecycle. `AppGlobals.vb`: paths, constants, encodings and product identity.
- `Helpers/`: UrlHelper, GoodfonHtmlParser, ConfigFileParser, FileSystemHelper, EtaEstimator, AnonymousIpState. Keep pure calculations and parsers independent of network, disk, console and clocks where possible.
- `auth/`: GoodFonAuth, GoodFonAccountPool, GoodFonAccountConfig, GoodFonAccountsFile, GoodFonLoginSettings and GoodFonRateLimitException. Keep identity/state, configuration, transport and diagnostics distinct.
- `DevCase/`: local Windows interop and UI automation helpers. Not the entire DevCase library; do not import its unrelated controls or policies. This is a console utility, not a WinForms theme project. Native operations are platform-sensitive and must remain isolated from pure tests.
- `manual/Goodfon Wallpaper Scraper Manual.html` under the application project: preserve English/Spanish content parity, existing design and actual configuration descriptions. README and console introduction must agree with supported behavior, not promise unlimited access.
