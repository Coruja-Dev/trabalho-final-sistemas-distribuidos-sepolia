# Lab 2PC + Blockchain Sepolia

Simulação de transferência bancária distribuída com protocolo 2PC e registro de decisão em smart contract na rede Sepolia.

## Arquitetura

- `bankA.js` — participante com saldo 100
- `bankB.js` — participante com saldo 20
- `coordinator.js` — coordenador 2PC + integração Sepolia
- `src/CommitLog.sol` — smart contract de registro de decisões

## Smart Contract

Endereço: `0xAA482D50b34BBd643eDE2AA4F88De230E1F65C34`

## Como rodar

```bash
npm install

# Terminal 1
node bankA.js

# Terminal 2
node bankB.js

# Terminal 3
node coordinator.js
```

## .env necessário

```env
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_KEY
PRIVATE_KEY=0xYOUR_PRIVATE_KEY
CONTRACT_ADDRESS=0xAA482D50b34BBd643eDE2AA4F88De230E1F65C34
```