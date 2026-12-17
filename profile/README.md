<div align="center">

<img src="./assets/hero.svg" alt="Nullpools: post-quantum shadow pools for every EVM chain" width="100%">

<a href="https://nullpools.com"><img alt="web nullpools.com" src="https://img.shields.io/badge/web-nullpools.com-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://x.com/nullpoolsdotcom"><img alt="X nullpoolsdotcom" src="https://img.shields.io/badge/X-nullpoolsdotcom-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-docs"><img alt="accounts ML-DSA FIPS 204" src="https://img.shields.io/badge/accounts-ML--DSA%20FIPS%20204-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-starknet"><img alt="ledger Starknet" src="https://img.shields.io/badge/ledger-Starknet-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-docs/blob/main/CHAINS.md"><img alt="chains 40 EVM" src="https://img.shields.io/badge/chains-40%20EVM-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-evm"><img alt="vault same address everywhere" src="https://img.shields.io/badge/vault-same%20address%20everywhere-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-relayer"><img alt="relayers permissionless" src="https://img.shields.io/badge/relayers-permissionless-0d1117?style=flat-square&labelColor=24292f"></a>
<br>
<a href="https://github.com/nullpoolscom/nullpools-evm/blob/main/LICENSE"><img alt="license MIT" src="https://img.shields.io/badge/license-MIT-2f6b1f?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-evm"><img alt="solidity 0.8.26" src="https://img.shields.io/badge/solidity-0.8.26-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-starknet"><img alt="cairo 2.14" src="https://img.shields.io/badge/cairo-2.14-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://voyager.online/contract/0x02e783bb4048cc218c921ad426f479ebf3b29c6091e1cc32b00e93f537d688e1"><img alt="source verified on Voyager" src="https://img.shields.io/badge/source-verified%20on%20Voyager-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-starknet/actions/workflows/ci.yml"><img alt="starknet ledger CI" src="https://github.com/nullpoolscom/nullpools-starknet/actions/workflows/ci.yml/badge.svg"></a>
<a href="https://github.com/nullpoolscom/nullpools-api-client/actions/workflows/ci.yml"><img alt="api client CI" src="https://github.com/nullpoolscom/nullpools-api-client/actions/workflows/ci.yml/badge.svg"></a>

**Signs** every order from a post-quantum account that is separate from your wallet.<br>
**Executes** through open relayers, so your wallet never signs a swap.<br>
**Settles** in one ownerless vault per chain, at the same address everywhere.

