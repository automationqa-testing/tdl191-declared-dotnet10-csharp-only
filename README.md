# TDL-191 repro: declared .NET 10 target (C# only)

Minimal, single-language reproduction for TDL-191's regression check
("Declared .NET 10 branch"). Extracted from
`automationqa-testing/twoLanguageRepos @ 9G_client_test_project`'s
`api/` folder, with the `app/` (React/JS) frontend removed.

The original branch mixes a C# API (declared `net10.0`) with a JS
frontend, which makes a scan slow because the platform also runs the
full JS/TS tool set. This repo keeps only the C# project so a scan
exercises just the relevant check: for a project whose `.csproj`
*declares* a target framework newer than the parser's accepted
maximum, the affected C# tools (dotnet-sca etc.) must not be planned
at all, rather than running and failing with raw `NETSDK1045` text.

- `api.slnx` / `api/api/api.csproj`: `<TargetFramework>net10.0</TargetFramework>`, declared literally (statically parseable).
- No `global.json` (no SDK pin).
