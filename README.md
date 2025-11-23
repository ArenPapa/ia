# Proposed Tables & Data Structures

## Database Schema Overview

The BlockchainAPP utilizes a hybrid storage architecture combining **CoreData** (on-device persistence), **in-memory hash tables** (performance), and **blockchain storage** (immutability). Below are all data structures organized by functional domain.

---

## 1. BLOCKCHAIN CORE TABLES

### 1.1 Blocks Table
**Storage:** CoreData + In-Memory HashMap
**Primary Key:** `hash` (String, SHA-256)

| Field | Type | Description | Indexed |
|-------|------|-------------|---------|
| hash | String(64) | SHA-256 block hash | PRIMARY KEY |
| index | UInt64 | Sequential block number | YES |
| timestamp | Double | Unix timestamp (seconds) | YES |
| parentHash | String(64) | Reference to parent block | YES |
| leftChildHash | String(64)? | Left child in binary tree | NO |
| rightChildHash | String(64)? | Right child in binary tree | NO |
| merkleRoot | String(64) | Transaction merkle root | NO |
| nonce | UInt64 | Proof-of-work nonce | NO |
| difficulty | UInt32 | Mining difficulty | NO |
| position | Enum | TreePosition (.root, .left, .right) | NO |
| height | UInt32 | Distance from genesis | YES |
| transactions | [Transaction] | Embedded transaction array | NO |
| proposer | String | Validator who created block | NO |

**Relationships:**
- `parentHash` → `Blocks.hash` (Many-to-One)
- `leftChildHash` → `Blocks.hash` (One-to-One)
- `rightChildHash` → `Blocks.hash` (One-to-One)

**Indexes:**
```sql
CREATE INDEX idx_blocks_index ON Blocks(index);
CREATE INDEX idx_blocks_timestamp ON Blocks(timestamp);
CREATE INDEX idx_blocks_parent ON Blocks(parentHash);
CREATE INDEX idx_blocks_height ON Blocks(height);
```

---

### 1.2 Transactions Table
**Storage:** Embedded in Blocks + Mempool (In-Memory)
**Primary Key:** `id` (UUID)

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | UUID | Unique transaction identifier | PRIMARY KEY |
| fromAddress | String(42) | Sender wallet address | NOT NULL |
| toAddress | String(42) | Recipient wallet address | NOT NULL |
| amount | Double | Transfer amount (8 decimals) | >= 0 |
| fee | Double | Transaction fee | >= 0 |
| timestamp | Double | Creation timestamp | NOT NULL |
| type | Enum | TransactionType (16 types) | NOT NULL |
| data | JSON | Additional metadata | NULL |
| signature | String? | Cryptographic signature | NULL |
| blockHash | String(64)? | Containing block hash | FOREIGN KEY |

**Transaction Types:**
```swift
enum TransactionType {
    case transfer, nftMint, nftTransfer, stakeDeposit, stakeWithdraw,
         tokenBurn, stakingReward, validatorReward, supplyAdjustment,
         stockPurchase, stockSale, dataStorage, aiRecommendation,
         rwaRealEstateMint, rwaPhysicalItemMint, rwaTransfer, rwaUpdate
}
```

**Indexes:**
```sql
CREATE INDEX idx_tx_from ON Transactions(fromAddress);
CREATE INDEX idx_tx_to ON Transactions(toAddress);
CREATE INDEX idx_tx_timestamp ON Transactions(timestamp);
CREATE INDEX idx_tx_type ON Transactions(type);
CREATE INDEX idx_tx_block ON Transactions(blockHash);
```

---

### 1.3 Account Balances Table
**Storage:** In-Memory HashMap + Periodic Snapshots to CoreData
**Primary Key:** `address`

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| address | String(42) | Wallet address | PRIMARY KEY |
| balance | Double | Liquid token balance | 0.0 |
| stakedBalance | Double | Locked staking balance | 0.0 |
| nonce | UInt64 | Transaction counter | 0 |
| lastUpdated | Double | Last balance change timestamp | NOW() |