[Website](https://nullpools.com) · [App](https://nullpools.com/app) · [Docs](https://github.com/nullpoolscom/nullpools-docs) · [Chains](#supported-chains) · [Repositories](#repositories) · [X](https://x.com/nullpoolsdotcom)

<img src="./assets/stats.svg" alt="40 EVM chains, 1 ownerless vault per chain, ML-DSA signatures, 12 of 12 ledger tests, 1% pool fee" width="100%">

<sub><em>contract not audited yet, try with small amounts first</em></sub>

</div>

## What it does

- **Permissionless markets.** Create a market for any token pair, seed it with liquidity and earn from every swap. No listing and no approval.
- **Post-quantum accounts.** An account is the hash of an ML-DSA-44 public key. Every withdrawal, swap and liquidity action needs a valid ML-DSA signature from that key.
- **Ownerless vault.** One shared pool contract per chain. No owner, no proxy, no pause, no admin. Only an account's own signature moves its funds.
- **Open relayer network.** Anyone with gas can relay signed orders and earn the fee the user signed. If no relayer picks an order up, you can submit it yourself.
- **Any EVM chain.** 40 chains are supported out of the box with public RPCs only. Anyone can deploy the pool on a chain from their own wallet by paying the one-time gas.
- **Two ways to swap.** Route through a Nullpools market (1% pool fee), or through an aggregator with no pool fee: KyberSwap and 0x (Matcha) on EVM chains where they list the chain. You see both quotes before you sign.
- **Two fees, both shown before you sign.** A pool swap fee (1% of the output, split 50% market creator, 20% treasury, 30% liquidity providers) and the relayer fee, which is locked into your signature.

Deposits and withdrawals are public on-chain.

## How it works

<img src="./assets/nullpools-overview.png" alt="Nullpools product and architecture overview" width="100%">

```mermaid
flowchart LR
    subgraph You
        Key["ML-DSA account<br/>(from recovery words)"]
        Wallet["EVM wallet"]
    end
    subgraph Network
        Ledger["Starknet ledger<br/>(mailbox for signed orders)"]
        Relayers["Open relayer network"]
    end
    subgraph Chain["Each EVM chain"]
        Pool["Shared pool<br/>no owner, no upgrade"]
        Verifier["ML-DSA verifier"]
    end

    Wallet -->|deposit| Pool
    Key -->|sign order| Ledger
    Ledger --> Relayers
    Relayers -->|submit order| Pool
    Pool --> Verifier
    Pool -->|settled swap| Key
```

1. **Create** an account from recovery words. It is derived locally and stays separate from your wallet.
2. **Deposit** a token into the shared pool of a chain.
3. **Sign** an order (swap, add or remove liquidity, withdraw, claim fees) in your browser.
4. **Relay.** The signed order goes to the Starknet ledger, which only carries messages. A relayer picks it up.
5. **Settle.** The relayer submits it to the pool. The pool verifies the ML-DSA signature on-chain, executes, and pays the relayer fee.

Money moves in one place only: the shared pool contract on each EVM chain. Your key, the relayers and the Starknet ledger carry signed messages.

## Deployed contracts

| Contract | Network | Address |
|---|---|---|
| Vault | Every EVM chain, same address (CREATE2) | [`0x5Bb8dfbcEb4e883B9E9C11b515A10fFe122264c9`](https://robinhoodchain.blockscout.com/address/0x5Bb8dfbcEb4e883B9E9C11b515A10fFe122264c9) |
| ML-DSA verifier | Robinhood Chain | [`0xb81140b3d460771a264E9ca7B6d02CE03cC2211C`](https://robinhoodchain.blockscout.com/address/0xb81140b3d460771a264E9ca7B6d02CE03cC2211C) |
| Keccak helper | Robinhood Chain | [`0x90206ebE9f2bf4d8F11A541bf6d451e6D826deF5`](https://robinhoodchain.blockscout.com/address/0x90206ebE9f2bf4d8F11A541bf6d451e6D826deF5) |
| Ledger | Starknet mainnet | [`0x02e783bb4048cc218c921ad426f479ebf3b29c6091e1cc32b00e93f537d688e1`](https://voyager.online/contract/0x02e783bb4048cc218c921ad426f479ebf3b29c6091e1cc32b00e93f537d688e1) |

The vault address is the same on every chain because it is deployed with CREATE2. The vault has code only on chains where it has been activated; today that is Robinhood Chain (chain id 4663). Ledger class hash: [`0x206fca493b2839c63714fc55f458715a117aebaa7714e60a3de87346cf4efd2`](https://voyager.online/class/0x206fca493b2839c63714fc55f458715a117aebaa7714e60a3de87346cf4efd2).

## Supported chains

<img src="./assets/chains.svg" alt="40 supported EVM chains" width="100%">

<details><summary>List as text</summary>

Robinhood Chain · Ethereum · HyperEVM · Elysium · BNB Chain · Base · Polygon · Arbitrum · Optimism · Linea · Scroll · Blast · Mantle · Mode · Zora · Taiko · Manta Pacific · Fraxtal · Ink · Unichain · World Chain · Soneium · Lisk · opBNB · Katana · Avalanche · Gnosis · Celo · Sonic · Cronos · Moonbeam · Moonriver · Aurora · Sei · Berachain · Flare · Core · Monad · MegaETH · Plasma

</details>

**Solana: coming soon.**

A chain must run Cancun opcodes (the verifier uses `MCOPY`) and have the standard CREATE2 proxy. See the [chain list](https://github.com/nullpoolscom/nullpools-docs/blob/main/CHAINS.md).

## Repositories

| Repository | What it holds |
|---|---|
| [`nullpools-web`](https://github.com/nullpoolscom/nullpools-web) | Web app and public site: accounts, markets, swaps, liquidity, chain deployment |
| [`nullpools-evm`](https://github.com/nullpoolscom/nullpools-evm) | Solidity vault and pools, ML-DSA verifier integration, deploy scripts, chain registry, tests |
| [`nullpools-relayer`](https://github.com/nullpoolscom/nullpools-relayer) | Relayer: watches signed orders and submits them for the fee |
| [`nullpools-api-client`](https://github.com/nullpoolscom/nullpools-api-client) | OpenAPI contract and generated client packages |
| [`nullpools-docs`](https://github.com/nullpoolscom/nullpools-docs) | Protocol guide, architecture, vault design, chain list, security |
| [`nullpools-starknet`](https://github.com/nullpoolscom/nullpools-starknet) | Cairo ledger on Starknet: a mailbox that carries signed orders. Holds no funds, no owner, no upgrade |
| [`nullpools-zk-research`](https://github.com/nullpoolscom/nullpools-zk-research) | Archived Circom experiments from earlier designs |
| [`.github`](https://github.com/nullpoolscom/.github) | This organization profile |

## Links

- [Website](https://nullpools.com)
- [X: @nullpoolsdotcom](https://x.com/nullpoolsdotcom)
- [GitHub: nullpoolscom](https://github.com/nullpoolscom)
