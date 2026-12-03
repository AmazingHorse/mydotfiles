# How-To: Add a Tool

Step-by-step checklist to introduce a new CLI tool to mydotfiles.

Development toolchains are Linux/WSL-only — do not add Windows install paths
for them. If a dev tool has no viable prebuilt binary (e.g. PHP, which the
mise/asdf plugin builds from source), install it in
`.chezmoiscripts/run_onchange_after_install-packages.sh.tmpl` via apt
(e.g. `packages.sury.org` for PHP) instead of mise, and pin the track in
`.chezmoidata.toml`.

## 1. Check if the tool is supported by mise / aqua
Mise supports `aqua:`, `github:`, `npm:`, `cargo:`, and `go:` backends.
Search the aqua registry:
```bash
mise registry | grep <tool>
```

## 2. Add version pin to `.chezmoidata.toml`
Open `.chezmoidata.toml` and add the pin with a Renovate comment:
```toml
# renovate: datasource=github-releases depName=owner/repo
mytool = "1.0.0"
```

## 3. Declare tool in `dot_config/mise/config.toml.tmpl`
Add the tool entry under `[tools]`:
```toml
"aqua:owner/repo" = "{{ .packages.mytool }}"
```
If the tool belongs to an optional profile or toolset (e.g. `infra` or `containers`), wrap it in a template condition:
```gotemplate
{{ if .toolsets.infra -}}
"aqua:owner/repo" = "{{ .packages.mytool }}"
{{ end -}}
```

## 4. Run verification
Run local CI checks:
```bash
just test
```
If the tool renders cleanly in `mise-config.toml`, test passes!
