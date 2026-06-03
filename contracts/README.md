# Deploy to Base Sepolia

Chain ID: **84532**  
RPC: `https://sepolia.base.org`  
Explorer: https://sepolia.basescan.org

## Prerequisites

1. [Foundry](https://book.getfoundry.sh/getting-started/installation)
2. Base Sepolia ETH on your deployer wallet ([faucets](https://docs.base.org/base-chain/network-information/base-contracts))
3. Private key in Foundry keystore (never commit `.env` with secrets)

## Setup

```bash
cd contracts
cp .env.example .env
# Edit .env if needed

# Import deployer key (interactive, run in your terminal)
cast wallet import deployer --interactive
```

## Deploy

```bash
source .env   # Linux/macOS/WSL
# Windows PowerShell:
# $env:BASE_SEPOLIA_RPC_URL = "https://sepolia.base.org"

forge create ./src/Counter.sol:Counter \
  --rpc-url $BASE_SEPOLIA_RPC_URL \
  --account deployer \
  --broadcast
```

## Verify deployment

```bash
cast call <CONTRACT_ADDRESS> "number()(uint256)" --rpc-url $BASE_SEPOLIA_RPC_URL
```

Expected: `0`
