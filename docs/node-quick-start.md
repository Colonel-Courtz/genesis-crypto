# Node quick start

GenesisL1 supports two operator paths. Choose one before running commands.

## Prerequisites

Recommended host:

- Debian-based Linux distribution
- 1 TB+ NVMe SSD
- 8 GB+ RAM, 16 GB+ recommended
- 4+ physical CPU cores or 8+ threads
- stable network connection above 100 Mbit/s

Install common packages:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl tar wget build-essential git make gcc liblz4-tool htop unzip jq ca-certificates rsync lz4 pv -y
```

Optional swap file:

```bash
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Persist it after verifying the host has enough disk space:

```bash
sudo cp /etc/fstab /etc/fstab.bak
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## Option A: snapshot bootstrap

Use this path when fast onboarding is more important than rebuilding all state from scratch.

```bash
cd ~
wget https://ftp.basementnodes.ca/snapshots/gl1/data.tar.lz4
```

Clone the repository and use the setup helper for the target release:

```bash
git clone https://github.com/GenesisL1/genesis-crypto.git
cd genesis-crypto
git checkout v1.1.1
sh setup/quick-sync.sh <moniker>
```

Stop `genesisd` before replacing data, then unpack the snapshot:

```bash
rm -rf ~/.genesis/data
lz4 -d data.tar.lz4 | tar -xvf - -C "$HOME/.genesis"
```

Streaming directly into the home directory also works:

```bash
wget -qO- https://ftp.basementnodes.ca/snapshots/gl1/data.tar.lz4 | pv | lz4 -d | tar -xvf - -C "$HOME/.genesis"
```

## Option B: upgrade an existing node

Use this path when you already operate a GenesisL1 or legacy node and need to move through release-specific upgrades. See [Upgrade guide](upgrades.md).

## Start the daemon

Reload the shell if `genesisd` was just installed:

```bash
. ~/.bashrc
```

Start the node:

```bash
genesisd start --log_level warn
```

Confirm it initializes without errors, then decide whether to keep it in the terminal or install a service from [Validator operations](validator-operations.md).
