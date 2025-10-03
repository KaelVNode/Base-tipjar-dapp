# Base TipJar dApp

Vite + React + Wagmi + Web3Modal.
Fitur:
- Kirim tip ke TipJar (Base mainnet)
- Recent Tips (live subscribe + load older)
- Dashboard mini: Counter.n, Greeter.greeting, SND balance
- Aksi cepat: Increment, Set Greeting, Mint 1 SND

## Setup
```bash
npm i
cp .env.example .env
npm run dev
```

## .env
```
VITE_CONTRACT_ADDRESS=0xF7D328DfcCaf8492E0D78a02711E8a2C367f379B
VITE_COUNTER_ADDR=0x6FDdB5DA8B0c450aee216E74EfbaD1a7b80549A5
VITE_GREETER_ADDR=0x6E1c62487820bfBa0388725B823cb6d20f841866
VITE_TOKEN_ADDR=0x5Bc95F43acd6e7904af2599b9A1F037CFF52bB09
VITE_WC_PROJECT_ID=YOUR_WALLETCONNECT_PROJECT_ID
VITE_RPC_BASE=https://mainnet.base.org
```

## WalletConnect
Tambahkan Allowed Origins di cloud.walletconnect.com:
- http://localhost:5173
- http://127.0.0.1:5173
