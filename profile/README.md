<div align="center">

<img src="./assets/hero.svg" alt="Nullpools: post-quantum shadow pools for every EVM chain" width="100%">

<a href="https://nullpools.com"><img alt="web nullpools.com" src="https://img.shields.io/badge/web-nullpools.com-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://x.com/nullpoolsdotcom"><img alt="X nullpoolsdotcom" src="https://img.shields.io/badge/X-nullpoolsdotcom-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-docs"><img alt="accounts ML-DSA FIPS 204" src="https://img.shields.io/badge/accounts-ML--DSA%20FIPS%20204-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-starknet"><img alt="ledger Starknet" src="https://img.shields.io/badge/ledger-Starknet-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-docs/blob/main/CHAINS.md"><img alt="chains 40+ EVM" src="https://img.shields.io/badge/chains-40%2B%20EVM-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-evm"><img alt="vault same address everywhere" src="https://img.shields.io/badge/vault-same%20address%20everywhere-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-relayer"><img alt="relayers permissionless" src="https://img.shields.io/badge/relayers-permissionless-0d1117?style=flat-square&labelColor=24292f"></a>
<br>
<a href="https://github.com/nullpoolscom/nullpools-evm/blob/main/LICENSE"><img alt="license MIT" src="https://img.shields.io/badge/license-MIT-2f6b1f?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-evm"><img alt="solidity 0.8.26" src="https://img.shields.io/badge/solidity-0.8.26-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-starknet"><img alt="cairo 2.14" src="https://img.shields.io/badge/cairo-2.14-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://voyager.online/contract/0x02e783bb4048cc218c921ad426f479ebf3b29c6091e1cc32b00e93f537d688e1#events"><img alt="source verified on Voyager" src="https://img.shields.io/badge/source-verified%20on%20Voyager-0d1117?style=flat-square&labelColor=24292f"></a>
<a href="https://github.com/nullpoolscom/nullpools-starknet/actions/workflows/ci.yml"><img alt="starknet ledger CI" src="https://github.com/nullpoolscom/nullpools-starknet/actions/workflows/ci.yml/badge.svg"></a>

**Signs** every order from a post-quantum account that is separate from your wallet.<br>
**Executes** through open relayers, so your wallet never signs a swap.<br>
**Settles** in one ownerless vault per chain, at the same address everywhere.

