# Nullpools

![Nullpools product and architecture concept](./assets/nullpools-concept-banner.png)

**Privacy pools for any compatible token pair. Powered by Starknet shielded accounts, EVM and Solana connectivity, programmable execution, community liquidity, and cross-source routing.**

Nullpools combines permissionless markets, programmable Uniswap v4 execution, community-owned liquidity, and a privacy account layer built around Starknet Shadow Accounts and STRK20.

## What Nullpools brings together

- **Permissionless markets:** create a pool for a compatible token pair, with a distinct market identity and configurable behavior.
- **Programmable liquidity:** Uniswap v4 Pools and Hooks, Meteora DLMM, Orca Whirlpools, and Raydium AMM/CLMM.
- **Community liquidity:** support multiple independent liquidity providers, positions, and pool-level fee allocation.
- **Cross-source routing:** compare Nullpools pools, KyberSwap, Matcha, Meteora, Orca, and Raydium routes.
- **Shielded accounts:** use Starknet Shadow Accounts with STRK20 private notes, commitments, proofs, and nullifiers.
- **Connected networks:** Robinhood Chain, Ethereum, Base, BNB Chain, Solana, and Starknet.
- **Long-term security research:** explore quantum-resistant signatures and identity design.

## Protocol architecture

```mermaid
flowchart TB
    subgraph Access["Wallets and accounts"]
        EVMWallet["EVM wallets"]
        SolanaWallet["Solana wallets"]
        Shadow["Starknet Shadow Account"]
        STRK20["STRK20 shielded account"]
        Shadow <--> STRK20
    end

    subgraph App["Nullpools application"]
        Client["Web client"]
        Markets["Market directory"]
        Client --> Markets
    end

    subgraph Market["Markets and programmable pools"]
        Factory["Permissionless pool creation"]
        Registry["Market registry"]
        V4["Uniswap v4 PoolManager"]
        Hook["Pool-specific v4 Hook"]
        LPs["Independent LP positions"]
        Factory --> Registry
        Registry --> V4
        V4 <--> Hook
        LPs --> V4
    end

    subgraph Routing["Cross-source routing"]
        Router["Route aggregator"]
        Internal["Nullpools Pools"]
        Kyber["KyberSwap"]
        Matcha["Matcha"]
        Meteora["Meteora DLMM"]
        Orca["Orca Whirlpools"]
        Raydium["Raydium AMM / CLMM"]
        Selection["Quote comparison and route selection"]
        Router --> Internal
        Router --> Kyber
        Router --> Matcha
        Router --> Meteora
        Router --> Orca
        Router --> Raydium
        Internal --> Selection
        Kyber --> Selection
        Matcha --> Selection
        Meteora --> Selection
        Orca --> Selection
        Raydium --> Selection
    end

    subgraph Settlement["Cross-chain settlement"]
        Vault["EVM vault and execution"]
        LZ["LayerZero V2"]
        OApp["Starknet OApp"]
        Backed["Backed NullToken"]
        Vault --> LZ --> OApp --> Backed --> STRK20
    end

    subgraph Networks["Network connectivity"]
        RH["Robinhood Chain"]
        ETH["Ethereum"]
        Base["Base"]
        BNB["BNB Chain"]
        Solana["Solana"]
    end

    EVMWallet --> Client
    SolanaWallet --> Client
    Client --> Factory
    Client --> Router
    Selection --> Vault
    RH --> Vault
    ETH --> Vault
    Base --> Vault
    BNB --> Vault
    SolanaWallet --> Solana
    OApp --> Shadow
```

## Flow 1 — create a market and add liquidity

```mermaid
sequenceDiagram
    actor Creator
    actor LP as Liquidity provider
    participant App as Nullpools app
    participant Factory as Pool factory
    participant Registry as Market registry
    participant Hook as Uniswap v4 Hook
    participant Pool as Uniswap v4 pool

    Creator->>App: Select token pair and pool parameters
    App->>Factory: Create market
    Factory->>Registry: Register market identity and configuration
    Factory->>Pool: Initialize pool
    Pool->>Hook: Attach programmable execution logic
    LP->>App: Choose market and liquidity position
    App->>Pool: Add liquidity
    Pool-->>Registry: Update market liquidity state
    Registry-->>App: Publish market and position data
```

