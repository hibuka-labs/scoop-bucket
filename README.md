# phimint scoop bucket

[Scoop](https://scoop.sh) manifests for [phimint](https://github.com/hibuka-labs/phimint) —
a terminal AI coding agent built on [phi-agent](https://github.com/hibuka-labs/phi-agent).

## Install

```powershell
scoop bucket add hibuka-labs https://github.com/hibuka-labs/scoop-bucket
scoop install phimint
```

Then open a new terminal (or run `refreshenv`) and run `phimint`.

## Update

```powershell
scoop update phimint
```

The manifest carries a `checkver`/`autoupdate` pair, so `scoop update phimint`
picks up new releases on its own — this bucket is refreshed by the release
pipeline, not by hand.

## What you get

The Windows x64 build of the same binary published on
[GitHub Releases](https://github.com/hibuka-labs/phimint/releases) and the
[Gitee mirror](https://gitee.com/chenkangzeng_admin/phimint/releases) — a
single `phimint.exe` with no runtime dependencies to install.

phimint needs one API key in `~/.phimint/config.json`; run `phimint` once and
it walks you through it.

## Other install channels

| Channel | Command |
| --- | --- |
| Homebrew (macOS / Linux) | `brew install hibuka-labs/phimint/phimint` |
| npm | `npm install -g phimint` |
| crates.io | `cargo install phimint` |
| Windows script | `irm https://github.com/hibuka-labs/phimint/releases/latest/download/install.ps1 \| iex` |

## License

The manifests in this bucket are MIT-licensed, matching phimint itself
(MIT OR Apache-2.0).