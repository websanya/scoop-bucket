# websanya/scoop-bucket

[![CI](https://github.com/websanya/scoop-bucket/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/websanya/scoop-bucket/actions/workflows/ci.yml)

Scoop bucket for Windows CLI and tray tools maintained by Alexander Goncharov ([websanya](https://github.com/websanya)). See the [throne-sentinel page](https://websanya.github.io/throne-sentinel/) for setup details, or browse all projects at [websanya.github.io](https://websanya.github.io/).

## Usage

Start Throne with its local API enabled on `127.0.0.1:9095`.

```powershell
scoop bucket add websanya https://github.com/websanya/scoop-bucket
scoop install websanya/throne-sentinel
```

The package installs portable binaries only. Run `throne-sentinel install` and `throne-sentinel verify` in an Administrator PowerShell window to register and start the Windows services, and add `--with-headless` if you want `ThroneHeadless` as well.

## Available manifests

| Manifest | Description | Repository |
|---|---|---|
| `throne-sentinel` | Fail-closed OS firewall guard, tray controller, CLI, and release updater for `Throne --headless` | [websanya/throne-sentinel](https://github.com/websanya/throne-sentinel) |

## Updating

```powershell
scoop update
scoop update throne-sentinel
```

Scoop updates only the portable binaries inside its own folder. Re-run `throne-sentinel install` and `throne-sentinel verify` in an Administrator PowerShell window after updating so the service copy in `C:\Program Files\Throne Sentinel\bin\` updates as well.

## Removing

Run `throne-sentinel uninstall` in an Administrator PowerShell window first to remove the Windows services, startup entry, and WFP filters, then remove the Scoop package:

```powershell
scoop uninstall throne-sentinel
```

## License

MIT. See [LICENSE](LICENSE).
