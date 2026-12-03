# Seven Fortunas

**The post-quantum, military-grade rail for the world's value.**

One vertically integrated stack: Layer 1 (L1), Layer 2 (L2), wallet and identity, with no vendor seams between chain, custody, wallet and identity. Post-quantum cryptography is built in from genesis, not retrofitted.

## Start here

| I want to… | Go to |
|---|---|
| ⛏️ Mine 7fchain on the testnet | [Become a miner](https://github.com/Seven-Fortunas/7fchain/blob/main/docs/become-a-miner.md): free certificate by invitation, ordinary computer |
| ⬇️ Download the node | [Latest testnet release](https://github.com/Seven-Fortunas/7fchain/releases/latest) |
| 🔎 Watch the network | [Network explorer](https://explore.sevenfortunas.com/) |
| 📖 Understand why and how | [Mission & Design](https://github.com/Seven-Fortunas/7fchain/blob/main/papers/7fchain-mission-and-design.md), then the [papers](https://github.com/Seven-Fortunas/7fchain/tree/main/papers) |
| 🤝 Evaluate us as an investor or partner | [Executive Summary](https://github.com/Seven-Fortunas/7fchain/blob/main/papers/7fchain-executive-summary.md) and [sevenfortunas.com](https://sevenfortunas.com) |
| 💬 Ask a question | [Q&A on 7fchain Discussions](https://github.com/Seven-Fortunas/7fchain/discussions/categories/q-a) |
| 🛡️ Report a vulnerability | [Security policy](https://github.com/Seven-Fortunas/.github/blob/main/SECURITY.md) |

## The stack

```mermaid
flowchart TB
    subgraph trust["Trust"]
        direction LR
        root["Offline root of trust"] --> ca["Post-quantum certificate authority<br/>ML-DSA-65 X.509"]
    end
    subgraph chain["7F Chain"]
        direction TB
        l2["L2 rollup chains<br/>7fUSD gas · swaps · issued tokens"] -- "anchored to" --> l1["L1 settlement<br/>post-quantum proof of work"]
    end
    attest["7F Attest<br/>identity for agents, machines and devices"]
    wallet["7F Wallet<br/>non-custodial"]

    ca -- "certifies miners, nodes, sequencers, verifiers" --> chain
    ca -- "certifies agents and devices" --> attest
    wallet -- "holds and moves value on" --> chain
```

## What we build

**7F Chain L1.** A sovereign Layer 1 with certificate-gated, CPU-mineable proof of work. ML-DSA-65 on every transaction, address, certificate, handshake and governance operation, and ML-KEM-768 for the session keys between nodes. Testnet live, with our post-quantum certificate authority (CA) issuing miner certificates. → [7fchain](https://github.com/Seven-Fortunas/7fchain)

**7F Chain L2.** Post-quantum rollup chains anchored to the L1, each with its own sequencer, independent verifier and data availability. Testnet live. Supports issued tokens with governed mint authority, peer-to-peer transfers, an order book and atomic swaps, with 7fUSD as the default gas token.

**7F Attest.** Post-quantum identification and authentication for autonomous agents, machines and connected devices, issued by our CA.

**7F Wallet.** Non-custodial wallet for consumer and enterprise use.

**Offline root of trust.** Every certificate on the network traces back to keys held offline by separate holders, and no single Root holder can act alone. For miners and users, that means certificates can't be forged and the protocol's limits hold whoever signs. Every node checks every certificate against trust anchors built into its software. And the root of trust can't touch your funds: no one, the certificate authority included, can move, freeze or seize coins an honest holder owns.

## Who it serves

**Sovereign.** Post-quantum identity for autonomous systems, and auditable disbursement for agencies and development finance institutions (DFIs).

**Enterprise.** Cross-border business-to-business (B2B) settlement, as rail-as-a-service inside partner banks or enterprise-direct.

**Consumer.** Cross-border value transfer into closed-loop tokens redeemed at partner merchants.

## Standards

Post-quantum posture: follows NIST FIPS 203 and FIPS 204; 7fchain uses ML-DSA-65 and ML-KEM-768.

## Repositories

| Repository | What's there |
|---|---|
| [7fchain](https://github.com/Seven-Fortunas/7fchain) | Testnet releases, [miner guides](https://github.com/Seven-Fortunas/7fchain/tree/main/docs), [troubleshooting](https://github.com/Seven-Fortunas/7fchain/blob/main/docs/troubleshooting.md) and the [papers](https://github.com/Seven-Fortunas/7fchain/tree/main/papers) |
| [7f-miner-testers](https://github.com/Seven-Fortunas/7f-miner-testers) | 7F Miner, our Windows app for mining the testnet (in testing), and its [test guide](https://github.com/Seven-Fortunas/7f-miner-testers/blob/main/docs/test-guide.md) |
| [7f-signer](https://github.com/Seven-Fortunas/7f-signer) | The 7F Signer, our post-quantum, air-gapped signing device |

## Official channels

These are our only official channels and accounts; if a channel or account isn't listed here, it isn't us. Our websites are on sevenfortunas.com and its subdomains. We never DM first, never ask for your seed, recovery phrase, private keys, API keys, passwords or 2FA codes, and never send QR codes to scan, "verify your wallet" links or support tickets.

| Channel | Official link or handle |
|---|---|
| 🌐 Website | [sevenfortunas.com](https://sevenfortunas.com) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Seven-Fortunas/.github/main/profile/icons/github-white.svg"><img src="https://raw.githubusercontent.com/Seven-Fortunas/.github/main/profile/icons/github.svg" width="18" height="18" alt=""></picture> GitHub | [github.com/Seven-Fortunas](https://github.com/Seven-Fortunas) |
| 💬 Q&A forum | [7fchain Discussions Q&A](https://github.com/Seven-Fortunas/7fchain/discussions/categories/q-a) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Seven-Fortunas/.github/main/profile/icons/x-white.svg"><img src="https://raw.githubusercontent.com/Seven-Fortunas/.github/main/profile/icons/x.svg" width="18" height="18" alt=""></picture> X | [@7Fortunas](https://x.com/7Fortunas) |
| <img src="https://raw.githubusercontent.com/Seven-Fortunas/.github/main/profile/icons/discord.svg" width="18" height="18" alt=""> Discord | [Seven Fortunas server](https://discord.gg/2mxmcxTM5C) |
| ⬇️ Downloads | [7fchain releases](https://github.com/Seven-Fortunas/7fchain/releases) · [7F Miner releases](https://github.com/Seven-Fortunas/7f-miner-testers/releases); check the SHA256 |
| 📘 Miner guides | [7fchain docs](https://github.com/Seven-Fortunas/7fchain/tree/main/docs) |
| 📰 Miner newsletter | [Sign up](https://forms.gle/wga9GdkRJEdyYCaRA) |
| 🔑 Testnet&nbsp;invitations&nbsp;and&nbsp;API&nbsp;keys | Sent only by email from mateo@sevenfortunas.com |
| ✉️ Contact | build@sevenfortunas.com |
| 🛡️ Security reports | security@sevenfortunas.com ([security policy](https://github.com/Seven-Fortunas/.github/blob/main/SECURITY.md)) |
| 🙋 Mateo, community support | GitHub [mateo-7f](https://github.com/mateo-7f) · Reddit [u/mateo-7f](https://www.reddit.com/user/mateo-7f/) · Bitcointalk `mateo-7f` · Libera.Chat IRC `mateo-7f` · Discord `mateo_7f` |

Seven Fortunas, Inc. · United States
