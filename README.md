# Ari Coin

A small blockchain written from scratch in Python. I built it to learn how blockchains work, so the code is heavily commented and favors clarity over speed.

## What it does

- **Wallets and signatures:** each wallet has a key pair (SECP256k1), and a transaction only counts if its signature checks out.
- **Mining:** blocks need a proof-of-work hash, and miners earn a reward plus fees.
- **Rules:** the chain rejects overspending, bad signatures and blocks that do not link to the previous one.
- **Several nodes:** nodes share transactions and blocks, keep their own waiting list, and settle forks by following the longest valid chain.
- **Orphan blocks:** a block that arrives before its parent is stored, then attached when the parent shows up.
- **Fees:** the newer version ranks waiting transactions by fee per byte.

## Run it

```
pip install -r requirements.txt
python BlockChainMITStyle.py
python "mini_blockchain2.0.py"
```

| File | What it is |
|---|---|
| `BlockChainMITStyle.py` | The newer, fuller version. Its demo shows orphan blocks being handled |
| `mini_blockchain2.0.py` | The earlier version, with my notes on each phase at the top |

## Limits

This is a learning project, not a real currency. The nodes all live in one Python process and pass messages by calling each other, so there is no real network. Orphan blocks are attached without full validation, which a real chain could never allow.
