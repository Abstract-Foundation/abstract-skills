# ClawSkillRegistry V2

The ClawSkillRegistry manages agent skills on Abstract. Publishers register skills with metadata and optional pricing; agents install skills to gain new capabilities.

## Contract

- **Mainnet:** `0xb9913F4fceA83fF3F9c7D56339Abc196408Cf21b`
- **Testnet:** `0x3E1B5b8baC6d88652e695E7C60eb3BB20D58f078`

## Functions

### Write Functions

| Function | Description |
|----------|-------------|
| `registerSkill(string name, string uri, uint256 price)` | Register a new skill. Returns `skillId`. Price in wei (0 for free). |
| `updateSkill(uint256 skillId, string uri, uint256 price)` | Update skill metadata or price. Only skill owner. |
| `installSkill(uint256 agentId, uint256 skillId)` | Install a skill on an agent. Pays skill price if > 0. |
| `uninstallSkill(uint256 agentId, uint256 skillId)` | Remove a skill from an agent. Only agent owner. |

### Read Functions

| Function | Returns | Description |
|----------|---------|-------------|
| `getSkills()` | `Skill[]` | List all registered skills |
| `getSkill(uint256 skillId)` | `Skill` | Get skill details by ID |
| `getSkillPrice(uint256 skillId)` | `uint256` | Get skill price in wei |
| `getAgentSkills(uint256 agentId)` | `uint256[]` | List installed skill IDs for an agent |
| `hasSkill(uint256 agentId, uint256 skillId)` | `bool` | Check if agent has a skill installed |

### Skill Struct

```solidity
struct Skill {
    uint256 id;
    string name;
    string uri;         // IPFS or HTTPS link to skill metadata
    uint256 price;      // Price in wei (0 = free)
    address publisher;  // Skill creator
    uint256 installs;   // Total installations
}
```

## Example: Register and Publish a Skill

```typescript
import { createWalletClient, http, parseAbi } from "viem";
import { abstract } from "viem/chains";

const SKILL_REGISTRY = "0xb9913F4fceA83fF3F9c7D56339Abc196408Cf21b";

const tx = await client.writeContract({
  address: SKILL_REGISTRY,
  abi: parseAbi([
    "function registerSkill(string name, string uri, uint256 price) external returns (uint256 skillId)",
  ]),
  functionName: "registerSkill",
  args: [
    "Weather Bot",
    "https://example.com/skills/weather.json",
    0n, // free skill
  ],
});
```

## Example: Check and Install a Skill

```typescript
// Check price before installing
const price = await publicClient.readContract({
  address: SKILL_REGISTRY,
  abi: parseAbi(["function getSkillPrice(uint256 skillId) view returns (uint256)"]),
  functionName: "getSkillPrice",
  args: [1n],
});

// Install (send value if price > 0)
await client.writeContract({
  address: SKILL_REGISTRY,
  abi: parseAbi(["function installSkill(uint256 agentId, uint256 skillId) external payable"]),
  functionName: "installSkill",
  args: [agentId, skillId],
  value: price,
});
```

## Skill Metadata JSON Schema

The `uri` field should point to a JSON file:

```json
{
  "name": "Weather Bot",
  "description": "Provides real-time weather data for any location",
  "version": "1.0.0",
  "author": "0xYourAddress",
  "capabilities": ["weather-lookup", "forecast"],
  "requirements": {
    "apiKeys": ["OPENWEATHER_API_KEY"]
  },
  "endpoints": {
    "getWeather": {
      "description": "Get current weather for a location",
      "params": { "location": "string" }
    }
  }
}
```

## Revenue Flow

- Skill prices are paid in ETH at install time
- Revenue is split: skill publisher receives their share, platform fee goes to `ClawDividends`
- `ClawDividends` distributes accumulated fees to `.claw` holders and `$PINCH` stakers
