# M2 Delivery Map: DEX Reference Implementation and Enabler Libraries

Milestone issue: [canton-foundation/canton-dev-fund#565](https://github.com/canton-foundation/canton-dev-fund/issues/565).

This document maps each Milestone 2 delivery element and acceptance criterion of the [approved proposal](https://github.com/canton-foundation/canton-dev-fund/blob/8651b0feba59c6e6a2bad8fe50da965b66441de4/proposals/2026-04-OpenZeppelin-canton-ecosystem-stack.md) to its artifact and its evidence. The [December 2026 amendment](https://github.com/canton-foundation/canton-dev-fund/pull/1369) sets the Milestone 2 window to 1 October to 31 December 2026 and moves the DEX security review and penetration test to Milestone 3.

Links are pinned:

- `canton-contracts` at [`2c3260c`](https://github.com/OpenZeppelin/canton-contracts/tree/2c3260cd6b32af050f16992bd64bfde9e08b35d2).
- `canton-dex` at [`8fe688d`](https://github.com/OpenZeppelin/canton-dex/tree/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced).
- `canton-specs` at [`6de91d4`](https://github.com/OpenZeppelin/canton-specs/tree/6de91d4b75ed7d04cc5d342d7dc0cadd1348d04f).

> [!NOTE]
> Draft. Items marked ⏳ are not delivered yet. Replace each `TODO` with its evidence and update the pinned commits before submission.

## Delivery elements

### Reference Implementations

| Proposal item | Delivered as | Location |
| --- | --- | --- |
| Reference Implementation 1: Privacy-Preserving DEX, working reference code | A permissioned constant-product DEX in one repository: Daml contracts (pool factory, pools, venue delegation, settlement), a Fastify backend for onboarding, quotes, request intake and batch settlement, a TypeScript client SDK, and a LocalNet stack (Canton, Splice, PostgreSQL, Keycloak, Wallet Gateway) that starts with one command | [canton-dex](https://github.com/OpenZeppelin/canton-dex/tree/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced), [app/contracts/](https://github.com/OpenZeppelin/canton-dex/tree/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced/app/contracts), [app/backend/](https://github.com/OpenZeppelin/canton-dex/tree/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced/app/backend), [app/client/](https://github.com/OpenZeppelin/canton-dex/tree/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced/app/client) |
| | Tests: Daml Script tests for the contracts, and end-to-end scenarios that drive the running LocalNet stack through Keycloak, the client SDK and a CIP-0103 wallet (onboarding, pool discovery, liquidity, settlement, swaps, faucet) | [app/contracts/tests/](https://github.com/OpenZeppelin/canton-dex/tree/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced/app/contracts/tests), [app/e2e/README.md](https://github.com/OpenZeppelin/canton-dex/blob/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced/app/e2e/README.md) |
| Reference Implementation 1: architecture documentation | Reference architecture report, and the implementation design with the contract flows | [dex.md (reference architecture)](https://github.com/OpenZeppelin/canton-specs/blob/6de91d4b75ed7d04cc5d342d7dc0cadd1348d04f/docs/reference-architectures/dex.md), [dex.md (implementation)](https://github.com/OpenZeppelin/canton-dex/blob/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced/docs/dex.md), [contract flows](https://github.com/OpenZeppelin/canton-dex/tree/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced/docs/contracts/flows) |
| Reference Implementation 1: demo front-end | React front-end for traders (onboarding and KYC, wallet connection with the MetaMask Canton Snap or a CIP-0103 wallet, test-token faucet, deposit, withdrawal, swap, account activity) and for the venue operator (KYC review, pool pause and resume, request lists) | [app/frontend/](https://github.com/OpenZeppelin/canton-dex/tree/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced/app/frontend) |
| Reference Implementation 1: threat model | ⏳ TODO: threat model document | [canton-specs#159](https://github.com/OpenZeppelin/canton-specs/issues/159) |

### Contracts Library

| Proposal item | Delivered as | Location |
| --- | --- | --- |
| Vaults | An asynchronous vault on Token Standard V2, in five packages: `openzeppelin-api-async-vault-v1` (the interface), `openzeppelin-async-vault-types-v1` (the stored records), `openzeppelin-async-vault-utils` (the deposit, redeem and settlement bodies as functions over the consumer's templates), `openzeppelin-async-vault-v1` (the templates), and `openzeppelin-async-vault-permits-v1` (deposit permits) | [packages/vault/](https://github.com/OpenZeppelin/canton-contracts/tree/2c3260cd6b32af050f16992bd64bfde9e08b35d2/packages/vault) |
| | Examples: a custom vault built on the utils, and a fund flow | [examples/vault/](https://github.com/OpenZeppelin/canton-contracts/tree/2c3260cd6b32af050f16992bd64bfde9e08b35d2/examples/vault) |
| Modular Hooks | Hook points in the token and vault utils. A deployer supplies a rule at each hook: the token `HoldingOps` record controls how holdings are funded, delivered and returned, and the vault `VaultPolicy` record runs `authorizeDeposit`, `checkPrice` and `checkFills` | [token-cip112-utils README](https://github.com/OpenZeppelin/canton-contracts/blob/2c3260cd6b32af050f16992bd64bfde9e08b35d2/packages/token/token-cip112-utils/README.md), [async-vault-utils README, Hooks](https://github.com/OpenZeppelin/canton-contracts/blob/2c3260cd6b32af050f16992bd64bfde9e08b35d2/packages/vault/async-vault-utils/README.md#hooks) |
| Roles Based Access Control | `openzeppelin-scoped-authorization-grant-v1`: an authority grants a party one exact operation on one resource, with optional validity bounds, revocation and renunciation. Application choices check the grant against their own policy | [packages/access/scoped-authorization-grant-v1/](https://github.com/OpenZeppelin/canton-contracts/tree/2c3260cd6b32af050f16992bd64bfde9e08b35d2/packages/access/scoped-authorization-grant-v1) |
| | Example: a treasury with proposer, approver and executor roles and separation of duties | [examples/treasury-rbac-v1/](https://github.com/OpenZeppelin/canton-contracts/tree/2c3260cd6b32af050f16992bd64bfde9e08b35d2/examples/treasury-rbac-v1) |
| Timelock and Pause | Timelock: `openzeppelin-api-timelock-v1` and `openzeppelin-timelock-utils`. Pause: `openzeppelin-api-pausable-v1` and `openzeppelin-pausable-utils` | [packages/security/](https://github.com/OpenZeppelin/canton-contracts/tree/2c3260cd6b32af050f16992bd64bfde9e08b35d2/packages/security) |
| | Examples: a timelocked treasury, a pausable registry and vault, and the retrofit of pause into a deployed package | [examples/timelock/](https://github.com/OpenZeppelin/canton-contracts/tree/2c3260cd6b32af050f16992bd64bfde9e08b35d2/examples/timelock), [examples/pausable/](https://github.com/OpenZeppelin/canton-contracts/tree/2c3260cd6b32af050f16992bd64bfde9e08b35d2/examples/pausable) |

### Security

| Proposal item | Delivered as | Location |
| --- | --- | --- |
| Security audits of Milestone 1 library code (audit report published) | Audit of the Milestone 1 token packages. Each finding has a fix pull request, for example M-01 and M-03 | [merged audit fixes](https://github.com/OpenZeppelin/canton-contracts/pulls?q=is%3Apr+is%3Amerged+audit), [M-01 (#79)](https://github.com/OpenZeppelin/canton-contracts/pull/79), [M-03 (#143)](https://github.com/OpenZeppelin/canton-contracts/pull/143) |
| | ⏳ TODO: publish the report in the audits index | [audits/](https://github.com/OpenZeppelin/canton-contracts/tree/2c3260cd6b32af050f16992bd64bfde9e08b35d2/audits), [canton-specs#122](https://github.com/OpenZeppelin/canton-specs/issues/122) |
| Continuous coverage and AI-Security Agent | The coverage gate runs on every push and fails on any template or choice that no test reaches. CodeQL runs on every push | [check-coverage.sh](https://github.com/OpenZeppelin/canton-contracts/blob/2c3260cd6b32af050f16992bd64bfde9e08b35d2/scripts/check-coverage.sh), [test coverage workflow](https://github.com/OpenZeppelin/canton-contracts/actions/workflows/test.yml) |
| | ⏳ TODO: AI-Security Agent evidence | |

### Developer Enablement

| Proposal item | Delivered as | Location |
| --- | --- | --- |
| Marketing and community activations | ⏳ TODO: M2 release activations, Canton News developer section, community feedback session | [canton-specs#231](https://github.com/OpenZeppelin/canton-specs/issues/231), [canton-specs#233](https://github.com/OpenZeppelin/canton-specs/issues/233), [canton-specs#232](https://github.com/OpenZeppelin/canton-specs/issues/232) |
| Dedicated Technical Account Manager | ⏳ TODO | |
| Leadership meeting | ⏳ TODO | |

## Acceptance criteria

| Criterion | Status | Evidence |
| --- | --- | --- |
| DEX Reference Implementation demonstrable on LocalNet/DevNet: pool creation, liquidity provision, swap execution, and fee collection | 🟡 | `make docker-run` starts the stack on LocalNet. Pool creation: the operator proposes each pool through `PoolFactory_ProposePool` with a locked seed, and `dvv` accepts it with `PoolProposal_Accept`; the demo bootstrap creates two pools this way ([Bootstrap.daml](https://github.com/OpenZeppelin/canton-dex/blob/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced/app/demo/daml/Bootstrap.daml)). Liquidity and swaps settle at the quoted amounts in the end-to-end scenarios ([app/e2e/](https://github.com/OpenZeppelin/canton-dex/tree/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced/app/e2e)). Fee collection: each swap keeps `feeBps` of its input in the reserves, which raises the redemption value of LP tokens ([swap arithmetic](https://github.com/OpenZeppelin/canton-dex/blob/8fe688dc8b24bf2e619429fd5e9cc7edb1044ced/docs/dex.md)). TODO: DevNet deployment, or confirm that LocalNet is enough; demo recording |
| Demo front-end functional for core DEX flows | 🟡 | A browser run on LocalNet on 15 December 2026 completed sign-up, KYC review, wallet linking, faucet claims, deposit, withdrawal, swap, and pool pause and resume. Pool creation is not in the front-end. TODO: fix the open front-end issues from that run, and decide whether pool creation needs a front-end flow |
| Architecture documentation includes integration patterns for custody, compliance, and risk management systems | 🟡 | The reference architecture covers custody (funds stay locked on-ledger with a trader-controlled exit), compliance (off-ledger screening before each settlement, optional registry-level seizure, KYC/KYB at onboarding) and authority ([dex.md](https://github.com/OpenZeppelin/canton-specs/blob/6de91d4b75ed7d04cc5d342d7dc0cadd1348d04f/docs/reference-architectures/dex.md)). TODO: an integration patterns section for custody, compliance and risk management systems ([canton-specs#157](https://github.com/OpenZeppelin/canton-specs/issues/157)) |
| Threat model identifies and documents attack vectors specific to DEX on Canton | ⏳ | TODO ([canton-specs#159](https://github.com/OpenZeppelin/canton-specs/issues/159)) |
| Vault, Hooks, RBAC, and Timelock/Pause library components pass >90% code coverage with full CI integration | ✅ 100% | The coverage gate measures all 13 production packages of canton-contracts, including the vault, access, timelock and pause packages, and reports no template or choice that no test reaches. The `ci` and `test coverage` workflows pass at `2c3260c` ([ci](https://github.com/OpenZeppelin/canton-contracts/actions/runs/49560393959), [test coverage](https://github.com/OpenZeppelin/canton-contracts/actions/runs/49560394041)) |
| Educational materials on building DeFi protocols on Canton published alongside the RI | ⏳ | TODO: tutorials and guides for the DEX release ([canton-specs#229](https://github.com/OpenZeppelin/canton-specs/issues/229)), and the docs coverage check ([canton-specs#230](https://github.com/OpenZeppelin/canton-specs/issues/230)) |
| M1 security audit report published with all critical and high findings resolved | 🟡 | The fix pull requests are merged. TODO: confirm that no critical or high finding is open, and link the published report ([canton-specs#122](https://github.com/OpenZeppelin/canton-specs/issues/122)) |
| Library and RI code published in public GitHub repositories under MIT license | ⏳ | [canton-contracts](https://github.com/OpenZeppelin/canton-contracts) is public under MIT. `canton-dex` is under MIT. TODO: make `canton-dex` public before submission, so that the committee can open its links |
