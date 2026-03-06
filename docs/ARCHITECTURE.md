# Architecture

> System architecture for Mainframe SDK — the TypeScript SDK for the Mainframe protocol.

The SDK is a layered TypeScript library published to npm (`@maikers/mainframe-sdk`) that enables developers to create, manage, and interact with AI agents backed by verified Solana NFT collections. It wraps the on-chain Mainframe program with a high-level API, providing client-side XChaCha20 encryption, Arweave storage, and tiered affiliate revenue.

## Component Diagram

The SDK is structured as a layered architecture. The public-facing `MainframeSDK` class delegates to six internal services. Framework integrations (Wallet Adapter, Anchor) provide quick-start entry points for React and server-side apps.

```mermaid
graph TB
    subgraph Consumer["Consumer Application"]
        App["React / Node.js App"]
        WA["Wallet Adapter"]
        Anchor["Anchor Provider"]
    end

    subgraph SDK["@maikers/mainframe-sdk"]
        Entry["MainframeSDK<br/>index.ts"]
        Core["SDK Core<br/>sdk.ts"]

        subgraph Integrations["Quick Start Integrations"]
            WAInt["walletAdapter()"]
            AnchorInt["anchor()"]
        end

        subgraph Services["Service Layer"]
            Program["ProgramService<br/>Anchor TX builder"]
            Encryption["EncryptionService<br/>XChaCha20-Poly1305"]
            Storage["StorageService<br/>Arweave metadata"]
            Collection["CollectionService<br/>NFT verification"]
            DataAccess["DataAccessService<br/>Cached reads"]
            Events["EventService<br/>On-chain listeners"]
            WalletSvc["WalletService<br/>Multi-wallet support"]
        end
    end

    subgraph External["Solana Ecosystem"]
        Mainframe["Mainframe Program<br/>mnfm211..."]
        SolanaRPC["Solana RPC"]
        Arweave["Arweave Gateway"]
    end

    App --> Entry
    WA --> WAInt
    Anchor --> AnchorInt
    WAInt --> Core
    AnchorInt --> Core

    Core --> Program
    Core --> Encryption
    Core --> Storage
    Core --> Collection
    Core --> DataAccess
    Core --> Events
    Core --> WalletSvc

    Program --> Mainframe
    DataAccess --> SolanaRPC
    Storage --> Arweave
    Events --> SolanaRPC
    Collection --> SolanaRPC
```

## Sequence Diagram — Agent Creation

Creating an agent involves multiple steps. The SDK first checks NFT collection verification, then encrypts private agent configuration with XChaCha20-Poly1305 (the protocol never sees unencrypted data). The encrypted config is uploaded to Arweave for permanent storage. Finally, an on-chain transaction registers the agent, splitting the activation fee between the protocol treasury and the optional affiliate.

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant SDK as MainframeSDK
    participant Coll as CollectionService
    participant Enc as EncryptionService
    participant Store as StorageService
    participant Prog as ProgramService
    participant Chain as Mainframe Program
    participant Arweave as Arweave

    Dev->>SDK: createAgent(nftMint, config, options)

    SDK->>Coll: verifyCollection(nftMint)
    Coll->>Chain: Fetch NFT metadata
    Chain-->>Coll: Collection.verified = true
    Coll-->>SDK: Verified ✓

    SDK->>Enc: encrypt(agentConfig)
    Enc->>Enc: Generate nonce (24 bytes)
    Enc->>Enc: XChaCha20-Poly1305 encrypt
    Enc-->>SDK: {ciphertext, nonce}

    SDK->>Store: upload(encryptedConfig)
    Store->>Arweave: Store encrypted data
    Arweave-->>Store: txId (permanent URI)
    Store-->>SDK: arweaveUri

    SDK->>Prog: buildCreateAgentTx(nftMint, arweaveUri, fee)
    Prog-->>SDK: Transaction

    SDK->>Dev: Sign transaction
    Dev->>Chain: Submit transaction
    Chain->>Chain: Split fee (treasury + affiliate)
    Chain-->>SDK: Agent PDA created

    SDK-->>Dev: {agentAccount, txSignature}
```

## Module UML — Service Layer

All services receive the Solana connection and wallet via the SDK constructor. `ProgramService` wraps Anchor for transaction building. `EncryptionService` is purely client-side with zero network calls. `DataAccessService` provides cached reads with configurable TTLs to hit the 10K+ ops/min target.

```mermaid
classDiagram
    class MainframeSDK {
        +connection: Connection
        +wallet: WalletAdapter
        +initialize(walletName): void
        +createAgent(mint, config, opts): AgentResult
        +getAgent(account): Agent
        +deactivateAgent(account): TxResult
        +events: EventService
    }

    class ProgramService {
        -program: Program
        +createAgent(mint, uri, fee): Transaction
        +deactivateAgent(account): Transaction
        +getProtocolConfig(): ProtocolConfig
    }

    class EncryptionService {
        +encrypt(data, key): EncryptedPayload
        +decrypt(payload, key): object
        -deriveKey(password): CryptoKey
    }

    class StorageService {
        +upload(data): ArweaveURI
        +fetch(uri): object
    }

    class CollectionService {
        +verifyCollection(mint): boolean
        +getCollectionInfo(mint): CollectionInfo
        +isGenesisCollection(mint): boolean
    }

    class DataAccessService {
        -cache: Map
        -ttl: number
        +getAgent(account): Agent
        +getAgents(owner): Agent[]
    }

    class EventService {
        +onAgentCreated(cb): Unsubscribe
        +onAffiliatePaid(cb): Unsubscribe
        +removeAllListeners(): void
    }

    MainframeSDK --> ProgramService
    MainframeSDK --> EncryptionService
    MainframeSDK --> StorageService
    MainframeSDK --> CollectionService
    MainframeSDK --> DataAccessService
    MainframeSDK --> EventService
    ProgramService --> EncryptionService : encrypt before TX
    ProgramService --> StorageService : upload metadata
