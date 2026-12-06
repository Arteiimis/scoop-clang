# scoop-clang

Scoop bucket for clang tools built from llvm-project main.

```
scoop bucket add clang https://github.com/Arteiimis/scoop-clang
scoop install clang-format-trunk
```

## What is in here

| Manifest | Source |
| --- | --- |
| `clang-format-trunk` | [Arteiimis/clang-tools-static-binaries](https://github.com/Arteiimis/clang-tools-static-binaries), a weekly build of `clang-format` from `llvm-project` main |

The binaries are static, so nothing else has to be installed; the shim is named
`clang-format-trunk` so it can live next to the `clang-format` that a Scoop LLVM
install provides.

## How updates work

`scripts/update_manifest.py` rewrites the manifest from the newest upstream
release, and `.github/workflows/update.yml` runs it every Monday, an hour after
the weekly build finishes. No `checkver`/`autoupdate`: those would follow a moving
target through Scoop's own mechanism, where every refresh silently changes the
formatter under your editors and git hooks. To move forward, run
`scoop update clang-format-trunk` when you want the new build.

Each manifest pins the upstream release tag and the SHA-256 of the executable, so
an installed version keeps working and keeps formatting the same way.
