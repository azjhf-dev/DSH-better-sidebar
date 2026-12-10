# Fork notes (azjhf-dev)

This is a personal fork of [omdsh-dev/DSH-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar). It is **pinned**, not tracking upstream.

| | |
|---|---|
| Upstream | https://github.com/omdsh-dev/DSH-better-sidebar |
| Pinned version | `v0.33.0` |
| Pinned commit | `0f4b87c49dc6ae4aef7371be0a78f9d277a7b4e0` |
| Upstream default branch | `main` (not followed) |
| License | MIT (unchanged) |
| Fork branch | `dsh-fork` (this branch): the pinned commit plus this file and a README banner. No code changes. |

No pull requests are sent upstream. To update, review the upstream diff first, then move the pin on purpose.

## Vetting notes (checked 2026-12-10 against the pinned tag)

- Scope: a DSH plugin that adds file browsing and editing in the sidebar, so it reads and writes your files by design.
- Pinned to the latest **stable** release, `v0.33.0`. Upstream HEAD and the newest tags (`v0.34.0-alpha.*`) are prereleases and were not chosen.
- Has a `prepare` script (`node scripts/build-mermaid-frame-asset.mjs && tsdown`). It runs on a local `pnpm install` of this repo, not for people who consume a built package. The mermaid script only bundles a local asset and writes one file: no network, no child process.
- Child-process use is in git, git-graph, archive, search and open-external code, as expected.
- No exfil domains found in a source grep.
- Upstream: 5.5k stars, MIT. Clears the 1k bar.
- Not a security review of every line.

## Compatibility with the azjhf-dev/deepseek-harness fork

`package.json` declares `dsh >=0.2.2-rc.3 <0.3.0` and `node >=20`, which `0.2.3-alpha.3` satisfies on paper (semver prerelease handling was not tested). It patches the right sidebar through `cordis.patch.yml`; the browser-handoff changes are in `ui-sidebar-browser` and `apps/desktop`, so a direct file conflict is not expected, but nothing was built or run together.
