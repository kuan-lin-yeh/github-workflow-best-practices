# Repository Layout — Reference from Microsoft, Google & Apple Flagship Repos

How large first-party repositories lay out their **folders**: where production projects, test
projects, build infrastructure, and docs sit relative to the repository root. Part A covers
Microsoft's flagship **.NET** repos; Part B widens the sample to 18 repos — **mostly
multi-package monorepos** — 16 from Google, Apple and Microsoft plus two comparison points
(Unity's own package monorepo and Meta's React). These repos are treated as **representative, exemplary references** worth modelling — not
as a prescriptive authority.

> **Scope & status.** This is a **reference of observed layouts**, not a `*-best-practices.md` doc.
> There is no single official document prescribing repository / solution folder structure across
> ecosystems (the Framework Design Guidelines cover *identifiers*, not the filesystem). Per
> [doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md), a `*-best-practices.md` must derive from official guidance or broad
> community/industry consensus; a repo sampling is **evidence**, not that. So this doc states what
> the sampled repos **do** (with retrieval date), quotes the few **first-party published layout
> rules** that do exist (§B.1) verbatim, and keeps any **this-repo application / convention** OUT
> of here — it belongs in the relevant design spec / conventions home.
>
> **Meta-rule it still carries:** absence of an explicit official spec ≠ absence of a usable
> standard — consult authoritative de-facto sources (here, ≥3 first-party repos) before treating a
> decision as undesigned.

# Part A — Microsoft flagship .NET repositories

## Sources

Top-level directory structure (and the spot-checks below) read directly from each repository's
default branch via the GitHub contents API, **retrieved 2026-07-07**. All eight are Microsoft-owned
(`dotnet/*`, `NuGet/*`) GitHub-organization repos and non-archived at retrieval:

1. `dotnet/runtime` — <https://github.com/dotnet/runtime>
2. `dotnet/aspnetcore` — <https://github.com/dotnet/aspnetcore>
3. `dotnet/efcore` — <https://github.com/dotnet/efcore>
4. `dotnet/roslyn` — <https://github.com/dotnet/roslyn>
5. `dotnet/sdk` — <https://github.com/dotnet/sdk>
6. `dotnet/msbuild` — <https://github.com/dotnet/msbuild>
7. `dotnet/maui` — <https://github.com/dotnet/maui>
8. `NuGet/NuGet.Client` — <https://github.com/NuGet/NuGet.Client>

Default branch is `main` for all except `NuGet/NuGet.Client`, whose default branch is `dev`.

## Observed top-level layout

| Repo | Production | Test projects | Build / engineering | Docs | Solution file(s) at root |
|------|-----------|---------------|---------------------|------|--------------------------|
| `dotnet/runtime` | `src/` | co-located under `src/<area>/tests` | `eng/` | `docs/` | **none** — `Build.proj` |
| `dotnet/aspnetcore` | `src/` | co-located under `src/<area>/test` | `eng/` | `docs/` | `AspNetCore.slnx` |
| `dotnet/efcore` | `src/` | top-level `test/` | `eng/` | `docs/` | `EFCore.slnx` + several `*.slnf` |
| `dotnet/roslyn` | `src/` | under `src/` | `eng/` | `docs/` | `Roslyn.slnx` + several `*.slnf` |
| `dotnet/sdk` | `src/` | top-level `test/` | `eng/` (+ `build/`) | **`documentation/`** | `sdk.slnx` + several `*.slnf` |
| `dotnet/msbuild` | `src/` | co-located under `src/` (`*.UnitTests` sibling projects) | `eng/` | **`documentation/`** | `MSBuild.slnx` (+ `*.slnf`) |
| `dotnet/maui` | `src/` | co-located under `src/<area>/tests` | `eng/` | `docs/` | `Microsoft.Maui.sln` (+ per-OS/IDE variants & `*.slnf`) |
| `NuGet/NuGet.Client` | `src/` | top-level `test/` | `eng/` (+ `build/`) | `docs/` | `NuGet.sln` + several `*.slnf` |

