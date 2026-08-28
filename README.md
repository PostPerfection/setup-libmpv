# Setup libmpv

Composite GitHub action that installs libmpv where a Rust build finds it.
Linux and macOS take the distribution package, Windows takes a pinned
[shinchiro](https://github.com/shinchiro/mpv-winbuild-cmake) build and generates
the msvc import library from `libmpv-2.dll` with gendef and lib.exe.

## Inputs

- `mpv-release` (required): the shinchiro release tag, e.g. `20260828`.
- `mpv-archive` (required): the `mpv-dev-x86_64` archive name in that release,
  e.g. `mpv-dev-x86_64-20260828-git-182fa6ca49.7z`. No defaults, so every
  caller states its own pin.

## Usage

```yaml
- uses: PostPerfection/setup-libmpv@v1
  with:
    mpv-release: 20260828
    mpv-archive: mpv-dev-x86_64-20260828-git-182fa6ca49.7z
```

## What it exports

- Linux: `libmpv-dev`, found through pkg-config.
- macOS: Homebrew `mpv`, with `PKG_CONFIG_PATH` extended to Homebrew's
  pkgconfig directory.
- Windows: `MPV_LIB_DIR` pointing at a directory holding `mpv.lib`,
  `libmpv-2.dll` and the mpv headers, and that directory on `PATH` so a test
  binary loads the dll.
