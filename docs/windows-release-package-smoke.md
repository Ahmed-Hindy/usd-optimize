# Windows Release Package Smoke Test

`tools/release_smoke/windows_package_smoke.py` tests an extracted Windows
CPython 3.12 package in separate processes. It is designed to distinguish a
native package-loader crash from a normal operation failure.

It verifies:

1. `pxr` can create an in-memory stage.
2. `usd_optimize.core` loads and registers `findOverlappingMeshes`.
3. `UsdOptimizeCore.executeConfig()` can execute `deletePrims`.
4. `findOverlappingMeshes` CPU analysis returns eight known overlap findings.
5. The packaged `usdOptimize.exe` can run the same overlap analysis.
6. Optionally, six operations run on seven checksum-pinned OpenUSD tutorial
   scenes for 42 checks. Each output is reopened and checked for expected
   prims and unchanged prim counts.

The fixture is intentionally source-controlled but is only input data; Python,
OpenUSD, DLLs, plugins, and the CLI under test all come from the package.

## Run locally

Use CPython 3.12, matching the package ABI:

```powershell
py -3.12 tools/release_smoke/windows_package_smoke.py `
  --package-archive C:\path\to\usd_optimize_usd_25.11_py_3.12@<version>.windows-x86_64.release.zip `
  --overlap-fixture-usd source/tests/data/sphere_clashes_frame.usda
```

For an already extracted package, replace `--package-archive ...` with
`--package-root C:\path\to\release-runtime`.

The optional matrix uses the asset manifest, downloader and operation list
from [USD Optimize App](https://github.com/Ahmed-Hindy/usd-optimize-app/tree/94181bc17b7a55b9ffd587a3ef4a22dfd1591eba/tools/release_smoke).
CI checks out only the smoke tooling at that commit. NVIDIA supplies the runtime.
The focused checks still run without the app checkout.

For a local matrix run, use a sibling app checkout at the linked revision or
adjust `$inputsDir` to a matching copy. Update the workflow pin and this link
together when adopting new test inputs.

```powershell
$inputsDir = "../usd-optimize-app/tools/release_smoke"
py -3.12 "$inputsDir/download_external_assets.py" `
  --manifest "$inputsDir/external_usd_assets.json" `
  --assets-dir .cache/release-smoke-assets

py -3.12 tools/release_smoke/windows_package_smoke.py `
  --package-root C:\path\to\release-runtime `
  --overlap-fixture-usd source/tests/data/sphere_clashes_frame.usda `
  --external-asset-manifest "$inputsDir/external_usd_assets.json" `
  --external-assets-dir .cache/release-smoke-assets `
  --external-operation-matrix "$inputsDir/safe_operation_matrix.json"
```

## Run in GitHub Actions

Dispatch **Windows release package smoke** and provide the upstream release
tag plus an asset pattern that matches exactly one archive. The default targets
the v1.4.0 OpenUSD 25.11 / CPython 3.12 Windows package from
`NVIDIA-Omniverse/usd-optimize`. For OpenUSD 26.08, set the pattern to
`*usd_26.08_py_3.12@*.windows-x86_64.release.zip`.

The external matrix is enabled by default for a manual workflow dispatch. Turn
it off when only the focused native-loader and overlap regression is needed.

The workflow uploads the full smoke log, including a native process exit code
such as `3221225477` (`0xC0000005`) if a loader crash recurs.
