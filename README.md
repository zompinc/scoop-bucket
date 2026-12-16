# Zomp's Scoop bucket

[![Tests](https://github.com/zompinc/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/zompinc/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/zompinc/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/zompinc/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) manifests for [Zomp](https://zomp.com)'s tools.

| App | What it is |
| --- | --- |
| [tabdeputy](https://github.com/zompinc/tabdeputy) | MCP server that lets AI agents drive your own signed-in browser, on the sites you allow |
| [plugctl](https://github.com/zompinc/plugctl) | Switch TP-Link Kasa smart plugs and bulbs from the command line |

## Install

```pwsh
scoop bucket add zomp https://github.com/zompinc/scoop-bucket
scoop install zomp/tabdeputy
scoop install zomp/plugctl
```

`scoop update <app>` keeps it current. The Excavator workflow moves each manifest to its app's newest release every four hours.

## Contributing

Manifests follow Scoop's [App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) guide. Report a problem with an app in that app's own repository.
