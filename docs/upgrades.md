# Upgrade guide

GenesisL1 upgrades are release-sensitive. Always check out the release that matches the halt height or plan before running upgrade helpers.

## Current upgrade checkpoints

| Plan name | Halt height | Upgrade to |
| --- | ---: | --- |
| `plan_crypto` | `7,400,000` for legacy nodes | `v1.0.0` |
| `v1.1.1` | `13,000,000` | `v1.1.1` |

## Upgrade checklist

1. Confirm your node halted at the expected plan or height.
2. Back up the existing node home before changing binaries or data.
3. Check out the release that matches the plan.
4. Run the upgrade helper from that same release.
5. Restart `genesisd` and confirm it resumes syncing.

```bash
cd ~/genesis-crypto
git fetch --tags
git checkout <version-to-upgrade-to>
sh setup/upgrade.sh
```

## Verify sync status

```bash
genesisd status
```

A fully synced node should report:

```json
"catching_up": false
```

If the node is still catching up, leave it running and monitor logs before attempting validator actions.

## Notes for legacy operators

GenesisL1 was previously based on an Evmos fork. If you are starting from an older full-node sync instead of a snapshot, review the legacy `genesis-ethermint` repository instructions before attempting the current upgrade path.
