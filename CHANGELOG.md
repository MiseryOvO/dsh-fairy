# Changelog

## 1.1.0 — 2026-12-30

- Initial release of `dsh-fairy`, a personal fork of `dsh-fairy-zzz@1.0.3` for DeepSeek Harness 0.4.1.
- Rebuilt the bundled "Fairy 模式" preset against the official DSH 0.4.1 `ptc` preset: removed the retired `workflow-ptc` / `tool-workflow` engine and workflow engine isolate, flattened subagent tools, added `progress-updates` and `tool-cua`, and aligned tool configuration while keeping the Fairy persona verbatim.
- `skill-filesystem` custom skill directory now resolves from `DSH_INSTALL_DIR` first with a `baseUrl` fallback, so the bundled skills are found in desktop installs.
- Renamed the package, loader module id, skin row id, locale namespace and HTTP routes to `dsh-fairy` / `/dsh-fairy/*`. Existing browser preferences under the `fairy.zzz.*` localStorage keys are preserved.
- Not yet published to npm; the public `dsh-fairy` npm name is owned by another maintainer. GitHub Releases provide the installable tarball.
