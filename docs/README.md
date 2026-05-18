# GenesisL1 documentation

This directory is the start of a lightweight documentation hub for GenesisL1 node operators. It separates operator guidance from the repository-level README so onboarding, upgrades, and troubleshooting can be maintained as focused pages.

## Start here

- [Node quick start](node-quick-start.md) — choose a fast snapshot bootstrap or a trust-minimized upgrade path.
- [Upgrade guide](upgrades.md) — understand planned halt heights and release-specific upgrade steps.
- [Validator operations](validator-operations.md) — key management, service setup, and validator creation.
- [Troubleshooting](troubleshooting.md) — common checks before opening an issue.

## Network facts

| Item | Value |
| --- | --- |
| Chain ID | `genesis_29-2` |
| Daemon | `genesisd` |
| Home directory | `~/.genesis` |
| Current repository | `GenesisL1/genesis-crypto` |

## Documentation principles

- Keep the onboarding path short and explicit.
- Separate fast-but-trustful snapshot flows from trust-minimized upgrade flows.
- Prefer commands that can be copied as-is, with placeholders called out before use.
- Keep release-sensitive instructions tied to a tagged release or upgrade plan.
- Never include private keys, seed phrases, or validator operator secrets in documentation examples.
