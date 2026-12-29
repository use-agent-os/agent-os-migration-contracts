# AGENTS.md

Instructions for coding agents working in this repository. The human-facing documentation is
[README.md](README.md), [projects/migration/README.md](projects/migration/README.md) and
[docs/README.md](docs/README.md); read the second one before touching a contract.

## What this repository is

Contracts and off-chain tooling for the CAP + DACKIE (Base, 8453) → AGENTOS (Robinhood Chain, 4663)
migration. Foundry inside a pnpm workspace.

- GitHub: `use-agent-os/agent-os-migration-contracts`.
- The local checkout directory is `agent-os-migration`. The frontend refers to this repository by that
  directory name, not by the GitHub name.

## Layout

| Path | What it holds |
|---|---|
| `docs/migration_plan.md` | The specification the contracts implement. `docs/data/` holds the final holder baselines. |
| `projects/migration/src` | `MigrationVault.sol` (Base), `MerkleVestingDistributor.sol` (Robinhood Chain), and their interfaces. |
| `projects/migration/test` | Unit, flow, invariant and fork tests; `test/fixtures/tree.{csv,json}` is the reference claim tree. |
| `projects/migration/scripts` | Forge deploy scripts and the blocklist batch builder. |
| `projects/migration/offchain` | Node tooling for the claim list: `build-claims.mjs`, `build-tree.mjs`, `verify-tree.mjs`, `check-longlock.mjs`, `twap-rates.mjs`. |
| `projects/migration/deployments` | Records of the mainnet deployments and prepared Safe batches. |
| `audits/` | Four AI-assisted review reports of the release revision. |

## Commands

From the repository root:

```bash
pnpm install
pnpm run setup       # forge libs, fresh clone only
pnpm run build:all
pnpm run test:all
pnpm run fmt
```

From `projects/migration`:

```bash
pnpm test                # forge test
pnpm run test:offchain   # forge build, then the Node tests of the claim tooling
pnpm run test:fork       # needs BASE_RPC_URL
pnpm run test:ci         # FOUNDRY_PROFILE=ci, 10,000 fuzz runs
```

Run `pnpm test` and `pnpm run test:offchain` after any change to `src/` or `offchain/`.

## Constraints

- The contracts are deployed on mainnet and are not upgradeable. `src/` is the revision the reports in
  `audits/` cover: a change there is a new, unreviewed revision that needs a fresh deployment.
- `solc` is pinned to `0.8.28` with `evm_version = "shanghai"` in `foundry.toml` so the audited bytecode
  stays reproducible. Do not change the compiler settings.
- The claim tree must use the vault's `allocationOf` formula (`deposit × rate / 1e18`, each token rounded
  down on its own) and one leaf per account. `build-tree.mjs` and `verify-tree.mjs` enforce the second.
- `deploy:vault:base` and `deploy:distributor:robinhood` broadcast to mainnet. Never run them, or any
  `forge script ... --broadcast`, unless the user asks for that exact deployment.
- `.env` and `GUIDELINE.md` are git-ignored and stay local. Do not commit them or copy their contents
  into tracked files.

## Related repository: the frontend

The migration page is a separate repository that depends on this one.

- GitHub: `use-agent-os/agent-os-migration-frontend`
- Local: a sibling checkout at `../agent-os-migration-frontend`
- Its own instructions: `../agent-os-migration-frontend/AGENTS.md`

It does not import from this repository. It holds copies, so a change here does not reach it until
someone updates the copy:

| Change in this repository | What to update in the frontend |
|---|---|
| External interface of either contract (functions, events, custom errors) | `src/lib/abi/migrationVault.ts` and `src/lib/abi/merkleVestingDistributor.ts`, from `projects/migration/out` after `forge build` |
| `INITIAL_UNLOCK_BPS`, `VESTING_DURATION`, `CLAIM_GRACE` in the distributor | `src/lib/vesting.ts` |
| `allocationOf`, phases or deposit-cap arithmetic in the vault | `src/lib/migration.ts` |
| The 5B budget (`MAX_TOTAL_ALLOCATION`) or the token addresses in `docs/migration_plan.md` §2 | `src/common/contracts.ts` |
| The shape of `tree.json` or the leaf encoding (`offchain/build-tree.mjs`, `offchain/tree-lib.mjs`) | `src/lib/claims.ts` |
| `test/fixtures/tree.json` | `src/lib/__tests__/fixtures/tree.json`, a byte-for-byte copy |
| New custom errors | `src/lib/errors.ts`, which turns reverts into the copy shown to the user |

The frontend's `scripts/dev-chains.sh` also reads this repository directly for its local rehearsal: the
bytecode in `projects/migration/out` and `offchain/build-tree.mjs` with its command-line flags. Renaming
either, or changing those flags, breaks it.

When a task here falls in the left column, say so in your report and name the frontend files that now
need the matching change. Edit the frontend only when the user asks for it: it is a separate repository
with its own commits.