[Website](https://nullpools.com) · [App](https://nullpools.com/app) · [Docs](https://github.com/nullpoolscom/nullpools-docs) · [Chains](#supported-chains) · [Repositories](#repositories) · [X](https://x.com/nullpoolsdotcom)

<img src="./assets/stats.svg" alt="40+ EVM chains, 1 ownerless vault per chain, ML-DSA signatures, 12 of 12 ledger tests, 1% pool fee" width="100%">

<sub><em>contract not audited yet, try with small amounts first</em></sub>

</div>

## What it does

- **Permissionless pools.** Create a shadow pool for any token pair, seed it with liquidity and earn from every swap. No listing and no approval.
- **Post-quantum accounts.** Nullpools is post-quantum first. Your account is an off-chain ML-DSA (FIPS 204) key derived from 24 recovery words and kept encrypted in your browser, not a wallet. Its id is the hash of the ML-DSA-44 public key, and every withdrawal, swap and liquidity action needs a valid signature from that key.
- **Ownerless vault.** One shared pool contract per chain. No owner, no proxy, no pause, no admin. Only an account's own signature moves its funds.
- **Open relayer network.** There is no default relayer. Anyone with gas can execute a posted order from the Feed in the app, or run the relayer bot, and earn the fee the user signed. If no relayer picks an order up, you can submit it yourself.
- **Any EVM chain.** More than 40 chains are supported out of the box with public RPCs only. Anyone can deploy the pool on a chain from their own wallet by paying the one-time gas.
- **Two ways to swap.** Route through a Nullpools pool (1% pool fee), or through an aggregator with no pool fee: KyberSwap and 0x (Matcha) on EVM chains where they list the chain. You see both quotes before you sign.
- **Two fees, both shown before you sign.** A pool swap fee (1% of the output, split 10% pool creator, 20% treasury, 70% liquidity providers) and the relayer fee, which is locked into your signature.

**Two ways to fund an account:**

- **Direct deposit.** Your wallet calls the vault. It is the simplest path, but the deposit event records your wallet next to your account, so the two are linked on-chain.
- **Private route.** Funds travel through an exchange route and arrive from a one-time wallet, so nothing on-chain links your account to your wallet. It takes minutes and charges the exchange's fees.

Balances and vault events are public on-chain either way.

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
2. **Deposit** a token into the shared pool of a chain, directly from your wallet or through the private route.
3. **Sign** an order (swap, add or remove liquidity, withdraw, claim fees) in your browser.
4. **Relay.** The signed order is posted to the public Starknet ledger, which only carries messages. Any relayer can pick it up.
5. **Settle.** The relayer submits it to the pool. The pool verifies the ML-DSA signature on-chain, executes, and pays the relayer fee.

Money moves in one place only: the shared pool contract on each EVM chain. Your key, the relayers and the Starknet ledger carry signed messages.

## What Starknet does

Starknet is the public order ledger for every EVM chain Nullpools runs on.

- **Orders are posted there.** A signed order (swap, add or remove liquidity, withdraw, claim fees) is written to the [ledger contract](https://voyager.online/contract/0x02e783bb4048cc218c921ad426f479ebf3b29c6091e1cc32b00e93f537d688e1#events) as an on-chain event. The same ledger serves all 40 EVM chains, and each order names its chain and vault.
- **Any relayer can run them.** Relayers read the Feed or the ledger events directly, execute the order on the EVM vault and earn the fee the user signed. Nobody needs permission, and there is no default relayer.
- **It holds no funds.** The ledger has no owner, no upgrade and no token balance. It does not verify signatures; the EVM vault does, on-chain, before it moves anything.
- **It is not where privacy comes from.** Orders on the ledger are public. What keeps a trade unlinked to your wallet is the ML-DSA shadow account, because no wallet address appears on the trade, and funding through the private route leaves no on-chain link between wallet and account. Starknet is also the middle hop of that private route.

## Deployed contracts

| Contract | Network | Address |
|---|---|---|
| Vault | Every EVM chain, same address (CREATE2) | [`0xC33f5be802489609fFeeB08A7d983303e3700000`](https://robinhoodchain.blockscout.com/address/0xC33f5be802489609fFeeB08A7d983303e3700000) · [BscScan](https://bscscan.com/address/0xC33f5be802489609fFeeB08A7d983303e3700000) · [Etherscan](https://etherscan.io/address/0xC33f5be802489609fFeeB08A7d983303e3700000) |
| ML-DSA verifier | Robinhood Chain, BNB Chain, Ethereum | [`0xf1C3036CBA2416Ee9F3C56757C7f4e61Dea261a9`](https://robinhoodchain.blockscout.com/address/0xf1C3036CBA2416Ee9F3C56757C7f4e61Dea261a9) · [BscScan](https://bscscan.com/address/0xf1C3036CBA2416Ee9F3C56757C7f4e61Dea261a9) · [Etherscan](https://etherscan.io/address/0xf1C3036CBA2416Ee9F3C56757C7f4e61Dea261a9) |
| Keccak helper | Robinhood Chain, BNB Chain, Ethereum | [`0x16587b95220e5A25471884095260321a5fcA6C05`](https://robinhoodchain.blockscout.com/address/0x16587b95220e5A25471884095260321a5fcA6C05) · [BscScan](https://bscscan.com/address/0x16587b95220e5A25471884095260321a5fcA6C05) · [Etherscan](https://etherscan.io/address/0x16587b95220e5A25471884095260321a5fcA6C05) |
| Ledger | Starknet mainnet | [`0x02e783bb4048cc218c921ad426f479ebf3b29c6091e1cc32b00e93f537d688e1`](https://voyager.online/contract/0x02e783bb4048cc218c921ad426f479ebf3b29c6091e1cc32b00e93f537d688e1#events) |

The vault address is the same on every chain because it is deployed with CREATE2. The vault has code only on chains where it has been activated; today that is Ethereum (chain id 1), Robinhood Chain (4663), BNB Chain (56), Base (8453), Ink (57073) and Elysium. Ledger class hash: [`0x206fca493b2839c63714fc55f458715a117aebaa7714e60a3de87346cf4efd2`](https://voyager.online/class/0x206fca493b2839c63714fc55f458715a117aebaa7714e60a3de87346cf4efd2).

## Supported chains

<img src="./assets/chains.svg" alt="40+ supported EVM chains" width="100%">

<details><summary>List as text</summary>

Robinhood Chain · Ethereum · HyperEVM · Elysium · BNB Chain · Base · Polygon · Arbitrum · Optimism · Linea · Scroll · ApeChain · Mantle · Mode · Zora · Taiko · Manta Pacific · Fraxtal · Ink · Unichain · World Chain · Soneium · Kaia · opBNB · Katana · Avalanche · Gnosis · Celo · Sonic · Cronos · Moonbeam · Moonriver · Aurora · Sei · Berachain · Flare · Core · Monad · Arc · Stable · Plasma

</details>

**Solana: coming soon.**

A chain must run Cancun opcodes (the verifier uses `MCOPY`) and have the standard CREATE2 proxy. See the [chain list](https://github.com/nullpoolscom/nullpools-docs/blob/main/CHAINS.md).

## Repositories

| Repository | What it holds |
|---|---|
| [`nullpools-web`](https://github.com/nullpoolscom/nullpools-web) | Web app and public site: accounts, pools, swaps, liquidity, chain deployment |
| [`nullpools-evm`](https://github.com/nullpoolscom/nullpools-evm) | Solidity vault and pools, ML-DSA verifier integration, deploy scripts, chain registry, tests |
| [`nullpools-relayer`](https://github.com/nullpoolscom/nullpools-relayer) | Optional relayer bot: watches signed orders and submits them for the fee |
| [`nullpools-api`](https://github.com/nullpoolscom/nullpools-api) | Backend: RPC proxy, quotes, signed-order feed, market index, private-route proxy. No accounts, no keys, no funds |
| [`nullpools-api-client`](https://github.com/nullpoolscom/nullpools-api-client) | OpenAPI contract and generated clients |
| [`nullpools-docs`](https://github.com/nullpoolscom/nullpools-docs) | Protocol guide, architecture, vault design, chain list, security |
| [`nullpools-starknet`](https://github.com/nullpoolscom/nullpools-starknet) | Cairo ledger on Starknet: a mailbox that carries signed orders. Holds no funds, no owner, no upgrade |
| [`nullpools-zk-research`](https://github.com/nullpoolscom/nullpools-zk-research) | Archived Circom experiments from earlier designs |
| [`.github`](https://github.com/nullpoolscom/.github) | This organization profile |

## Links

- [Website](https://nullpools.com)
- [X: @nullpoolsdotcom](https://x.com/nullpoolsdotcom)
- [GitHub: nullpoolscom](https://github.com/nullpoolscom)
