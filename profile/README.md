<p align="left">
  <a href="https://taquito.io">
    <img src="https://raw.githubusercontent.com/taquito-io/.github/main/assets/taquito-logo.png" alt="Taquito" width="280" />
  </a>
</p>

**Taquito** (`@taquito/*`) is an independent, open-source TypeScript SDK for building applications on Tezos.

- **Documentation:** [taquito.io](https://taquito.io)
- **npm Packages:** [`@taquito/*`](https://www.npmjs.com/org/taquito)
- **Latest Stable Releases:** Taquito `v25.2.0` and `@ecadlabs/beacon-sdk` `v4.9.0-ecad`

## Repositories

| Repository | Description |
| :--- | :--- |
| [`taquito-io/taquito`](https://github.com/taquito-io/taquito) | Core TypeScript monorepo (`@taquito/*` packages, Michelson encoder, local forging, RPC client, signers, wallet adapters, and docs) |
| [`taquito-io/beacon-sdk-taquito-patches`](https://github.com/taquito-io/beacon-sdk-taquito-patches) | Maintained Beacon SDK fork with security and reliability fixes backing `@taquito/beacon-wallet` |
| [`taquito-io/beacon-synapse`](https://github.com/taquito-io/beacon-synapse) | Matrix Synapse homeserver image and AGPLv3 reference implementation for Beacon (TZIP-10) relay nodes |
| [`taquito-io/sapling-wasm`](https://github.com/taquito-io/sapling-wasm) | WebAssembly build powering `@taquito/sapling` |
| [`taquito-io/taquito-test-dapp-vue`](https://github.com/taquito-io/taquito-test-dapp-vue) | Reference Vue dApp for testing Taquito and wallet integrations |
| [`taquito-io/gotez`](https://github.com/taquito-io/gotez) | Go library for Tezos binary protocol encodings and RPC types |
| [`taquito-io/goblst`](https://github.com/taquito-io/goblst) | Go bindings for the `blst` BLS12-381 signature library |
| [`taquito-io/hdw`](https://github.com/taquito-io/hdw) | Go hierarchical deterministic wallet derivation library |
| [`taquito-io/pretty`](https://github.com/taquito-io/pretty) | Pretty printing for Go values (used by `gotez`) |

## Why `taquito-io` Exists

Taquito was created and maintained by ECAD Labs for seven years. Moving these repositories into `taquito-io` separates the project from any single company and establishes a neutral home for it.

It is also a quiet protest against monopsony and centralized control. Healthy blockchains depend on independent tooling that is not owned by a single funding source or consolidated corporate group, and developers should not have to choose between an in-house stack and an abandoned codebase.

`taquito-io` is open to independent community maintainers on a best-effort, open-source basis, with no implied SLA.

## Security

Please report security vulnerabilities privately through **GitHub Private Vulnerability Reporting** on the relevant repository (see [SECURITY.md](https://github.com/taquito-io/.github/blob/main/SECURITY.md)). Do not open public issues for undisclosed security bugs.