## What the sample shows

**Consistent across all eight sampled (a strong signal worth following):**

- ✅ A top-level **`src/`** holds the production projects. *(8/8.)*
- ✅ A top-level **`eng/`** holds build & engineering infrastructure (shared MSBuild props/targets,
  CI scripts). *(8/8.)* `dotnet/sdk` and `NuGet/NuGet.Client` additionally use `build/`; treat
  `eng/` ⊇ `build/` as the same role.
- ✅ A top-level **docs folder** exists in every repo — but the **name diverges** (see below), so it
  is *presence* that is 8/8, not the folder name.
- Project folders are **usually PascalCase matching the assembly / package id** (e.g.
  `EFCore.Abstractions`, `Antiforgery`, `dotnet/sdk/src/Cli`) — **but not universally**: CLI-tool
  folders can be lowercase / hyphenated (verified counterexamples: `dotnet/efcore/src/dotnet-ef`,
  `dotnet/efcore/src/ef`).

**Diverges across the sample (more than one first-party-sanctioned style — pick one, be consistent):**

- **Docs folder name:** most use **`docs/`** (6/8), but `dotnet/sdk` and `dotnet/msbuild` use
  **`documentation/`** (2/8). Both are first-party-sanctioned; `docs/` is the majority.
- **Test-project placement:** top-level **`test/`** (singular) mirroring `src/` (`dotnet/efcore`,
  `dotnet/sdk`, `NuGet/NuGet.Client` — 3/8) **vs** co-located per production area under `src/`
  (`dotnet/runtime`, `dotnet/aspnetcore`, `dotnet/roslyn`, `dotnet/maui`, and `dotnet/msbuild` where
  `*.UnitTests` sit as sibling projects beside their production project — 5/8). Both are idiomatic;
  top-level `test/` suits a flat library solution, co-location suits very large area-partitioned
  repos. Microsoft uses the **singular `test/`**, though `tests/` is common in the wider ecosystem.
- **Solution files are NOT a uniform root `*.sln`:** `dotnet/runtime` has **no** solution file at
  the root (it drives the build from `Build.proj`); the modern **`.slnx`** format is now the clear
  majority (`dotnet/aspnetcore`, `dotnet/efcore`, `dotnet/roslyn`, `dotnet/sdk`, `dotnet/msbuild` —
  5/8, often plus filtered **`.slnf`** views); only `dotnet/maui` and `NuGet/NuGet.Client` still ship
  a classic **`.sln`** (2/8, maui also carries per-OS / per-IDE `.sln` variants). Do **not** assume
  "a single root `.sln`."

**Project vs solution — a level distinction (do not conflate):**

- A **leaf project** (one `.csproj`) keeps its source `.cs` files at the **project root**, beside
  the `.csproj`; `bin/`/`obj/` are generated siblings there (git-ignored, auto-excluded from the
  compile). You do **not** add a `src/` *inside* a leaf project.
- **`src/` is a grouping level**, not a per-project folder. It appears at the solution root, and in
  large area-partitioned repos it can **recur** at a sub-area level (verified 2026-07-07: nested
  `src/` exists at `dotnet/aspnetcore/src/Components/CustomElements/src` and
  `dotnet/runtime/src/libraries/Microsoft.Extensions.DependencyInjection.Specification.Tests/src`).
  The invariant is *leaf source sits at the project root*; `src/` groups projects above that, not
  within a single project.

# Part B — Multi-package monorepos (Google, Apple, Microsoft)

Part A samples single-product .NET repos. This part samples repositories that ship **many
independently versioned packages / modules from one repository** — the shape closest to a
multi-package SDK.

Not every sampled repo has that shape: bazel and vscode are single-product repos included as
contrasts, and swift and foundationdb ship one product as several separately consumed
components. The "n/18" counts below include all four.

