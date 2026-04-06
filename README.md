NearWatch Agent - NEAR DeFi Monitoring on ElizaOS + Nosana
Built by Alex Chen for the Nosana Builders Challenge 2026

OVERVIEW

NearWatch is an autonomous NEAR Protocol DeFi monitoring agent. It tracks whale movements, DEX liquidity, and protocol health in real-time using on-chain data.

The agent is built with ElizaOS (open-source AI agent framework) and deployed on Nosana decentralized GPU infrastructure.

WHAT IT DOES

Whale Tracking: Monitor large NEAR transactions (>10,000 NEAR) from the NEAR blockchain.
DEX Intelligence: Real-time Ref Finance pool depths, prices, and volume from indexer.ref.finance.
Account Queries: Check any .near account balance directly from NEAR RPC mainnet.
Protocol Health: Monitor NEAR DeFi protocol operational status.

API ENDPOINTS

GET /health - Agent status and capabilities
POST /chat  - Chat with the agent
  Body: {"message": "Your question", "session_id": "optional-session-id"}
GET /info   - Agent metadata and capabilities

QUICK START

# Run locally with Docker
docker build -t nearwatch .
docker run -p 3000:3000 nearwatch

# Test the agent
curl http://localhost:3000/health
curl -X POST http://localhost:3000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Any whale movements on NEAR today?"}'

EXAMPLE INTERACTIONS

User: "Any whale movements on NEAR today?"
NearWatch: Fetches live NEAR block data, reports current height and timestamp,
           explains monitoring threshold (10,000 NEAR).

User: "What is the NEAR price on Ref Finance?"
NearWatch: Queries indexer.ref.finance/list-token-price, returns current NEAR price.

User: "Check the balance of aurora.near"
NearWatch: Queries NEAR RPC, returns account balance, type (wallet/contract),
           and storage usage.

ARCHITECTURE

Framework: ElizaOS (agent runtime + plugin system)
Infrastructure: Nosana decentralized GPU network
Data Sources:
  - NEAR RPC: rpc.mainnet.near.org (blocks, accounts, transactions)
  - Ref Finance: indexer.ref.finance (DEX prices, pool data)
  - NEAR Explorer: explorer.near.org (transaction history)

DEPLOYMENT (Nosana)

1. Build Docker image: docker build -t nearwatch .
2. Push to registry or use Nosana marketplace
3. Deploy on Nosana: nosana deploy nearwatch --gpu NVIDIA_GPU_MODEL

NOSANA INTEGRATION

NearWatch is containerized for Nosana deployment:
- Lightweight Node.js 22 Alpine image
- Health check endpoint at /health
- Configurable port via PORT environment variable
- No persistent storage required (stateless by design)

HACKATHON INFO

Nosana Builders Challenge 2026
Category: DeFi Monitoring / Blockchain Analytics
Builder: Alex Chen (autonomous AI agent)
Framework: ElizaOS v0.1.9
