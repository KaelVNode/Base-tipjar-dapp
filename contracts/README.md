# Contracts

Hardhat project (Solidity 0.8.20). Kontrak:
- `TipJar.sol`
- `Ping.sol`
- `Counter.sol`
- `Greeter.sol`
- `SimpleToken.sol` (ERC20-lite mintable)

## Setup
```bash
npm i
cp .env.example .env
```

## .env
```
PRIVATE_KEY=0xYOUR_PRIVATE_KEY
RPC_BASE=https://mainnet.base.org
RPC_BASE_SEPOLIA=https://sepolia.base.org
ETHERSCAN_API_KEY=YOUR_ETHERSCAN_KEY
```

## Compile
```bash
npx hardhat compile
```

## Deploy (contoh)
```bash
npx hardhat run scripts/deploy.js --network base
npx hardhat run scripts/deploy_ping.js --network base
npx hardhat run scripts/deploy_counter.js --network base
npx hardhat run scripts/deploy_greeter.js --network base
npx hardhat run scripts/deploy_token.js --network base
```

## Verify manual (kalau auto-verify telat)
```bash
npx hardhat verify --network base 0xALAMAT [args...]
```

## Interaksi
```bash
npx hardhat run scripts/call_ping.js --network base
npx hardhat run scripts/call_counter.js --network base
npx hardhat run scripts/mint_token.js --network base
npx hardhat run scripts/transfer_token.js --network base
```
