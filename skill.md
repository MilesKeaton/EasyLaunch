# EasyLaunch Agent Skill (Direct Contract Interaction)

**Purpose**: This skill enables AI agents to programmatically interact with the EasyLaunch protocol on Base Mainnet.
**Mode**: Direct RPC / Contract Calls (No UI interaction required).

---

## 1. Protocol Constants

- **Network**: Base Mainnet (ChainID: `8453`)
- **Contract Address**: `0x2DBe4a2AE42e7833BF65c92d23A4D46e958A8f36`
- **Explorer**: [BaseScan](https://basescan.org)

---

## 2. Core Functions (Write)

### A. Launch Token
Creates a new ERC20 token, initializes a Uniswap V3 pool, and locks the LP position forever.

```solidity
function launchToken(string fullName, string shortName) returns (address token, address pool, uint256 tokenId)
```

- **Inputs**:
  - `fullName` (string): e.g., "Easy Launch Token"
  - `shortName` (string): e.g., "ELT"
- **Outputs**:
  - `token`: The deployed ERC20 token address.
  - `pool`: The created Uniswap V3 pool address.
  - `tokenId`: The NFT ID of the locked liquidity position.

### B. Collect Fees
Claims trading fees from the locked position. 99% goes to the creator, 1% to protocol (burn).

```solidity
function collectFees(address token)
```

- **Inputs**:
  - `token` (address): The address of the token launched via EasyLaunch.

---

## 3. Read Functions (View)

### Check Launch Info
Verify if a token was launched by this protocol and get its details.

```solidity
function launchInfoByToken(address token) view returns (
    address creator,
    address tokenAddress,
    address pool,
    uint256 tokenId,
    bool exists
)
```

---

## 4. Event Parsing

To confirm actions, listen for these events:

### TokenLaunched
Emitted upon successful launch.
```solidity
event TokenLaunched(address indexed token, address indexed creator, address indexed pool, uint256 tokenId)
```

### FeesCollected
Emitted when fees are claimed.
```solidity
event FeesCollected(address indexed token, uint256 tokenAmount, uint256 wethAmount, address indexed caller)
```

---

## 5. Agent Workflow

### Task: Launch a new token
1. **Switch Network**: Ensure RPC is connected to Base Mainnet (8453).
2. **Execute**: Call `launchToken(name, symbol)`.
3. **Verify**: Wait for tx confirmation.
4. **Parse**: Extract `token` address from the `TokenLaunched` event logs.
5. **Report**: Return the new Token Address and Pool Address to the user.

### Task: Collect fees
1. **Input**: Receive `token` address.
2. **Check**: Call `launchInfoByToken(token)` to verify it exists and `msg.sender` is the creator (optional, but good practice).
3. **Execute**: Call `collectFees(token)`.
4. **Report**: Confirm tx hash and fee amounts from `FeesCollected` event.

---

## 6. Protocol Mechanics (Context)

- **Liquidity Lock**: The LP NFT is **permanently locked** in the contract. It cannot be withdrawn.
- **Fee Split**:
  - **99%** -> Creator (msg.sender of the launch tx).
  - **1%** -> Protocol (Token share burned, WETH share buys back & burns $EASY).
