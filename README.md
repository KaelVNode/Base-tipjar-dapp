# Base TipJar Monorepo

Dua bagian:
- **contracts/** – Hardhat project untuk smart contracts (TipJar, Ping, Counter, Greeter, SimpleToken).
- **dapp/** – Vite + React + Wagmi + Web3Modal, UI untuk kirim tip + dashboard mini (Counter/Greeter/SND).

## Deployments (Base Mainnet)
- TipJar: `0xF7D328DfcCaf8492E0D78a02711E8a2C367f379B`
- Ping: `0x3972a2bC0F2Fc16D4B62A59623053EabB83113f7`
- Counter: `0x6FDdB5DA8B0c450aee216E74EfbaD1a7b80549A5`
- Greeter: `0x6E1c62487820bfBa0388725B823cb6d20f841866`
- SimpleToken (SND): `0x5Bc95F43acd6e7904af2599b9A1F037CFF52bB09`

Testnet (Base Sepolia):
- Ping: `0xe6072C1A49e6975b607e6B4f8565FA0462fC8F9e`

Semua kontrak **verified** di BaseScan.

## Quickstart

### Contracts
```bash
cd contracts
cp .env.example .env   # isi PRIVATE_KEY, RPC, ETHERSCAN_API_KEY
npm i
npx hardhat compile
# contoh deploy
npx hardhat run scripts/deploy.js --network base          # TipJar
npx hardhat run scripts/deploy_ping.js --network base     # Ping
npx hardhat run scripts/deploy_counter.js --network base  # Counter
npx hardhat run scripts/deploy_greeter.js --network base  # Greeter
npx hardhat run scripts/deploy_token.js --network base    # SimpleToken
```

Interaksi contoh:
```bash
npx hardhat run scripts/call_ping.js --network base
npx hardhat run scripts/call_counter.js --network base
npx hardhat run scripts/mint_token.js --network base
npx hardhat run scripts/transfer_token.js --network base
```

### dApp
```bash
cd dapp
cp .env.example .env   # isi alamat kontrak & WalletConnect Project ID
npm i
npm run dev
```

Pastikan di WalletConnect Cloud → Project → **Allowed Origins**:
```
http://localhost:5173
http://127.0.0.1:5173
```

## Daily routine (untuk activity metrics)
- dApp (WalletConnect) → tip `counter live` (0.00005–0.0001).
- Hardhat → `npx hardhat run scripts/call_ping.js --network base`.
- 2–3 hari sekali → `Counter.inc()`; sesekali `Mint 1 SND`.
- Jaga saldo Base ≥ **0.01 ETH**.

## Security
- **Jangan commit `.env`** (sudah di `.gitignore`).
- Gunakan private key akun dev ber-saldo kecil.
