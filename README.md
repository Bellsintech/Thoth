# Thoth Price Oracle

A sophisticated decentralized price oracle for the Stacks blockchain that introduces **Cross-Chain Liquidity Incentive Optimization** - automatically adjusting DeFi protocol rewards based on real-time market conditions and cross-chain liquidity flows.

## Overview

Thoth goes beyond traditional price oracles by using aggregated price data to dynamically optimize yield farming incentives across DeFi protocols. This creates an intelligent feedback loop where price discovery drives capital allocation, making liquidity flow to where it's most needed in the ecosystem.

## Key Features

### Novel DeFi Innovation: Dynamic Yield Optimization
- **Automated Incentive Adjustment**: Dynamically modifies yield farming rewards based on cross-chain liquidity imbalances
- **Volatility-Based Multipliers**: Increases rewards during high volatility periods to attract stabilizing liquidity
- **Cross-Chain Intelligence**: Integrates Ethereum and Bitcoin liquidity data to optimize Stacks-based yields
- **Protocol Integration**: Seamlessly works with ALEX, StackSwap, Arkadiko, and other major DeFi platforms

### Advanced Price Aggregation
- **Multi-Oracle Consensus**: Requires minimum 3 oracles for price consensus with reputation weighting
- **Time-Weighted Average Pricing (TWAP)**: Manipulation-resistant pricing over 24-hour windows
- **Circuit Breakers**: Automatic protection against extreme price movements (10% threshold)
- **Staleness Protection**: Rejects price data older than 1 hour (144 blocks)

### Security & Governance
- **Oracle Staking**: 10 STX minimum stake requirement with slashing for malicious behavior
- **Reputation Scoring**: Dynamic oracle reputation based on accuracy and consistency
- **Emergency Controls**: Admin pause functionality for crisis management
- **Slashing Mechanism**: 10% penalty for malicious oracles redistributed to reward pool

### Cross-Chain Arbitrage Detection
- **Real-Time Opportunity Identification**: Detects profitable price discrepancies across chains
- **Automated Profit Calculation**: Accounts for fees and provides net profit estimates
- **Expiry Management**: 12-hour window for arbitrage opportunity execution
- **MEV Protection**: Fair opportunity distribution to prevent front-running

## Architecture

### Core Components

**Oracle Management Layer**
- Oracle registration and deregistration with stake management
- Reputation tracking and performance monitoring
- Slashing enforcement and reward distribution

**Price Aggregation Engine**
- Multi-source price collection and validation
- Weighted average calculation based on oracle reputation
- Circuit breaker activation for extreme movements
- TWAP maintenance for historical price tracking

**Yield Optimization System**
- Cross-chain liquidity analysis
- Volatility factor calculation
- Protocol-specific multiplier adjustment
- Real-time incentive optimization

**Arbitrage Detection Module**
- Cross-chain price comparison
- Profit opportunity calculation
- Expiry-based opportunity management
- Execution tracking and analytics

### Data Structures

**Oracle Registry**
```clarity
{
  is-active: bool,
  reputation-score: uint,
  last-update: uint,
  stake-amount: uint,
  slash-count: uint
}
```

**Price Feeds**
```clarity
{
  current-price: uint,
  last-update: uint,
  update-count: uint,
  total-volume: uint,
  is-circuit-breaker-active: bool
}
```

**Liquidity Metrics**
```clarity
{
  liquidity-ratio: uint,
  yield-multiplier: uint,
  cross-chain-factor: uint,
  last-optimization: uint
}
```

## Usage

### For Oracle Operators

**Register as Oracle**
```clarity
(contract-call? .thoth register-oracle u10000000) ;; Stake 100 STX
```

**Submit Price Data**
```clarity
(contract-call? .thoth submit-price "STX" u200000000 u9500 u1000000)
;; asset-id: "STX", price: $2.00, confidence: 95%, volume: 1M
```

**Deregister Oracle**
```clarity
(contract-call? .thoth deregister-oracle)
```

### For DeFi Protocols

**Get Current Price**
```clarity
(contract-call? .thoth get-price "STX")
```

**Get TWAP**
```clarity
(contract-call? .thoth get-twap "STX" u3456) ;; 24-hour TWAP
```

**Get Yield Optimization Data**
```clarity
(contract-call? .thoth get-liquidity-metrics "STX" "ALEX_DEX")
```

### For Traders & Arbitrageurs

**Check Arbitrage Opportunities**
```clarity
(contract-call? .thoth get-arbitrage-opportunity u123)
```

**Monitor Price Feeds**
```clarity
(contract-call? .thoth get-price-data "BTC")
```

### For Administrators

**Emergency Pause**
```clarity
(contract-call? .thoth toggle-system-pause)
```

**Update Parameters**
```clarity
(contract-call? .thoth update-parameters u20000000 u1500) ;; 200 STX min stake, 15% slash rate
```

