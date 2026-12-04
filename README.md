# Rowan's Paseo plugin registry

A small public registry served from GitHub Pages, following the
[Paseo registry protocol](https://github.com/getpaseo/plugins/blob/main/PROTOCOL.md).

## Install

```sh
PASEO_PLUGIN_REGISTRY=https://rowankid.github.io/paseo-plugins paseo plugin add rowankid/paseo-digest
```

Because this is a project site, the base URL has a path prefix, so set
`PASEO_PLUGIN_REGISTRY` instead of using a host-qualified ID.

## Plugins

- `rowankid/paseo-digest` — [Results only](https://github.com/rowankid/paseo-digest): a results-first
  agent view that sends one line per tool call and fetches a step only when opened.

## Layout

```text
site/
  index.json
  plugins/rowankid/paseo-digest.json
```