## Flow 2 — compare routes and execute

```mermaid
flowchart LR
    Intent["Token pair and trade amount"] --> Quotes["Request executable quotes"]
    Quotes --> Internal["Nullpools Pools"]
    Quotes --> Kyber["KyberSwap"]
    Quotes --> Matcha["Matcha"]
    Quotes --> Meteora["Meteora DLMM"]
    Quotes --> Orca["Orca Whirlpools"]
    Quotes --> Raydium["Raydium AMM / CLMM"]
    Internal --> Compare["Compare output, fees, impact, and route requirements"]
    Kyber --> Compare
    Matcha --> Compare
    Meteora --> Compare
    Orca --> Compare
    Raydium --> Compare
    Compare --> Choose["Select route"]
    Choose --> Wallet["Wallet approval"]
    Wallet --> Execute["Execute through selected source"]
    Execute --> Receipt["Transaction receipt and settlement result"]
```

## Flow 3 — shield assets through a Starknet Shadow Account

```mermaid
sequenceDiagram
    actor User
    participant Wallet as EVM wallet
    participant Vault as EVM vault
    participant LZ as LayerZero V2
    participant OApp as Starknet OApp
    participant Token as Backed NullToken
    participant STRK20 as STRK20
    participant Shadow as Starknet Shadow Account

    User->>Wallet: Map wallet to Shadow Account
    User->>Wallet: Approve asset deposit or selected route
    Wallet->>Vault: Submit transaction
    Vault->>LZ: Send authenticated settlement message
    LZ->>OApp: Deliver message
    OApp->>OApp: Check peer, asset, recipient, and replay state
    OApp->>Token: Mint backed token representation
    User->>STRK20: Authorize screened private-note credit
    Token->>STRK20: Deposit backed representation
    STRK20->>Shadow: Credit private note
    Shadow-->>User: Show shielded account balance
```

## Flow 4 — spend or redeem a private note

```mermaid
flowchart LR
    Shadow["Starknet Shadow Account"] --> Note["Select private note"]
    Note --> Proof["Create wallet-authorized proof"]
    Proof --> Nullifier["Consume note nullifier"]
    Nullifier --> Action{"Choose action"}
    Action -->|Private swap| Route["Execute selected market or route"]
    Route --> Output["Receive and shield output note"]
    Action -->|Unshield| Release["Request screened release"]
    Release --> Claim["Release backed token representation"]
    Claim --> Destination["Route or redeem to connected network"]
```

## Networks and account layers

| Layer | Networks and components |
|---|---|
| EVM connectivity | Robinhood Chain · Ethereum · Base · BNB Chain |
| Solana liquidity | [Meteora DLMM](https://docs.meteora.ag/) · [Orca Whirlpools](https://docs.orca.so/) · [Raydium AMM/CLMM](https://docs.raydium.io/) |
| Privacy account | Starknet Shadow Account · STRK20 |
| Programmable liquidity | Uniswap v4 Pools · Uniswap v4 Hooks · Meteora DLMM · Orca Whirlpools · Raydium AMM/CLMM |
| EVM routing | KyberSwap · Matcha |
| Cross-chain messaging | LayerZero V2 |

## Repositories

- [`.github` — organization profile and project diagrams](https://github.com/nullpoolscom/.github)
- [`nullpools-web` — web application and wallet experience](https://github.com/nullpoolscom/nullpools-web)
- [`nullpools-api-client` — OpenAPI contract and generated client packages](https://github.com/nullpoolscom/nullpools-api-client)
- [`nullpools-evm` — Solidity markets, Hooks, routing, and vaults](https://github.com/nullpoolscom/nullpools-evm)
- [`nullpools-starknet` — Cairo adapter and backed-token contracts](https://github.com/nullpoolscom/nullpools-starknet)
- [`nullpools-zk-research` — Circom privacy research](https://github.com/nullpoolscom/nullpools-zk-research)
- [`nullpools-docs` — protocol and integration documentation](https://github.com/nullpoolscom/nullpools-docs)

## Links

- [Website](https://nullpools.com)
- [X.com/nullpoolsdotcom](https://x.com/nullpoolsdotcom)