**Slash Malicious Oracle**
```clarity
(contract-call? .thoth slash-oracle 'SP1ABCD... "Price manipulation detected")
```

## Contract Functions

### Public Functions

| Function | Purpose | Access |
|----------|---------|--------|
| `register-oracle` | Register new oracle with stake | Anyone |
| `deregister-oracle` | Remove oracle and return stake | Oracle owner |
| `submit-price` | Submit price data for aggregation | Active oracles |
| `slash-oracle` | Penalize malicious oracle | Admin only |
| `toggle-system-pause` | Emergency pause/resume | Admin only |
| `update-admin` | Transfer admin privileges | Admin only |
| `update-parameters` | Modify system parameters | Admin only |
| `initialize-feeds` | Setup initial price feeds | Admin only |

### Read-Only Functions

| Function | Purpose | Returns |
|----------|---------|---------|
| `get-price` | Current asset price | Price in 8 decimals |
| `get-price-data` | Complete price feed info | Full price metadata |
| `get-twap` | Time-weighted average price | TWAP over specified window |
| `get-oracle-info` | Oracle details and stats | Oracle information |
| `get-liquidity-metrics` | Yield optimization data | Protocol incentive data |
| `get-arbitrage-opportunity` | Arbitrage opportunity details | Opportunity metadata |
| `get-contract-stats` | Overall contract statistics | System metrics |

## Economic Model

### Oracle Incentives
- **Staking Rewards**: Distributed from slashing penalties and protocol fees
- **Reputation Benefits**: Higher reputation increases reward share
- **Performance Bonuses**: Additional rewards for consistent, accurate submissions

### Yield Optimization Economics
- **Dynamic Multipliers**: 1x to 2x yield adjustments based on market conditions
- **Cross-Chain Premiums**: Up to 50% bonus yields when attracting liquidity from other chains
- **Volatility Bonuses**: Higher rewards during market stress to maintain stability

### Arbitrage Economics
- **Profit Sharing**: 5% of detected arbitrage profits flow to oracle reward pool
- **Gas Optimization**: Batched transactions reduce execution costs
- **MEV Protection**: Fair opportunity distribution prevents value extraction

## Integration Examples

### ALEX DEX Integration
```clarity
;; Get optimal yield multiplier for STX pairs
(let ((metrics (unwrap! (contract-call? .thoth get-liquidity-metrics "STX" "ALEX_DEX") (err u1))))
  (get yield-multiplier metrics)) ;; Returns current optimal multiplier
```

### Arkadiko Vault Integration
```clarity
;; Get reliable STX price for liquidations
(let ((price (unwrap! (contract-call? .thoth get-price "STX") (err u1))))
  (check-liquidation-threshold price collateral-amount))
```

### StackSwap Pool Integration
```clarity
;; Use TWAP for manipulation-resistant pricing
(let ((twap (unwrap! (contract-call? .thoth get-twap "BTC" u1440) (err u1))))
  (calculate-pool-value twap pool-reserves))
```

## Security Considerations

### Oracle Security
- **Minimum Stake**: Economic incentive alignment through 10 STX minimum stake
- **Slashing Risk**: 10% penalty for malicious behavior deters bad actors
- **Reputation System**: Long-term reputation building encourages honest participation
- **Consensus Requirements**: Minimum 3 oracles prevents single points of failure

### Price Feed Security
- **Circuit Breakers**: Automatic halt on 10% price movements prevents manipulation
- **Staleness Checks**: 1-hour maximum age ensures fresh data
- **TWAP Smoothing**: Historical averaging reduces impact of flash manipulation
- **Multi-Source Validation**: Cross-validation across multiple oracle sources

### Smart Contract Security
- **Admin Controls**: Emergency pause capability for crisis management
- **Parameter Bounds**: Validated ranges for all configurable parameters
- **Access Control**: Function-level permissions prevent unauthorized actions
- **State Isolation**: Clean separation between read and write operations

## Future Roadmap

### Phase 1: Core Deployment
- Launch on Stacks mainnet with STX, BTC, ETH price feeds
- Onboard initial oracle operators
- Integrate with major DeFi protocols

### Phase 2: Cross-Chain Expansion
- Add support for additional cryptocurrencies
- Implement cross-chain bridge price feeds
- Launch cross-chain arbitrage execution

### Phase 3: Advanced Features
- Machine learning-based yield optimization
- Automated market maker integration
- Decentralized governance implementation

### Phase 4: Ecosystem Growth
- Third-party oracle integration
- API and SDK development
- Analytics dashboard and tools


## Contact

For technical questions, integration support, or partnership opportunities, please reach out through our official channels.

---

*Thoth represents the next evolution in decentralized price oracles, moving beyond simple price discovery to intelligent capital allocation optimization. By combining reliable price feeds with dynamic yield optimization, Thoth helps build a more efficient and responsive DeFi ecosystem on Stacks.*