## B.0 Sources

Top-level trees and the per-package spot-checks below were read from each repository's default
branch with a blobless/treeless `git clone --depth 1 --no-checkout` + `git ls-tree`, **retrieved
2026-11-27** (latest commit dates on the sampled branches range 2026-11-24 … 2026-11-27).

| Owner | Repository | Default branch | Ecosystem / workspace tool |
|---|---|---|---|
| Google | [`angular/angular`](https://github.com/angular/angular) | `main` | TypeScript; pnpm workspace + Bazel (`MODULE.bazel`) |
| Google | [`flutter/flutter`](https://github.com/flutter/flutter) | `master` | Dart (pub) + C++ engine |
| Google | [`firebase/firebase-js-sdk`](https://github.com/firebase/firebase-js-sdk) | `main` | TypeScript; yarn workspaces + Nx + Lerna |
| Google | [`googleapis/google-cloud-dotnet`](https://github.com/googleapis/google-cloud-dotnet) | `main` | **.NET** (C#), many NuGet packages |
| Google | [`protocolbuffers/protobuf`](https://github.com/protocolbuffers/protobuf) | `main` | Polyglot (C++, C#, Java, Python, …); Bazel + CMake |
| Google | [`bazelbuild/bazel`](https://github.com/bazelbuild/bazel) | `master` | Java; Bazel |
| Apple | [`apple/swift-nio`](https://github.com/apple/swift-nio) | `main` | Swift Package Manager, many library targets |
| Apple | [`apple/swift-protobuf`](https://github.com/apple/swift-protobuf) | `main` | Swift Package Manager |
| Apple | [`swiftlang/swift`](https://github.com/swiftlang/swift) | `main` | C++/Swift compiler; CMake |
| Apple | [`apple/foundationdb`](https://github.com/apple/foundationdb) | `main` | C++; CMake, multi-language bindings |
| Microsoft | [`Azure/azure-sdk-for-net`](https://github.com/Azure/azure-sdk-for-net) | `main` | **.NET** (C#), hundreds of NuGet packages |
| Microsoft | [`microsoft/semantic-kernel`](https://github.com/microsoft/semantic-kernel) | `main` | Polyglot (`dotnet/`, `python/`, `java/`) |
| Microsoft | [`microsoft/vscode`](https://github.com/microsoft/vscode) | `main` | TypeScript application; pnpm workspace |
| Microsoft | [`microsoft/fluentui`](https://github.com/microsoft/fluentui) | `master` | TypeScript; yarn + Nx |
| Microsoft | [`microsoft/rushstack`](https://github.com/microsoft/rushstack) | `main` | TypeScript; Rush (`rush.json`) |
| Microsoft | [`microsoft/FluidFramework`](https://github.com/microsoft/FluidFramework) | `main` | TypeScript; pnpm workspace |
| Unity *(comparison)* | [`Unity-Technologies/Graphics`](https://github.com/Unity-Technologies/Graphics) | `master` | **Unity UPM packages** (SRP Core, URP, HDRP, Shader Graph, VFX Graph) |
| Meta *(comparison)* | [`facebook/react`](https://github.com/facebook/react) | `main` | JavaScript; yarn workspaces |

18 repositories: 6 Google, 4 Apple, 6 Microsoft, 2 comparison. Counts below ("n/18") are over all 18.

## B.1 First-party published layout rules

Unlike the .NET sample in Part A, three of the sampled owners **do** publish an explicit layout
rule for their own ecosystem. These are quoted verbatim from the source files the rendered pages are
built from (fetched 2026-11-27).

**Microsoft — Azure SDK "Policies: Repository Structure"** (applies to every `azure-sdk-for-<lang>`
repo; source:
<https://github.com/Azure/azure-sdk/blob/main/docs/policies/repostructure.md>):

> *"That structure should avoid putting a lot of stuff in the root of the repo to make it appear neater and allow folks visiting the repo to quickly see the root README.md without needing to scroll."*

> *"It will be `sdk`, singular as opposed to plural, because we want developers to realize we only have one azure sdk and not many."*

> *"The key is that there is source for only one shipping package in this folder."*

The policy's root folders are `common` (non-shipping shared code, e.g. shared test projects),
`doc` (with `doc\dev` for contributor docs), `eng` (engineering system: build definitions, scripts,
config) and `sdk`. Its package path is `sdk\<service name>\<package name>\` and every package
directory must contain a `README.md` plus a source folder, a test folder and a samples folder; its
.NET example uses `src`, `tests`, `samples`. (Observed: `Azure/azure-sdk-for-net` follows it, e.g.
`sdk/eventhub/Azure.Messaging.EventHubs/{src,tests,samples,api}/` + `README.md` + `CHANGELOG.md`.)

**Apple — Swift Package Manager** (source:
<https://github.com/swiftlang/swift-package-manager/blob/main/Sources/PackageManagerDocs/Documentation.docc/CreatingSwiftPackage.md>):

> *"In addition to the package manifest, Swift sources are collected by target name under the `Sources` directory, and tests collected, also by target name, under the `Tests` directory"*

The page's example tree is `Package.swift`, `Sources/MyPackage/`, `Tests/MyPackageTests/` — a
**mirrored** test tree with a `<Target>Tests` suffix. (Observed: `apple/swift-nio` —
`Sources/NIOCore/` ↔ `Tests/NIOCoreTests/`; `apple/swift-protobuf` —
`Sources/SwiftProtobuf/` ↔ `Tests/SwiftProtobufTests/`.)

**Google — Bazel "Repositories, workspaces, packages, and targets"** (source:
<https://github.com/bazelbuild/bazel/blob/master/docs/concepts/build-ref.mdx>):

> *"A package includes all files in its directory, plus all subdirectories beneath it, except those which themselves contain a `BUILD` file. From this definition, no file or directory may be a part of two different packages."*

I.e. under Bazel the **package boundary is a directory with a build manifest**, and directories
must not be shared between packages. (Observed: `angular/angular/packages/core/BUILD.bazel`.)

Unity's own package-layout rule (`Runtime/`, `Editor/`, `Tests/`, `Documentation~/`, `Samples~/`
inside each package) is already covered with its sources in
[`unity-project-structure.md`](https://github.com/kuan-lin-yeh/unity-best-practices/blob/main/unity-project-structure.md) and is not repeated here.

## B.2 Observed top-level layout

| Repo | Package container | Tests | Engineering / tooling | Docs | Root workspace manifest |
|---|---|---|---|---|---|
| `angular/angular` | `packages/<pkg>/` | per-package `test/` (+ root `integration/`) | `scripts/`, `tools/` | `contributing-docs/`, `adev/` (site) | `pnpm-workspace.yaml`, `MODULE.bazel` |
| `flutter/flutter` | `packages/<pkg>/` (+ `engine/`) | per-package `test/` (+ `dev/integration_tests/` …) | `dev/`, `bin/` | `docs/` | `pubspec.yaml` |
| `firebase/firebase-js-sdk` | `packages/<pkg>/` | per-package `test/` (+ root `integration/`, `e2e/`) | `scripts/`, `repo-scripts/`, `tools/`, `config/` | `docs-devsite/` | `package.json` `workspaces`, `nx.json`, `lerna.json` |
| `googleapis/google-cloud-dotnet` | `apis/<Package>/` | **sibling projects** `<Package>.Tests`, `.IntegrationTests`, `.Snippets` | `tools/`, root `*.sh` | `docs/` | `Directory.Packages.props`, `global.json` (no root `.sln`) |
| `protocolbuffers/protobuf` | **per language** `csharp/`, `java/`, `python/` … + `src/` (C++) | per language | `bazel/`, `cmake/`, `ci/`, `pkg/` | `docs/` | `MODULE.bazel`, `CMakeLists.txt` |
| `bazelbuild/bazel` | — (single product; source root `src/`) | under `src/` | `scripts/`, `tools/` | `docs/` | `MODULE.bazel` |
| `apple/swift-nio` | `Sources/<Target>/` | **mirrored** `Tests/<Target>Tests/` (+ `IntegrationTests/`) | `scripts/`, `dev/` | `docs/` | `Package.swift` |
| `apple/swift-protobuf` | `Sources/<Target>/` | **mirrored** `Tests/<Target>Tests/` | `scripts/` | `Documentation/` | `Package.swift` |
| `swiftlang/swift` | component dirs `lib/`, `stdlib/`, `include/`, `tools/` | top-level `test/`, `unittests/`, `validation-test/` | `utils/`, `cmake/` | `docs/`, `userdocs/` | `CMakeLists.txt` |
| `apple/foundationdb` | component dirs `fdbclient/`, `fdbserver/`, `flow/`, `bindings/` … | top-level `tests/` | `cmake/`, `contrib/` | `documentation/`, `design/` | `CMakeLists.txt` |
| `Azure/azure-sdk-for-net` | `sdk/<service>/<Package>/` | per-package `tests/` | `eng/`, `common/` | `doc/` | `build.proj`, `Directory.Build.props`, `global.json` |
| `microsoft/semantic-kernel` | **per language** `dotnet/`, `python/`, `java/` → `dotnet/src/<Project>/` | `dotnet/test/` + sibling `*.UnitTests` projects in `dotnet/src/` | per language (`dotnet/build.sh` …) | `docs/` | per language: `dotnet/SK-dotnet.slnx` + `SK-release.slnf` |
| `microsoft/vscode` | — (single product; source root `src/vs/<layer>/`, + `extensions/`, `cli/`) | unit tests co-located (`src/vs/base/test/`); root `test/` holds the runners (`unit`, `integration`, `smoke`, `sanity`) | `build/`, `scripts/` | — (no top-level docs folder) | `pnpm-workspace.yaml` |
| `microsoft/fluentui` | `packages/` (two-level: `packages/react-components/<component>/{library,stories}/`), `apps/` | co-located specs inside `library/` (`jest.config.cjs`, `tsconfig.spec.json`) | `scripts/`, `tools/` | `docs/`, `ghdocs/` | `nx.json`, `package.json` |
| `microsoft/rushstack` | **category dirs** `libraries/`, `apps/`, `heft-plugins/`, `rigs/`, `webpack/`, `eslint/` … | per package + root `build-tests/` | `common/`, `repo-scripts/` | `docs/` | `rush.json` |
| `microsoft/FluidFramework` | `packages/<area>/<pkg>/` (e.g. `packages/dds/map/`), `experimental/`, `server/`, `examples/` | per package `src/test/` | `build-tools/`, `tools/`, `scripts/` | `docs/`, `website/` | `pnpm-workspace.yaml` |
| `Unity-Technologies/Graphics` | `Packages/com.unity.<pkg>/` | per-package `Tests/{Editor,Runtime}/` **+** whole Unity test projects in `Tests/SRPTests/Projects/` and test-only packages in `Tests/SRPTests/Packages/` | `Tools/`, `.yamato/` (CI) | per-package `Documentation~/` | — (Unity projects consume packages) |
| `facebook/react` | `packages/<pkg>/` | co-located `src/__tests__/` (+ root `fixtures/`) | `scripts/` | — | `package.json` workspaces |

## B.3 What the sample shows

**Converges across most multi-package repos (a strong signal):**

- ✅ **Shipping packages sit under one (or a few) container folders rather than loose at the
  root.** Most repos that ship many packages group them: `packages/` (angular, flutter, firebase,
  fluentui, FluidFramework, react, and Unity Graphics' `Packages/`), `sdk/` (Azure), `apis/`
  (google-cloud-dotnet), `Sources/` (SwiftPM repos), `src/` (semantic-kernel's `dotnet/src/`).
  (bazel and vscode also use `src/`, but as the source root of a single product, not as a
  package container.) Exceptions: protobuf puts per-language folders (`csharp/`, `java/`, …) at the
  root, and swift and foundationdb put component folders (`lib/`, `stdlib/`, `fdbclient/`, …) at
  the root. The Azure policy states the reason: keep the root short so the README is visible
  (B.1). Unity Graphics **migrated** toward this shape — its `README-FOLDER-CHANGES.md` records that
  "The packages were moved from root to Packages/" and that test packages and test projects moved
  under `Tests/SRPTests/`.
- ✅ **One folder = one shipping package, self-contained.** The package folder carries its own
  manifest (`package.json` / `.csproj` / `BUILD.bazel` / `pubspec.yaml`), `README.md`, usually its
  own `CHANGELOG.md`, its source folder and its tests (spot-checked: `angular/…/packages/core`,
  `firebase/…/packages/firestore`, `rushstack/libraries/node-core-library`,
  `azure-sdk-for-net/sdk/eventhub/Azure.Messaging.EventHubs`,
  `Graphics/Packages/com.unity.render-pipelines.core`). Azure states the one-shipping-package-
  per-folder rule explicitly (B.1); Bazel states the analogous rule for *build* packages — a
  directory belongs to exactly one Bazel package (B.1) — which is a build-graph rule, not a
  shipping-package one (bazel itself ships one product from `src/`).
- ✅ **Repo-wide build configuration is declared once at the root (or language root) and
  inherited.** JS repos: a single root workspace manifest (`pnpm-workspace.yaml`, `package.json`
  `workspaces`, `rush.json`, `nx.json`). .NET repos: hierarchical `Directory.Build.props`
  (`azure-sdk-for-net` has 502 of them, layered root → service → package) and central package
  versions (`Directory.Packages.props` at the root of google-cloud-dotnet and of semantic-kernel's
  `dotnet/`; Azure keeps it under `eng/centralpackagemanagement/`).
- ✅ **Ownership metadata at a fixed, tool-known location.** `.github/CODEOWNERS` in 7/18
  (azure-sdk-for-net, google-cloud-dotnet, semantic-kernel, firebase, fluentui, vscode, Graphics);
  root `CODEOWNERS` in flutter and bazel; angular uses `.pullapprove.yml`; swift uses
  `CODE_OWNERS.TXT`.

**Common but not majority:**

- **Cross-package / integration / end-to-end tests in a dedicated root-level folder, separate
  from per-package unit tests.** angular `integration/`, firebase `integration/` + `e2e/`, swift-nio
  `IntegrationTests/`, flutter `dev/integration_tests/`, rushstack `build-tests/`, vscode
  `test/{integration,smoke}`, Unity Graphics `Tests/SRPTests/Projects/` (full Unity projects that
  consume the packages). *(7/18 have such a dedicated root-level folder.)*
- **AI-agent instruction files at the root.** Root `AGENTS.md` in 8/18
  (azure-sdk-for-net, angular, bazel, firebase, fluentui, vscode, protobuf, foundationdb); root
  `CLAUDE.md` in react and fluentui; Unity Graphics also places `AGENTS.md`/`CLAUDE.md` **inside a
  package** (`Packages/com.unity.render-pipelines.core/`). Observed trend at retrieval date, not a
  standard.

**Diverges (more than one first-party style observed):**

- **Container folder name:** `packages/` is the JS/Dart majority; .NET SDK monorepos use a
  domain noun (`sdk/`, `apis/`) or `src/`; SwiftPM fixes `Sources/`. Rush uses several *category*
  folders (`libraries/`, `apps/`, `rigs/`) instead of one container.
- **Grouping depth:** flat `packages/<pkg>` (angular, react, firebase) **vs** two-level
  `<area>/<pkg>` (Azure `sdk/<service>/<pkg>` — groups the data-plane, management and extension
  packages of one service; FluidFramework `packages/dds/map`; fluentui
  `packages/react-components/<component>/library`) **vs** per-language first (`protobuf/csharp/…`, `semantic-kernel/dotnet/…`) when one
  repo ships the same product in several languages.
- **Test placement** — four idioms, each first-party:
  1. *Inside the package folder*: angular, flutter, firebase, Azure, Unity
     Graphics, FluidFramework (`src/test/`), react (`src/__tests__/`). (vscode co-locates unit
     tests per layer, `src/vs/<layer>/test/`, but in a single-product tree, not per package.)
  2. *Mirrored parallel tree* (`Tests/<Target>Tests/`): SwiftPM repos (swift-nio,
     swift-protobuf) — the SwiftPM-documented default (B.1).
  3. *Sibling test projects* next to the production project (`<Package>.Tests`,
     `<Package>.IntegrationTests`): google-cloud-dotnet, semantic-kernel (`*.UnitTests`), and
     Part A's `dotnet/msbuild` — the dominant .NET idiom when there is no per-package wrapper
     folder.
  4. *Separate top-level test tree, not per-target mirrored*: swift (`test/`, `unittests/`,
     `validation-test/`), foundationdb (`tests/`).

  Folder **naming** also splits: `test/` (angular, flutter, firebase, vscode, swift; Part A's
  efcore, sdk, NuGet.Client) vs `tests/` (Azure, foundationdb) vs `Tests/` (SwiftPM, Unity
  Graphics).
- **Engineering folder name:** `eng/` (Azure, all of Part A) vs `scripts/` and/or `tools/` (angular,
  firebase, bazel, fluentui, FluidFramework; `scripts/` alone in react, swift-protobuf) vs
  `dev/` (flutter; swift-nio alongside `scripts/`) vs `build/` (vscode) vs `utils/`
  (swift). `eng/` is the Microsoft .NET convention; it is not used outside it in this sample.
- **Docs folder:** `docs/` majority (10/18) vs `doc/` (Azure, per its policy), `Documentation/`
  (swift-protobuf), `documentation/` (foundationdb), site-generator folders (`adev/`,
  `docs-devsite/`, `website/`), or none at the root (vscode, react); Unity packages put docs
  inside each package (`Documentation~/`).
- **Solution / workspace views (.NET only):** Azure ships a `.sln` + `.slnf` **per package or
  service** and drives the whole repo from `build.proj`; google-cloud-dotnet has a `.sln` **per
  API** and **no** root solution; semantic-kernel has one `.slnx` per language root plus a
  release `.slnf`. In this sample, the two largest .NET monorepos (Azure, google-cloud-dotnet)
  scope solutions per package or API and have no single root solution; semantic-kernel uses one
  per language root.

**Monorepo-scale signals (only the very large repos):** per-package CI definitions
(`sdk/eventhub/ci.yml`, `tests.yml` in Azure), per-package API-surface baselines
(`<Package>/api/` in Azure; `api-report/` in FluidFramework; `goldens/` in angular), and change-file tooling for independent
package versioning (`.changeset/` in firebase and FluidFramework; `change/` + `beachball` in
fluentui).

# Applying this reference

This doc deliberately contains **no** repo-specific layout prescription (per [doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md) — that is a project
convention, not an external observation). When designing or restructuring a repository's folder
layout against this reference, record the chosen target in the relevant design spec.

## Reference links

- .NET library guidance (does **not** prescribe folder layout): <https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/>
- Unity package layout (per-package `Runtime/`/`Editor/`/`Tests/`/`Samples~/`): <https://github.com/kuan-lin-yeh/unity-best-practices/blob/main/unity-project-structure.md>
- Best-practices-vs-conventions split this doc obeys: <https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md>