```

---

## Core Services

### Encryption Service
- **Client-side encryption** using libsodium XChaCha20-Poly1305
- **Dual access keyring** for user + protocol wallet access
- **NFT binding** via associated data in AEAD encryption
- **Key derivation** from Ed25519 to Curve25519 for sealed boxes

### Storage Service
- **Arweave permanent storage** for immutable metadata storage  
- **Production-ready** with permanent data guarantees
- **Intelligent caching** with multi-tier TTL expiration
- **Transaction signing** and posting to Arweave network

**NOTE**: IPFS support was removed in v1.0.5. Arweave is the only storage provider, ensuring permanent, immutable metadata storage for production agents.

### Program Service
- **Anchor program integration** for Solana transactions
- **PDA derivation** for agent accounts and protocol config
- **Fee calculation** with collection-based discounts
- **Event parsing** from transaction logs

### Wallet Service
- **Multi-wallet support** (Phantom, Solflare, Backpack, Glow)
- **Transaction signing** with user approval
- **Auto-reconnection** to previously connected wallets
- **Mobile wallet** deep link support

### Event Service
- **Real-time monitoring** of on-chain events
- **WebSocket connection** to mainframe-node for off-chain events
- **Event filtering** and subscription management
- **Historical event** queries

## Production Utilities

### Security Layer
- **Rate Limiter**: Per-user request throttling with sliding window
- **Circuit Breaker**: Automatic failure detection and recovery
- **Security Middleware**: Operation-level validation and audit logging
- **Input Sanitizer**: XSS/SQL injection protection and file validation
- **Audit Logger**: Complete security event tracking and analysis

### Performance Layer
- **Connection Pool**: Intelligent RPC connection management
- **LRU Cache**: Multi-tier caching with real cache hit/miss tracking
- **Batch Processor**: Smart operation batching with retry logic
- **Metrics Collector**: Real-time performance monitoring
- **Memory Manager**: Automatic resource optimization and cleanup

### Monitoring Layer
- **Resource Monitor**: System health checks and alerting
- **Structured Logger**: Production-grade logging with rotation
- **Performance Dashboard**: Real-time metrics and visualization
- **Health Check System**: Automated system status monitoring

## Package Exports

The SDK provides multiple import paths for different use cases:

```typescript
// Main SDK
import { MainframeSDK, createMainnetSDK } from "@maikers/mainframe-sdk";

// Integration utilities
import {
  AnchorMainframeSDK,
  WalletAdapterMainframeSDK,
  ToolkitMainframeSDK,
} from "@maikers/mainframe-sdk/integrations";

// Specific integrations
import { createAnchorMainframeSDK } from "@maikers/mainframe-sdk/integrations/anchor";
import { createWalletAdapterSDK } from "@maikers/mainframe-sdk/integrations/wallet-adapters";

// Testing utilities
import { createTestSDK, TestFixtures } from "@maikers/mainframe-sdk/testing";
```

## Advanced Integration Examples

### Anchor Framework + Priority Fees

```typescript
import { AnchorProvider } from "@coral-xyz/anchor";
import { createAnchorMainframeSDK } from "@maikers/mainframe-sdk/integrations/anchor";

const provider = new AnchorProvider(connection, wallet, {
  commitment: "confirmed",
});
const sdk = createAnchorMainframeSDK(provider, {
  protocolWallet: "PROTOCOL_KEY",
});

await sdk.initializeWithProvider(provider);

const result = await sdk.createAgentWithPriorityFee(
  nftMint,
  agentConfig,
  5000,
  600000
);
```

### React Hook Pattern

```typescript
import { useMainframeSDK } from "@maikers/mainframe-sdk/integrations/wallet-adapters";

function AgentDashboard() {
  const { sdk, isReady, error } = useMainframeSDK();

  const createAgent = async () => {
    if (!sdk) return;
    const result = await sdk.createAgent(nftMint, agentConfig);
  };

  if (!isReady) return <div>Connecting...</div>;
  if (error) return <div>Error: {error.message}</div>;

  return <button onClick={createAgent}>Create Agent</button>;
}
```

### Batch Operations

```typescript
import { ToolkitMainframeSDK } from "@maikers/mainframe-sdk/integrations";

const sdk = new ToolkitMainframeSDK(config);

await sdk.batchAgentOperations([
  { type: "create", nftMint: "NFT1", agentConfig: config1 },
  { type: "create", nftMint: "NFT2", agentConfig: config2 },
  { type: "pause", agentAccount: "AGENT1" },
]);
```

### Versioned Transactions

```typescript
const versionedTx = await sdk.createVersionedTransaction(nftMint, agentConfig, {
  priorityFee: 10000,
  lookupTables: [lookupTablePubkey],
});

const signature = await wallet.sendTransaction(versionedTx, connection);
```

## Protocol Configuration

### On-Chain Config Integration (v1.2.0+)

The SDK automatically fetches protocol configuration from the blockchain during initialization:

```typescript
// Protocol config cached on initialization
const sdk = createMainnetSDK({ ... });
await sdk.initialize("Phantom");

// Access cached protocol config
const config = sdk.getProtocolConfig();
console.log("Treasury addresses:", config.treasuryAddresses);
console.log("Fee structure:", config.fees);
console.log("Distribution:", config.distribution);

// Manually refresh from blockchain
await sdk.refreshProtocolConfig();
```

**Includes:**
- Treasury wallet addresses (protocol, validator, network)
- Fee structure for all operations
- Distribution percentages (basis points)
- Partner collection discounts
- Genesis collection (zero fees)
- Protocol pause status
