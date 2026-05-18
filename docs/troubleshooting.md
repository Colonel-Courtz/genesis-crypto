# Troubleshooting

Use this checklist before opening an issue or changing node data.

## `genesisd` command not found

Reload the shell after installing Go or the daemon:

```bash
. ~/.bashrc
```

Then check the binary:

```bash
which genesisd
genesisd version
```

If Go was installed manually, confirm the path includes `/usr/local/go/bin` and `$HOME/go/bin`.

## Node still catching up

```bash
genesisd status
```

Wait until the status includes:

```json
"catching_up": false
```

Do not submit validator transactions until the node is fully synced.

## Snapshot replacement issues

Before replacing `~/.genesis/data`:

1. Stop `genesisd`.
2. Confirm the snapshot download completed.
3. Make sure the archive is extracted into `$HOME/.genesis`.
4. Keep a backup if the current data directory has custom state you may need.

```bash
rm -rf ~/.genesis/data
lz4 -d data.tar.lz4 | tar -xvf - -C "$HOME/.genesis"
```

## Service logs

For systemd installs:

```bash
sudo systemctl status genesisd --no-pager
journalctl -fu genesisd -ocat
```

## Useful links

- [GenesisL1 validator status on ping.pub](https://ping.pub/genesisL1/uptime)
- [GenesisL1 dApps overview](https://genesisl1.com/dapps.html)
- [Stavr-team node installation guide](https://stavr-team.gitbook.io/nodes-guides/mainnets/genesisl1/node-installation)
- [Utilities README](../utils/README.md)
