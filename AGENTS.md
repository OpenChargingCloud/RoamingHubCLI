# Working on RoamingHubCLI

These instructions apply to this repository. It is the command line that
starts the roaming hub, and the set of pinned submodules the hub is built
from. Nearly all of the code is in those submodules, and each is a repository
of its own: where one has an `AGENTS.md`, follow it there. Use English for
code, comments, documentation and commit messages.

## Find the right file

| What | Where |
| --- | --- |
| Start of the program, what `--help` and the banner say of the hub | `RoamingHubCLI/Program.cs` |
| The hub: its configuration, JSON API, OCPI bindings, traffic, roaming networks | `libs/RoamingHub/RoamingHub/` |
| Commands typed at the prompt | `libs/RoamingHub/RoamingHub/CommandLine/` |
| The hub's web interface (TypeScript, SCSS) | `libs/RoamingHub/RoamingHub/Frontend/` |
| The hub's tests | `libs/RoamingHub/RoamingHubTests/` |
| What every node has: accounts, roles, log, configuration file, DNS, time, certificates, shared pages (`@node/...`) | `libs/WWCP_Node/` |
| OCPI 2.2.1 and 2.3.0 | `libs/WWCP_OCPI/` |
| Points of interest, change sets, history, sync | `libs/WWCP_POI/` (`WWCP_POI3`; `old/` is legacy) |
| DATEX II and the Mobilithek | `libs/WWCP_DatexII/` |
| Shared WWCP data model and WebSockets | `libs/WWCP_Core/` |
| HTTP, WebSocket, TLS, SSH, DNS, SMTP | `libs/Hermod/` |
| Time: NTP and NTS / RFC 3161 time stamps | `libs/Norn/` / `libs/Urdr/` |
| Basics / CBOR / COSE / calibration certificates / TOTP | `libs/Styx/` / `libs/MetrologicalCBOR.NET/` / `libs/COSE.NET/` / `libs/DCC.NET/` / `libs/TOTP.NET/` |

Read first: [README.md](README.md) for running the hub,
[libs/RoamingHub/README.md](libs/RoamingHub/README.md) for what it does,
[docs/systemd.md](docs/systemd.md) for running it as a service. Known findings
and their state are in [OCPI-ISSUES.md](OCPI-ISSUES.md) and
[POI3-ISSUES.md](POI3-ISSUES.md).

## Put a change where it belongs

- What every kind of node does alike goes into WWCP_Node, not into the hub.
  Other programs, such as a CSMS or a charging station, use it too.
- What a hub is and does goes into `libs/RoamingHub`, including its commands.
  This repository only starts it.
- Fix a bug in the library that has it. Do not work around it further up.

## Submodules

- Change a library in its own repository, commit and push it there, then move
  the pin here. A pin must be on `master` of its repository.
- Test against the pinned commits. `updateAndBuild.sh` moves every submodule to
  its `master`, so do not use it to reproduce a result.
- The libraries reference each other as siblings (`..\..\Hermod\...`). If a
  library gets a new sibling, add it here as a submodule. The CI of every
  library above it has to check it out as well.
- MetrologicalCBOR.NET is here twice: in `libs/` and as a submodule of
  COSE.NET. Move both to the same commit. Two versions of the assembly in one
  output directory keep the program from starting.

## Build and test

You need the .NET 11 SDK and Node.js 22.15 or newer; the CI uses 24. On
Windows, turn on `core.longpaths` before you clone.

```sh
git submodule update --init --recursive
dotnet build RoamingHubCLI.slnx --configuration Release
dotnet test libs/RoamingHub/RoamingHubTests/RoamingHubTests.csproj --configuration Release --no-build
dotnet test libs/WWCP_Node/WWCP_Node_Tests/WWCP_Node_Tests.csproj --configuration Release --no-build
```

- `--no-build` tests whatever was built last. If the build failed, that is old
  code, so check for 0 errors first.
- Run one test class with `--filter FullyQualifiedName~HubCLITests`.
- The build runs `npm ci` and webpack. `-p:SkipFrontendBuild=true` leaves both
  out and uses the existing `Frontend/dist`.
- The web interfaces have checks of their own, in
  `libs/RoamingHub/RoamingHub/Frontend` and `libs/WWCP_Node/Frontend`:
  `npm run typecheck`, `npm run typecheck:test` and `npm test`. Run `npm ci` in
  the second one first, the build does not.
- The whole solution takes much longer. Leave out the tests that ask real
  servers, as the nightly does:
  `--filter "TestCategory!=LiveDNS&TestCategory!=External&TestCategory!=LiveNetwork"`.
- The solution does not hold everything. The tests of WWCP_OCPI, COSE.NET,
  DCC.NET, MetrologicalCBOR.NET and TOTP.NET are not in it. After moving one of
  these, or a library below it, build and run its tests separately. The WebAPI
  projects of WWCP_OCPI need their `compileSASS.sh` run once.
- A timing test that fails while the machine is busy: run it again alone, and
  say so. Do not raise a timeout to make it pass.

## Rules to keep

- A started hub writes `accounts/`, `ocpi/`, `certificates/`, `logs/`,
  `configuration.json` and more beside the solution. They hold passwords,
  tokens and private keys of this installation. Do not commit, delete or
  print them. For a trial run, give `--accounts` and `--config` a temporary
  directory, and `--port` and `--ssh-port` free ports.
- Tokens, passwords and private keys never go into logs, error messages or
  answers of an API.
- Every route of the JSON API asks for a permission. Only what is public by
  design, such as `/ext/versions` and `/poi`, answers without a sign-in.
- The hub has no OCPI 2.1.1: that version has no hub role.
- `Directory.Build.props` only stamps the git commit into the assemblies and is
  shared unchanged with other repositories, such as `libs/RoamingHub`. Do not
  put anything into it that is only for this one.
- TypeScript stays at 6 and `@types/node` at 24. Versions of NUnit, its adapter
  and `Microsoft.NET.Test.Sdk` move together in all libraries.

## Style

Follow the code around you: framework type names (`String`, `Int32`,
`Boolean`), aligned columns, `#region` blocks, XML documentation on public
members and parameters in PascalCase. New files start with the licence header
of their neighbours; it is not the same in every library. Tests use NUnit with
`Assert.That`. Keep the line endings of a file as they are.

## Prepare the change

- Add a test that fails without the change.
- Update the README that describes the behaviour, and the entry in
  `OCPI-ISSUES.md` or `POI3-ISSUES.md` if the change settles one.
- Commit and push only when you are asked to. Stage files by name: a working
  copy may hold changes that are not yours. Leave those alone.
- A commit that moves pins names each library with its new commit and what it
  brings, and the results of the tests that were run.
- State which checks you ran and which you left out.