**Constraints:**
```sql
CHECK (balance >= 0)
CHECK (stakedBalance >= 0)
UNIQUE (address)
```

---

### 1.4 NFT Ownership Table
**Storage:** In-Memory HashMap + Blockchain Records
**Primary Key:** `nftId`

| Field | Type | Description |
|-------|------|-------------|
| nftId | String(64) | Unique NFT token ID |
| ownerAddress | String(42) | Current owner address |
| creatorAddress | String(42) | Original minter |
| metadata | JSON | NFT properties (title, description, image) |
| type | Enum | NFTType (.standard, .realEstate, .physicalItem) |
| isListed | Boolean | Marketplace listing status |
| listPrice | Double? | Sale price if listed |
| royaltyPercentage | Double | Creator royalty (0-100%) |
| mintTimestamp | Double | Creation timestamp |
| mintTransactionId | UUID | Original mint transaction |

---

## 2. STAKING SYSTEM TABLES

### 2.1 Staking Positions Table
**Storage:** CoreData + Active Positions In-Memory
**Primary Key:** `id`

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | UUID | Position identifier | PRIMARY KEY |
| userAddress | String(42) | Staker wallet address | NOT NULL |
| amount | Double | Staked token amount | >= 10.0 |
| stakingPeriodDays | Int | Lock-up duration (7/30/90/180/365) | IN (7,30,90,180,365) |
| apy | Double | Annual percentage yield | 0.05-0.18 |
| multiplier | Double | Reward multiplier | 1.0-2.5 |
| startTimestamp | Double | Staking start time | NOT NULL |
| maturityTimestamp | Double | Unlock time | NOT NULL |
| lastRewardTimestamp | Double | Last reward calculation | NOT NULL |
| accumulatedRewards | Double | Unclaimed rewards | >= 0 |
| isCompounding | Boolean | Auto-reinvest flag | DEFAULT TRUE |
| transactionId | UUID | Stake deposit transaction | FOREIGN KEY |
| status | Enum | .active, .matured, .withdrawn | NOT NULL |

**Indexes:**
```sql
CREATE INDEX idx_stake_user ON StakingPositions(userAddress);
CREATE INDEX idx_stake_status ON StakingPositions(status);
CREATE INDEX idx_stake_maturity ON StakingPositions(maturityTimestamp);
```

---

### 2.2 Staking Rewards History Table
**Storage:** CoreData (Append-Only Log)
**Primary Key:** Composite (`positionId`, `timestamp`)

| Field | Type | Description |
|-------|------|-------------|
| positionId | UUID | Staking position reference |
| userAddress | String(42) | Beneficiary address |
| rewardAmount | Double | Tokens awarded |
| timestamp | Double | Reward distribution time |
| rewardType | Enum | .daily, .compound, .final |
| transactionId | UUID | On-chain reward transaction |

---

## 3. DPoS CONSENSUS TABLES

### 3.1 Delegates Table
**Storage:** In-Memory + Periodic Persistence
**Primary Key:** `address`

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| id | UUID | Delegate identifier | PRIMARY KEY |
| address | String(42) | Validator wallet address | UNIQUE |
| totalVotes | Double | Cumulative vote weight | >= 0 |
| votedBy | JSON | Map of voter → vote amount | {} |
| registeredAt | Double | Registration timestamp | NOT NULL |
| lastBlockProduced | Double | Last block creation time | NULL |
| blocksProduced | Int | Total blocks created | >= 0 |
| missedBlocks | Int | Missed block count | >= 0 |
| isActive | Boolean | Validator status | DEFAULT TRUE |
| rewardsEarned | Double | Lifetime validator rewards | >= 0 |
| reputationScore | Double | Performance metric (0-1) | 0.0-1.0 |

