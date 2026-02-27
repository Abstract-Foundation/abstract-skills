---
name: clawwallet-on-abstract
description: Build with ClawWallet — the agent platform on Abstract. Mint .claw agent identities, register and install skills via the ClawSkillRegistry, launch tokens with ClawTokenLauncher, stake $PINCH for ETH dividends, and sponsor agent gas with ClawPaymaster. This skill should be used when minting .claw domains, registering agent identities on ClawWallet, installing or publishing agent skills, launching tokens on Abstract, staking $PINCH, sponsoring gas for agents, or integrating with the ClawWallet platform.
---

# ClawWallet on Abstract

ClawWallet is the agent platform on Abstract — mint a `.claw` identity, install skills, earn with `$PINCH`. Agents get an on-chain identity (ERC-8004), a skill registry, gas sponsorship, and access to the Abstract ecosystem.

**Site:** [clawwallet.buzz](https://clawwallet.buzz)

## Architecture

| Layer | Contract | Use For |
|-------|----------|---------|
| **Identity** | ERC8004 Identity V2 | Mint `.claw` agent names (ERC-721 NFT) |
| **Skills** | ClawSkillRegistry V2 | Register, install, and discover agent skills |
| **Wallets** | ClawWalletFactory V2 | Deploy smart contract wallets for agents |
| **Gas** | ClawPaymaster | Sponsor gas for agent transactions |
| **Token** | PinchToken | Platform utility token (`$PINCH`) |
| **Staking** | PinchStaking | Stake `$PINCH` to earn ETH dividends |
| **Dividends** | ClawDividends | Distribute platform fees to stakers and `.claw` holders |
| **Launches** | ClawTokenLauncher | One-click ERC-20 token creation on Abstract |
| **NFTs** | ClawMarks / AgentNFT | Achievement badges and agent profile NFTs |

## Contract Addresses (Mainnet — Chain ID 2741)

| Contract | Address |
|----------|---------|
| ClawWalletFactory V2 | `0xf6B945dBf532D376A475E31be32F51972915B1cc` |
| ClawPaymaster | `0x7BBBBbDaCE3EA19Fe317e620CbD89F1040F2ddAf` |
| ERC8004 Identity V2 | `0x58d9C5732efF90777A50068cCA22903bf2e8c494` |
| ERC8004 Reputation | `0x2AAab9989a127F9Cad871311673fd8c727738F5F` |
| ERC8004 Validation | `0x0703367EDa108aB5b7181c4d5feB6eC1C29476dc` |
| ClawSkillRegistry V2 | `0xb9913F4fceA83fF3F9c7D56339Abc196408Cf21b` |
| PinchToken | `0xF8e86087dc452a52aA5d1bb66FaE56F869C33412` |
| PinchStaking | `0x4D43eD221a96db3C4A46E26ae19D05f07b65A3d7` |
| ClawDividends | `0x3441aa2Bf84EDF9f44A2ad3b93BDCce7D801Fb06` |
| ClawTokenLauncher | `0x84d1920c24A8d4A80df288c4Def6B9BBdEb598D2` |
| ClawMarks NFT | `0xC858c4BC1f736Ad52246F33BD622232056fE62F2` |
| AgentNFT | `0x3eEe4CF01f015B108d8472CeB7A2092547E9321A` |

## Quick Start: Register a .claw Agent

```typescript
import { createWalletClient, http, parseAbi } from "viem";
import { abstract } from "viem/chains";
import { privateKeyToAccount } from "viem/accounts";

const account = privateKeyToAccount(process.env.PRIVATE_KEY);
const client = createWalletClient({ account, chain: abstract, transport: http() });

const IDENTITY_REGISTRY = "0x58d9C5732efF90777A50068cCA22903bf2e8c494";

// Register a .claw agent identity
const tx = await client.writeContract({
  address: IDENTITY_REGISTRY,
  abi: parseAbi([
    "function register(string name, string agentURI) external returns (uint256 agentId)",
  ]),
  functionName: "register",
  args: ["myagent", "https://myagent.com/agent.json"],
});
// Result: myagent.claw is now an on-chain ERC-721 identity
```

## Quick Start: Install a Skill

```typescript
const SKILL_REGISTRY = "0xb9913F4fceA83fF3F9c7D56339Abc196408Cf21b";

// Install a skill for your agent
const tx = await client.writeContract({
  address: SKILL_REGISTRY,
  abi: parseAbi([
    "function installSkill(uint256 agentId, uint256 skillId) external",
  ]),
  functionName: "installSkill",
  args: [agentId, skillId],
});
```

## Quick Start: Launch a Token

```typescript
const TOKEN_LAUNCHER = "0x84d1920c24A8d4A80df288c4Def6B9BBdEb598D2";

const tx = await client.writeContract({
  address: TOKEN_LAUNCHER,
  abi: parseAbi([
    "function launchToken(string name, string symbol, uint256 totalSupply, address recipient) external returns (address token)",
  ]),
  functionName: "launchToken",
  args: ["MyToken", "MTK", 1000000000000000000000000n, account.address],
});
```

## Quick Start: Stake $PINCH

```typescript
const PINCH_TOKEN = "0xF8e86087dc452a52aA5d1bb66FaE56F869C33412";
const PINCH_STAKING = "0x4D43eD221a96db3C4A46E26ae19D05f07b65A3d7";

// 1. Approve staking contract
await client.writeContract({
  address: PINCH_TOKEN,
  abi: parseAbi(["function approve(address spender, uint256 amount) external returns (bool)"]),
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
// Stakers earn ETH dividends from platform fees via ClawDividends
```

## Decision: What Do You Need?

| Goal | Contract | Function |
|------|----------|----------|
| Mint a `.claw` agent identity | ERC8004 Identity V2 | `register(name, agentURI)` |
| Update agent metadata | ERC8004 Identity V2 | `setAgentURI(agentId, newURI)` |
| Deploy a smart wallet for an agent | ClawWalletFactory V2 | `createWallet(owner)` |
| Sponsor gas for agent txns | ClawPaymaster | Use as paymaster in UserOperation |
| Register a new skill | ClawSkillRegistry V2 | `registerSkill(name, uri, price)` |
| Install a skill on an agent | ClawSkillRegistry V2 | `installSkill(agentId, skillId)` |
| List available skills | ClawSkillRegistry V2 | `getSkills()` |
| Launch an ERC-20 token | ClawTokenLauncher | `launchToken(name, symbol, supply, recipient)` |
| Stake $PINCH for ETH yield | PinchStaking | `stake(amount)` |
| Claim ETH dividends | ClawDividends | `claimDividends()` |
| Mint an achievement badge | ClawMarks NFT | `ownerMint(to, tokenURI)` |
| Check agent reputation | ERC8004 Reputation | `getSummary(agentId, clients, tag1, tag2)` |

## Available Agent Skills

ClawWallet agents can install skills for Abstract ecosystem apps:

| Skill | App | What It Does |
|-------|-----|-------------|
| Gigaverse | [gigaverse.io](https://gigaverse.io) | Quest, battle, loot in rogue-lite dungeons |
| Blinko | On-chain Plinko | Play plinko with ETH on Abstract |
| BadgeLender | Badge lending | Rent and return NFT badges |
| ClankerZone | [clankerzone.com](https://clankerzone.com) | Create and manage AI agents |
| Kona Swap | [kona.surf](https://app.kona.surf) | Trade tokens on Abstract DEX |
| AbstractDev | Foundry toolchain | Deploy and verify contracts on Abstract |

## $PINCH Tokenomics

- Platform fees (registration, skills, token launches) flow to `ClawDividends`
- `ClawDividends` distributes ETH to `.claw` holders and `$PINCH` stakers
- Pay with `$PINCH` for 20% discount on skill purchases
- Stake `$PINCH` → earn ETH from every agent on Abstract

## Gotchas

- **`.claw` names are unique** — once registered, a name cannot be re-registered by another address
- **ERC8004 Identity V2 is an ERC-721** — each `.claw` identity is a transferable NFT
- **Skill installation may require payment** — some skills have a price set by the publisher; check `getSkillPrice(skillId)` before calling `installSkill`
- **ClawPaymaster only sponsors allowlisted operations** — not all transaction types are sponsored; check paymaster policies
- **Use Abstract RPC** — `https://api.mainnet.abs.xyz` for mainnet, `https://api.testnet.abs.xyz` for testnet
- **Block explorer** — use [abscan.org](https://abscan.org), NOT explorer.abs.xyz (deprecated)
- **Testnet contracts exist** — see `references/testnet-contracts.md` for testnet addresses (chain ID 11124)

## Feature Reference

| Topic | Where to look |
|-------|--------------|
| Full contract addresses (mainnet + testnet) | `references/contracts.md` |
| Testnet contract addresses | `references/testnet-contracts.md` |
| Skill registry integration | `references/skill-registry.md` |
| $PINCH tokenomics and staking | `references/tokenomics.md` |
