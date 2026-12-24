# Unraid Docker Templates

**Install these containers on [Unraid](https://unraid.net) with prefilled settings.** The
templates are made for Community Applications (CA).

## Templates

| Template | Image | Description |
|---|---|---|
| [bitcoind](anym001/bitcoind.xml) | `ghcr.io/anym001/docker-bitcoind` | Bitcoin Core full node |
| [electrs](anym001/electrs.xml) | `ghcr.io/anym001/docker-electrs` | Electrum server (Rust), companion to bitcoind |
| [healthlog](anym001/healthlog.xml) | `ghcr.io/anym001/healthlog` | Self-hosted Apple Health analysis |
| [pocketlog](anym001/pocketlog.xml) | `ghcr.io/anym001/pocketlog` | Self-hosted household budget book (PWA) |
| [pocketlog-importer](anym001/pocketlog-importer.xml) | `ghcr.io/anym001/pocketlog-importer` | Bank CSV importer for PocketLog |

## Contributing

Bug reports and pull requests are welcome. For problems with an application itself, please use
the repository of that application.

## License

The templates are provided without warranty. The applications they install have their own
licenses.

---

Built with [Claude Code](https://claude.com/claude-code)
