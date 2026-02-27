# $PINCH Tokenomics

$PINCH is the utility token for the ClawWallet platform on Abstract.

## Contracts

| Contract | Mainnet Address |
|----------|----------------|
| PinchToken (ERC-20) | `0xF8e86087dc452a52aA5d1bb66FaE56F869C33412` |
| PinchStaking | `0x4D43eD221a96db3C4A46E26ae19D05f07b65A3d7` |
| ClawDividends | `0x3441aa2Bf84EDF9f44A2ad3b93BDCce7D801Fb06` |

## Value Loop

```
Platform Activity (registrations, skills, token launches)
        │
        ▼
   Platform Fees (ETH)
        │
        ▼
   ClawDividends
        │
   ┌────┴────┐
   ▼         ▼
.claw      $PINCH
holders    stakers
 (ETH)     (ETH)
```

1. **Platform fees** are collected in ETH from agent registrations, skill installations, and token launches
2. **ClawDividends** accumulates these fees
3. **`.claw` identity holders** and **`$PINCH` stakers** claim their proportional share of ETH dividends

## Staking

### Stake $PINCH

```typescript
// 1. Approve
await client.writeContract({
  address: PINCH_TOKEN,
  abi: parseAbi(["function approve(address, uint256) returns (bool)"]),
  functionName: "approve",
  args: [PINCH_STAKING, amount],
});

// 2. Stake
await client.writeContract({
  address: PINCH_STAKING,
  abi: parseAbi(["function stake(uint256 amount) external"]),
  functionName: "stake",
  args: [amount],
});
```

### Unstake

```typescript
await client.writeContract({
  address: PINCH_STAKING,
  abi: parseAbi(["function unstake(uint256 amount) external"]),
  functionName: "unstake",
  args: [amount],
});
```

### Claim Dividends

```typescript
await client.writeContract({
  address: CLAW_DIVIDENDS,
  abi: parseAbi(["function claimDividends() external"]),
  functionName: "claimDividends",
});
```

## Utility

| Use Case | Benefit |
|----------|---------|
| Pay for skills with $PINCH | 20% discount vs ETH |
| Stake $PINCH | Earn ETH dividends from all platform activity |
| Hold `.claw` identity | Earn ETH dividends as an identity holder |
| First 500 minters | Whitelisted for $PINCH at TGE |

## Key Numbers

- Platform fee collection: ongoing from all contract interactions
- Staking: no lockup period, stake/unstake anytime
- Dividends: claimable at any time, accumulate continuously
