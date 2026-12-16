# Nullpools

![Nullpools product and architecture concept](./assets/nullpools-concept-banner.png)

**Post-quantum shadow pools for every EVM chain.**

Nullpools lets anyone launch a shadow swap pool for any token pair on any EVM-compatible chain, with no permission needed. You trade from a post-quantum ML-DSA (FIPS 204) account that is separate from your wallet. Relayers submit your orders, so your wallet never signs a swap. Funds sit in one shared pool per chain that has no owner and no way to change its code.

## What it does

- **Permissionless markets.** Create a market for any token pair, seed it with liquidity and earn from every swap. No listing and no approval.
- **Post-quantum accounts.** An account is the hash of an ML-DSA-44 public key. Every withdrawal, swap and liquidity action needs a valid ML-DSA signature from that key.
- **Ownerless vault.** One shared pool contract per chain. No owner, no proxy, no pause, no admin. Only an account's own signature moves its funds.
- **Open relayer network.** Anyone with gas can relay signed orders and earn the fee the user signed. If no relayer picks an order up, you can submit it yourself.
- **Any EVM chain.** 40 chains are supported out of the box with public RPCs only. Anyone can deploy the pool on a chain from their own wallet by paying the one-time gas.
- **Two fees, both shown before you sign.** A pool swap fee (1% of the output, split 50% market creator, 20% treasury, 30% liquidity providers) and the relayer fee, which is locked into your signature.

Deposits and withdrawals are public on-chain.

## How it works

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

## Supported chains

Robinhood Chain · Ethereum · HyperEVM · Elysium · BNB Chain · Base · Polygon · Arbitrum · Optimism · Linea · Scroll · Blast · Mantle · Mode · Zora · Taiko · Manta Pacific · Fraxtal · Ink · Unichain · World Chain · Soneium · Lisk · opBNB · Katana · Avalanche · Gnosis · Celo · Sonic · Cronos · Moonbeam · Moonriver · Aurora · Sei · Berachain · Flare · Core · Monad · MegaETH · Plasma

**Solana: coming soon.**

A chain must run Cancun opcodes (the verifier uses `MCOPY`) and have the standard CREATE2 proxy. See the [chain list](https://github.com/nullpoolscom/nullpools-docs/blob/main/CHAINS.md).

## Repositories

| Repository | What it holds |
|---|---|
| [`nullpools-web`](https://github.com/nullpoolscom/nullpools-web) | Web app and public site: accounts, markets, swaps, liquidity, chain deployment |
| [`nullpools-evm`](https://github.com/nullpoolscom/nullpools-evm) | Solidity vault and pools, ML-DSA verifier integration, deploy scripts, chain registry, tests |
| [`nullpools-relayer`](https://github.com/nullpoolscom/nullpools-relayer) | Relayer: watches signed orders and submits them for the fee |
| [`nullpools-ledger`](https://github.com/nullpoolscom/nullpools-ledger) | Cairo mailbox on Starknet that carries signed orders. Holds no funds, no owner, no upgrade |
| [`nullpools-api-client`](https://github.com/nullpoolscom/nullpools-api-client) | OpenAPI contract and generated client packages |
| [`nullpools-docs`](https://github.com/nullpoolscom/nullpools-docs) | Protocol guide, architecture, vault design, chain list, security |
| [`nullpools-starknet`](https://github.com/nullpoolscom/nullpools-starknet) | Earlier Cairo contracts (LayerZero adapter and backed tokens), kept for reference |
| [`nullpools-zk-research`](https://github.com/nullpoolscom/nullpools-zk-research) | Archived Circom experiments from earlier designs |
| [`.github`](https://github.com/nullpoolscom/.github) | This organization profile |

## Links

- [Website](https://nullpools.com)
- [X: @nullpoolsdotcom](https://x.com/nullpoolsdotcom)
- [GitHub: nullpoolscom](https://github.com/nullpoolscom)