**Constraints:**
```sql
CHECK (totalVotes >= 100.0) -- Minimum stake to be delegate
CHECK (isActive = FALSE OR blocksProduced > 0)
```

---

### 3.2 Votes Table
**Storage:** In-Memory HashMap
**Primary Key:** `voter`

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| voter | String(42) | Voting address | PRIMARY KEY |
| delegate | String(42) | Delegate address | FOREIGN KEY |
| amount | Double | Staked vote amount | >= 10.0 |
| timestamp | Double | Vote cast time | NOT NULL |

**Relationships:**
```sql
FOREIGN KEY (delegate) REFERENCES Delegates(address)
UNIQUE (voter) -- One vote per address
```

---

## 4. WALLET & CRYPTOGRAPHY TABLES

### 4.1 HD Wallet Keys Table
**Storage:** Encrypted Keychain (iOS Secure Enclave)
**Primary Key:** `derivationPath`

| Field | Type | Description | Encrypted |
|-------|------|-------------|-----------|
| mnemonic | String | BIP39 seed phrase (12/24 words) | ✓ |
| seed | Data(64) | 512-bit master seed | ✓ |
| masterPrivateKey | Data(32) | BIP32 root private key | ✓ |
| masterChainCode | Data(32) | BIP32 root chain code | ✓ |
| derivationPath | String | BIP44 path (e.g., m/44'/0'/0'/0/0) | ✗ |
| childPrivateKey | Data(32) | Derived private key | ✓ |
| childPublicKey | Data(33) | Compressed public key | ✗ |
| address | String(42) | Cryptocurrency address | ✗ |
| coinType | Int | BIP44 coin type (0=BTC, 60=ETH, etc.) | ✗ |
| lastUsed | Double | Last transaction timestamp | ✗ |

**Security:**
```swift
// Keychain attributes
kSecAttrAccessible: kSecAttrAccessibleWhenUnlockedThisDeviceOnly
kSecAttrSynchronizable: false
kSecUseDataProtectionKeychain: true
```

---

### 4.2 Addresses Table
**Storage:** In-Memory + UserDefaults
**Primary Key:** Composite (`coinType`, `addressIndex`)

| Field | Type | Description |
|-------|------|-------------|
| coinType | Int | BIP44 coin type |
| coinSymbol | String(10) | Currency symbol (BTC, ETH, etc.) |
| addressIndex | UInt32 | Address number (0, 1, 2, ...) |
| address | String(42) | Generated address |
| publicKey | String | Hex-encoded public key |
| derivationPath | String | Full BIP44 path |
| balance | Double | Address balance |
| transactionCount | Int | Number of transactions |
| createdAt | Double | Address generation time |

---

## 5. AI/ML TRADING TABLES

### 5.1 Trading Predictions Table
**Storage:** CoreData (Training Data + History)
**Primary Key:** `id`

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Prediction identifier |
| symbol | String(10) | Trading pair (AAPL, BTC, etc.) |
| timestamp | Double | Prediction time |
| modelType | Enum | .neural, .lstm, .transformer, .rl, .quantum |
| predictedPriceChange | Double | Predicted % change |
| confidence | Double | Model confidence (0-1) |
| actualPriceChange | Double? | Realized % change (for backtesting) |
| features | JSON | Input feature vector (50 dims) |
| action | Enum | .hold, .buy, .sell |

**Indexes:**
```sql
CREATE INDEX idx_pred_symbol ON TradingPredictions(symbol);
CREATE INDEX idx_pred_timestamp ON TradingPredictions(timestamp);
CREATE INDEX idx_pred_model ON TradingPredictions(modelType);
```

---

### 5.2 Neural Network Weights Table
**Storage:** CoreData (Model Persistence)
**Primary Key:** `modelId`

| Field | Type | Description |
|-------|------|-------------|
| modelId | UUID | Model identifier |
| modelName | String | Descriptive name |
| architecture | JSON | Layer configuration |
| weights | Data | Serialized weight matrices |
| biases | Data | Serialized bias vectors |
| optimizer | JSON | Adam optimizer state (m, v) |
| trainingEpochs | Int | Total training iterations |
| loss | Double | Current loss value |
| accuracy | Double | Validation accuracy |
| createdAt | Double | Model creation time |
| lastUpdated | Double | Last training timestamp |

---

### 5.3 Trading Signals Table
**Storage:** In-Memory + CoreData History
**Primary Key:** `id`

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Signal identifier |
| symbol | String(10) | Trading pair |
| timestamp | Double | Signal generation time |
| action | Enum | .buy, .sell, .hold |
| expectedReturn | Double | Predicted % return |
| confidence | Double | Ensemble confidence (0-1) |
| risk | Enum | .low, .medium, .high |
| reasoning | String | AI explanation |
| executed | Boolean | Whether trade was executed |
| executionPrice | Double? | Actual trade price |
| profitLoss | Double? | Realized P&L |

---

## 6. P2P NETWORK TABLES

### 6.1 Peers Table
**Storage:** In-Memory (Volatile)
**Primary Key:** `nodeId`

| Field | Type | Description |
|-------|------|-------------|
| nodeId | String(32) | Unique node identifier |
| address | String | WebSocket URL |
| version | String | P2P protocol version |
| capabilities | [String] | Supported features array |
| lastSeen | Double | Last heartbeat timestamp |
| reputation | Double | Peer reliability score (0-1) |
| latency | Double? | Average ping time (ms) |
| messagesReceived | Int | Message count from peer |
| messagesSent | Int | Message count to peer |
| status | Enum | .connected, .disconnected, .reconnecting |

---

### 6.2 Messages Log Table
**Storage:** CoreData (Debug/Audit Trail)
**Primary Key:** `id`

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Message identifier |
| type | Enum | .handshake, .blockBroadcast, .transactionBroadcast, etc. |
| senderId | String(32) | Originating node |
| receiverId | String(32) | Destination node |
| payload | Data | Message content |
| timestamp | Double | Message time |
| direction | Enum | .incoming, .outgoing |

---

## 7. NFT MARKETPLACE TABLES

### 7.1 NFT Metadata Table
**Storage:** IPFS + CoreData Cache
**Primary Key:** `tokenId`

| Field | Type | Description |
|-------|------|-------------|
| tokenId | String(64) | Unique NFT identifier |
| type | Enum | .standard, .realEstate, .physicalItem |
| title | String(255) | NFT name |
| description | Text | Detailed description |
| imageUrl | String | IPFS image hash |
| creatorAddress | String(42) | Minter address |
| ownerAddress | String(42) | Current owner |
| royaltyPercentage | Double | Creator royalty (0-25%) |
| mintedAt | Double | Creation timestamp |
| properties | JSON | Type-specific attributes |

---

### 7.2 Real Estate NFT Properties Table
**Storage:** JSON in NFT Metadata
**Nested Structure**

| Field | Type | Description |
|-------|------|-------------|
| propertyType | Enum | Residential, Commercial, Industrial, Land, etc. |
| condition | Enum | New, Excellent, Good, Fair, etc. |
| address | JSON | Full property address |
| coordinates | JSON | GPS lat/long |
| squareFootage | Double | Interior area |
| lotSize | Double | Land area |
| yearBuilt | Int | Construction year |
| bedrooms | Int | Number of bedrooms |
| bathrooms | Double | Number of bathrooms |
| parkingSpaces | Int | Parking capacity |
| amenities | [String] | Features array (pool, gym, etc.) |
| purchasePrice | Double | Original price |
| marketValue | Double | Current appraised value |
| propertyTax | Double | Annual tax |
| parcelNumber | String | APN identifier |
| titleDeedNumber | String | Legal document number |
| zoningType | String | Zoning classification |
| floodZone | Boolean | Flood risk flag |
| photos | [String] | IPFS image hashes |
| virtualTourUrl | String? | 3D tour link |

---

### 7.3 Physical Item NFT Properties Table
**Storage:** JSON in NFT Metadata
**Nested Structure**

| Field | Type | Description |
|-------|------|-------------|
| itemCategory | Enum | Luxury, Jewelry, Art, Collectibles, etc. |
| condition | Enum | New, Excellent, Good, etc. |
| brand | String | Manufacturer name |
| model | String | Model number |
| serialNumber | String? | Unique serial |
| manufactureDate | Double? | Production date |
| purchaseDate | Double? | Acquisition date |
| purchasePrice | Double? | Original cost |
| appraisalValue | Double? | Current value |
| authenticationType | Enum | Professional, COA, Serial, etc. |
| certificateNumber | String? | Authentication cert |
| provenance | Text | Ownership history |
| storageLocation | String? | Physical location |
| insuranceValue | Double? | Insured amount |
| photos | [String] | IPFS image hashes |
| documents | [String] | IPFS document hashes |

---

## 8. LAUNCHPAD TABLES

### 8.1 Token Projects Table
**Storage:** CoreData + In-Memory Active Projects
**Primary Key:** `id`

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Project identifier |
| projectName | String(100) | Token name |
| tokenSymbol | String(10) | Ticker symbol |
| projectType | Enum | Token, NFT, DeFi, GameFi, DAO, Metaverse |
| description | Text | Project details |
| blockchain | Enum | .solana, .ethereum, .multiChain |
| totalSupply | Double | Max token supply |
| launchPrice | Double | Initial price |
| softCap | Double | Minimum raise target |
| hardCap | Double | Maximum raise target |
| launchMethod | Enum | Fair, DutchAuction, FixedPrice, etc. |
| startTimestamp | Double | Launch start time |
| endTimestamp | Double | Launch end time |
| minInvestment | Double | Min purchase amount |
| maxInvestment | Double | Max purchase amount |
| platformFee | Double | Ziwio platform fee (ZWO) |
| marketplaceFee | Double | Transaction fee % |
| raisedAmount | Double | Current funds raised |
| participantCount | Int | Number of investors |
| contractAddress | String? | Deployed contract |
| status | Enum | .upcoming, .active, .completed, .cancelled |

---

### 8.2 Token Investments Table
**Storage:** CoreData
**Primary Key:** `id`

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Investment identifier |
| projectId | UUID | Token project reference |
| investorAddress | String(42) | Investor wallet |
| amountInvested | Double | Investment amount (ZWO) |
| tokensAllocated | Double | Tokens to receive |
| vestingSchedule | JSON? | Release schedule |
| timestamp | Double | Investment time |
| transactionId | UUID | Payment transaction |

---

## 9. PAYMENT & FIAT TABLES

### 9.1 Payment Transactions Table
**Storage:** CoreData (Audit Trail)
**Primary Key:** `id`

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Payment identifier |
| userId | String(42) | User wallet address |
| provider | Enum | .moonpay, .stripe, .applePay |
| paymentMethod | Enum | .card, .bankTransfer, .applePay |
| fiatAmount | Double | Fiat currency amount |
| fiatCurrency | String(3) | Currency code (USD, EUR, etc.) |
| cryptoAmount | Double | Cryptocurrency amount |
| cryptoSymbol | String(10) | Crypto purchased |
| status | Enum | .pending, .completed, .failed, .refunded |
| providerTransactionId | String? | External reference |
| timestamp | Double | Payment time |
| completedAt | Double? | Completion time |
| errorMessage | String? | Failure reason |

---

## 10. SYSTEM CONFIGURATION TABLES

### 10.1 User Settings Table
**Storage:** UserDefaults + Keychain (Sensitive)
**Primary Key:** `userId`

| Field | Type | Description |
|-------|------|-------------|
| userId | String(42) | User wallet address |
| biometricEnabled | Boolean | Face ID / Touch ID |
| autoLockTimeout | Int | Seconds until lock |
| defaultCurrency | String(3) | Display currency |
| theme | Enum | .light, .dark, .auto |
| notificationsEnabled | Boolean | Push notification flag |
| priceAlerts | JSON | Alert configurations |
| language | String(5) | Locale (en-US, etc.) |

---

### 10.2 App Metadata Table
**Storage:** UserDefaults
**Singleton Record**

| Field | Type | Description |
|-------|------|-------------|
| appVersion | String | Current version |
| databaseVersion | Int | Schema version number |
| lastSyncTimestamp | Double | Last blockchain sync |
| totalBlocksStored | Int | Local block count |
| totalTransactions | Int | Transaction count |
| isPersistenceEnabled | Boolean | CoreData flag |
| isP2PEnabled | Boolean | Network flag |
| seedNodes | [String] | WebSocket URLs |
| nodeId | String(32) | Local node identifier |

---

## Entity Relationship Diagram (ERD)

```
Blocks 1───────────* Transactions
  │
  └─── parentHash ───> Blocks (self-reference)
  └─── leftChildHash ───> Blocks (self-reference)
  └─── rightChildHash ───> Blocks (self-reference)

Users 1───────────* StakingPositions
Users 1───────────* Votes
Users 1───────────* NFTs (ownership)
Users 1───────────* TradingSignals

Delegates 1───────────* Votes
Delegates 1───────────* Blocks (proposer)

NFTs 1───────────* NFTMetadata
NFTs 1───────────* MarketplaceListings

TokenProjects 1───────────* Investments

Transactions *───────────1 Blocks
```

---

## Storage Size Estimates

| Table | Records (1 year) | Size per Record | Total Size |
|-------|------------------|-----------------|------------|
| Blocks | 10.5M | 2 KB | 21 GB |
| Transactions | 105M | 512 B | 54 GB |
| Account Balances | 100K | 128 B | 13 MB |
| Staking Positions | 50K | 256 B | 13 MB |
| NFTs | 250K | 4 KB | 1 GB |
| AI Predictions | 5M | 1 KB | 5 GB |
| **TOTAL** | | | **~81 GB** |

---

## Indexing Strategy

**High-Priority Indexes:**
1. `Blocks.index` (range queries for sync)
2. `Transactions.fromAddress` (user history)
3. `Transactions.timestamp` (chronological ordering)
4. `StakingPositions.maturityTimestamp` (reward distribution)
5. `Peers.lastSeen` (health monitoring)

**Composite Indexes:**
```sql
CREATE INDEX idx_tx_user_time ON Transactions(fromAddress, timestamp DESC);
CREATE INDEX idx_stake_user_status ON StakingPositions(userAddress, status);
```

---

## Data Retention Policy

| Data Type | Retention Period | Rationale |
|-----------|------------------|-----------|
| Blockchain Data | Permanent | Immutable ledger |
| Transaction History | Permanent | Audit trail |
| AI Training Data | 2 years | Model retraining |
| P2P Messages | 7 days | Debug logs only |
| Payment Records | 7 years | Legal compliance |
| Staking History | Permanent | Tax reporting |

---

## Backup Strategy

1. **Blockchain:** Merkle tree snapshots every 1000 blocks
2. **CoreData:** iCloud sync + local encrypted backup
3. **Keychain:** Device-only, no cloud sync
4. **User Settings:** Exportable JSON configuration

---

## Migration Procedures

**Schema Version Control:**
```swift
// CoreData migrations
let container = NSPersistentContainer(name: "BlockchainDB")
container.persistentStoreDescriptions.first?.shouldMigrateStoreAutomatically = true
container.persistentStoreDescriptions.first?.shouldInferMappingModelAutomatically = true
```

**Manual Migration Steps:**
1. Export user data to JSON
2. Update CoreData model (add attributes/entities)
3. Create mapping model
4. Import data with transformations
5. Validate integrity
