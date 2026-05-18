# Validator operations

This page collects optional steps for operators who want to manage keys, keep `genesisd` running under systemd, or create a validator.

## Key management

A key is optional for a full node and required for validator operations.

Create a new key with the helper:

```bash
sh utils/key/create.sh <walletname>
```

Importing from an existing private Ethereum key is supported by the helper, but it is not recommended unless the operator understands the custody risk:

```bash
sh utils/key/create.sh <walletname> <private_eth_key>
```

Prefer interactive recovery when handling a seed phrase:

```bash
genesisd keys add <walletname> --recover
```

> Security note: never paste seed phrases, private keys, or validator operator keys into GitHub issues, pull requests, chat logs, or documentation examples.

List keys and balances:

```bash
genesisd keys list
genesisd query bank balances "$(genesisd keys show <walletname> -a)"
```

## Run `genesisd` with systemd

Create `/etc/systemd/system/genesisd.service` and replace `<user>` and `<path-to-genesisd>` with values from your machine:

```ini
[Unit]
Description=genesisd
After=network-online.target

[Service]
User=<user>
ExecStart=<path-to-genesisd> start
Restart=on-failure
RestartSec=15
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

Start and inspect logs:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now genesisd
journalctl -fu genesisd -ocat
```

## Create a validator

Only create a validator after the node is fully synced and `genesisd status` reports `"catching_up": false`.

Helper flow:

```bash
sh setup/create-validator.sh <moniker> <walletname>
```

Manual flow example:

```bash
genesisd tx staking create-validator \
  --amount=1000000el1 \
  --pubkey="$(genesisd tendermint show-validator)" \
  --moniker="YOUR_NODE_NAME" \
  --identity="More_Info_You_Want_To_Add" \
  --website="" \
  --details="Community validator for GenesisL1" \
  --security-contact="YourEmail@mail.com" \
  --chain-id="genesis_29-2" \
  --commission-rate="0.05" \
  --commission-max-rate="0.20" \
  --commission-max-change-rate="0.01" \
  --min-self-delegation="1" \
  --gas=355172 \
  --gas-prices=1127530424125el1 \
  --from=<walletname>
```
